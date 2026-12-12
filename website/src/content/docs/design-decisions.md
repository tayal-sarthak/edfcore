---
title: Design decisions
description: The fourteen design choices you'll notice while using edfcore, with the reason for each and what it costs you.
section: Background
order: 2
lead: Several things about this API look like omissions until you know what they guard against. Each decision below comes with the failure it prevents and what it costs you.
---

## One rule underneath all of them

If edfcore cannot proceed without inventing something, it throws. If it can proceed, it records a
diagnostic on the result. Nothing is written to the console, and no option turns the throw into a
diagnostic.

Most of the decisions below apply that rule to a specific case. Several of them leave work to you,
in places where a more lenient reader returns a wrong answer without any sign of it.

## `decodeDigital` and `toPhysical`

`decodeDigital` returns an `Int32Array` of stored ADC counts. `toPhysical` returns a `Float64Array`
in the signal's own units. There is no `{ physical: true }` option.

```ts
import { toPhysical } from 'edfcore';

const digital = chunk.signals[0]!.digital;              // Int32Array
const microvolts = toPhysical(signal, digital);         // Float64Array
```

An option that changes a function's return type forces every caller to narrow a union, and makes
a variable's type depend on a value instead of on which function was called. Two functions avoid
that and read better at the call site. They also fail differently: `toPhysical` throws for some
signals, and `decodeDigital` never does.

Converting a whole recording therefore takes two arrays and two passes instead of one, and
`toPhysical` is where the allocation happens. Reuse an `out` array when that matters.
[Physical values](/docs/physical-values) covers the details.

## `readWindow` always returns an array

It does so even for a continuous file with no gaps, where the array has exactly one element.

```ts
const chunks = await readWindow(recording, {
  startSeconds: 10,
  durationSeconds: 5,
  signalIndices: [0],
});
chunks.length;   // 1 on a continuous file; one per contiguous run on EDF+D
```

If the return type varied (a bare chunk for the simple case, an array for the discontinuous one),
callers would write against the bare chunk. Most files are continuous, so that code passes every
test written against them. The first EDF+D recording it meets produces a plot with a ten-second
gap closed up and no warning. With an array in every case, code written against a continuous file
already handles the discontinuous one.

In the common case you write `const [chunk] = await readWindow(...)`. Under
`noUncheckedIndexedAccess` that `chunk` is possibly `undefined`, so you also write a guard for a
case that cannot happen on your file.

## The scaling expression is pinned

```text
bitValue = (physicalMaximum - physicalMinimum) / (digitalMaximum - digitalMinimum)
offset   = physicalMaximum / bitValue - digitalMaximum
physical = bitValue * (offset + digital)
```

The algebraically equivalent `physicalMinimum + (digital - digitalMinimum) * bitValue` is
numerically better, and edfcore does not use it. The form above is EDFlib's expression, kept
verbatim so that edfcore's float64 output can be compared bit for bit against EDFlib and pyEDFlib.
The two forms disagree by around 9.3e-10 of a least significant bit, ten orders of magnitude below
the quantisation floor of any amplifier. On an asymmetric range they differ by one unit in the
last place on a large fraction of samples, which is enough to turn "edfcore's numbers match the
Python pipeline exactly" into "edfcore's numbers match to within rounding".

Bit-for-bit comparison with those tools is worth more than the last mantissa bit, so a test
asserts the literal expression to stop anyone rewriting it later.

You can't ask for the better-conditioned form. edfcore's values also differ from MNE's in the last
bit, because MNE anchors on the physical minimum and converts to volts. Bit-equality with MNE is a
stated non-goal.

> **Note**
> The harness that runs pyEDFlib and MNE over the same fixtures and verifies parity was built in
> 0.2.34-0.2.48. [Physical values](/docs/physical-values) states what it establishes and how strong
> each claim is.

## Dates and clock times

The API uses no `Date`. EDF stores local time at the patient, with no timezone and no offset
field. A `Date` built from those digits takes on the reader's time zone, so the same file decodes
to a different instant on a laptop in Berlin and on a server in UTC. The error is largest across a
DST change, which falls in the night hours that sleep studies record.

```ts
import { formatStartTimeNaive } from 'edfcore';

recording.header.startTime.clock;          // { hour: 10, minute: 0, second: 0 }
recording.header.startTime.resolvedDate;   // { year: 2020, month: 1, day: 1 }
formatStartTimeNaive(recording.header.startTime);   // '2020-01-01T10:00:00.000'
```

`EdfCalendarDate` uses a 1-based month, not a JavaScript month index. The formatter emits no zone
designator, because the file records none.

If you need a `Date`, you construct it yourself and choose the zone. `formatStartTimeNaive` lets
you format a start time without reintroducing the bug by hand.

## Event times are `bigint` ticks

Annotation onsets and durations are parsed digit by digit into exact 100-nanosecond ticks, never
through `parseFloat`. `TICKS_PER_SECOND` is `10000000n`.

```ts
annotation.onsetTicks;                     // 132500000n — exact
annotation.onsetSecondsFromHeaderStart;    // 13.25 — convenient, and lossy in general
```

Comparing event times as floats breaks ERP alignment in a way that is hard to notice. Two onsets
that are the same instant on disk compare unequal after a round trip through a binary fraction,
and an averaging window then lands one sample off for some trials. Ticks make the
comparison exact, and the original digit string is kept on `onsetRaw` so nothing is lost even to
the tick conversion.

In exchange, `bigint` does not mix with `number` in arithmetic, does not survive `JSON.stringify`
without a replacer, and is slower per operation. The seconds fields are for display and for
arithmetic where a float is fine, not for equality.

A replacer stops the throw but does not make a result JSON-safe. `Int32Array` samples,
`BigInt64Array` onsets and a diagnostic's `rawBytes` all serialise as objects keyed by numeric
strings, not as arrays, and a property whose value is `undefined` is dropped. So what parses back
has no `.length` where a caller expects one, and `'durationSeconds' in annotation` is true before
the round trip and false after. Unlike the `bigint` failure, this one raises no error. Name the
fields you want, the way `edfcore json` does.

## `scale` is `undefined` rather than fabricated

Four header conditions make a linear conversion impossible or wrong. They are a degenerate digital
range (`digitalMinimum === digitalMaximum`, a division by zero), a degenerate physical range, an
inverted digital range, and a channel whose physical dimension is exactly `Filtered`. That last one
marks log-compressed values. A fifth condition catches a derived gain that is not a usable float64
number.

```ts
signal.scale;                        // undefined
toPhysical(signal, digital);         // throws EdfScalingError, code DEGENERATE_DIGITAL_RANGE
decodeDigital(header, bytes, records, signal.index);   // still works
```

In the degenerate cases the reference C implementation substitutes `bitvalue = 1; offset = 0`
unconditionally, and then returns raw ADC counts labelled with the signal's physical dimension.
Those numbers look and plot like microvolts, and they are off by whatever the amplifier's actual
gain was. Because `scale` is optional in the type, the compiler stops you reading a gain that may
not be there. `toPhysical` itself is not type-gated: it accepts any `EdfSignal` and throws
`EdfScalingError` when the scale is missing.

A file that another reader opens without complaint throws here, and you have to decide what to do
with a channel that has no defined physical interpretation. The digital samples remain available,
and they are usually what you want.

## Out-of-range samples

A sample outside the declared digital range is returned as it was stored. edfcore counts these
during decode at no extra cost (`chunkSignal.outOfDigitalRangeCount`) and does not modify them.

The affine map extrapolates correctly past the declared range, so an out-of-range sample converts
to the physical value the amplifier reported. Clamping would flatten real peaks into what looks
like saturation the hardware did not produce. A non-zero count means the declared range is wrong,
not that the samples are.

EDFlib clamps on read. To reproduce its output when cross-validating, use the separate pure
function that does the same operation (there is no read option for it):

```ts
import { clampToDigitalRange } from 'edfcore';

// signal declares digitalMinimum -2048, digitalMaximum 2047
clampToDigitalRange(signal, Int32Array.from([-5000, 0, 5000]));   // Int32Array [-2048, 0, 2047]
```

Your downstream code sees values outside the range the header declares, and a fixed-scale
renderer that trusts the header will draw outside its axes. Clamp explicitly if you want clamped
values.

## Gaps

A window that spans a discontinuity comes back as two chunks, and a window that falls entirely
inside a gap comes back as `[]`. edfcore does not synthesise samples to bridge a gap, and no option
enables it.

```ts
chunks[0]!.startSeconds;                       // 0
chunks[1]!.startSeconds;                       // 13
chunks[1]!.precededByGap!.durationSeconds;     // 10
```

Zero-filling a gap produces a flat line that is indistinguishable from an actual isoelectric
period, and interpolating produces a plausible signal that no electrode recorded. Both present a
fact about the recording's structure as if it were data. The gap is reported on the chunk that
follows it, so a renderer can draw it as a break in the trace.

You can't hand `readWindow` output straight to a fixed-length plotting buffer. You iterate the
chunks and place each at its own `startSeconds`.
[Discontinuous recordings](/docs/discontinuous) works through it.

## The unit of I/O

Every read takes a `RecordRange` (start plus count, never start plus end), and `signalIndices` has
no "all signals" default.

A data record interleaves every channel, so the bytes for one channel over a window are small
pieces separated by the other channels' samples. The format has no cheap single-channel read: the
choice is between many tiny requests and one contiguous one. edfcore issues one contiguous read per
range, de-interleaves in memory, and reports what the read cost:

```ts
chunk.byteOffset;                  // where the read started
chunk.byteLength;                  // bytes that actually left the source
chunk.signals[0]!.sampleCount;     // what you asked for
```

So name every channel you want in one call, since a second channel from the same records costs no
extra I/O, and prefer wider windows to more requests. `signalIndices` is required so that a
256-channel file is never read whole because an argument was left out.

Chunks are record-aligned and usually wider than the window you asked for, so a sample-exact
result takes a second step. `trimToWindow` does that arithmetic in exact integers, so you don't
write `Math.round(t * rate)` yourself.
[Reading signals](/docs/reading-signals) and [Large files](/docs/large-files) cover both.

## `strict` is the only mode

One boolean. With `strict: true`, the first would-be diagnostic throws `EdfFormatError` carrying
it, so a file that has one comes back as a rejection instead of a header with a list. `info`
codes are exempt and are still collected: they describe something the file got right, and
`DATE_CLIPPED_TO_1985_2084` is carried by nearly every conforming EDF file. Without `strict`,
diagnostics accumulate on the result that produced them. The check order is fixed in the parser
and asserted by a test, so the error a broken file reports stays the same across refactors.

Two states can be tested exhaustively. A third mode, or a per-code severity map, creates a
configuration space you can only sample. A per-code override would also bring back the tolerant
behaviour that the rule at the top of this page forbids.

You can't say "treat `DATE_CLIPPED_TO_1985_2084` as fatal but tolerate everything else". Either
you collect diagnostics and decide yourself, which is the intended path, or you reject at the
first one. Note that the always-fatal codes throw either way: no version block, a signal count
outside 1..9999, a comma used as a decimal separator, record onsets that go backwards.
[Diagnostics and errors](/docs/diagnostics) lists them.

## Zero runtime dependencies, permanently

`edfcore` imports nothing. `edfcore/node` imports `node:fs/promises` and nothing else.

The two most-used JavaScript EDF paths both depend transitively on a package that has not been
published since March 2018. An unmaintained dependency under a file parser is a supply-chain risk
as well as a maintenance problem. Having no dependencies also forces `types: []` and
`lib: ["ES2022"]` in the build. That keeps DOM and Node types out of the published `.d.ts`, so the
same declarations serve a browser bundle and a server.

Whatever a dependency would have brought is not here: no CSV export and no plotting, and the small
`edfcore` command line uses only Node built-ins. edfcore is a file-format library, and
[Installation](/docs/installation) lists what each of the three entry points contains.

## ESM and three subpaths

The package has three subpaths, `edfcore`, `edfcore/node` and `edfcore/validate`, and each
resolves to one universal build. The exports map contains no `browser`/`node`/`worker` conditions.

Conditional exports cause more "works in Vitest, breaks in the bundler" reports than anything else
in the current ecosystem. A dual CJS/ESM build is worse: two copies of `EdfFormatError` end up
loaded, and every `instanceof` check across the boundary returns false. Subpath resolution is the
one mechanism every runtime and bundler agrees on. The module graph has no top-level `await`, so
`require()` of this package is safe on Node 22.12 and later.

Node below 22.12 cannot `require()` it, and a build pipeline that only emits CJS needs a bundler
step. Two copies can still end up in one tree, so `isEdfError(value)` and `error.edfErrorKind` let
you discriminate errors without `instanceof`, which also fails across a worker or iframe boundary
regardless of packaging.

## Pure TypeScript

Decoding a sample is one sign-extension and one multiply-add. The loop is memory-bandwidth-bound,
and a viewer-sized read takes under a millisecond. A WASM core would add a toolchain to every
contribution, a 4 GiB linear-memory ceiling that a 13 GiB BDF file exceeds, and a copy across the
module boundary, which cancels out the zero-copy views into buffers you already have. JavaScript
numbers are already IEEE-754 float64, so bit-parity with pyEDFlib is achievable in plain
JavaScript.

A large full-file sweep is limited to what a JIT-compiled scalar loop can do, without SIMD.
edfcore targets random access into a big file, not batch conversion of a corpus, and on that
workload the limit has been I/O.

## Read-only through 1.0

edfcore does not write EDF, and will not before 1.0. A writer exists in the test suite and is not
exported.

Reading tolerantly and writing correctly are different commitments. A reader decides what a wrong
file means. A writer decides what a correct file is, and each of those decisions becomes normative
for every tool downstream. A writer with a subtle conformance bug produces files that this library
reads back without complaint and other tools reject.

Round-tripping (anonymising a header, trimming a recording, merging two files) needs another tool.
pyEDFlib and EDFlib both write EDF.

## What this adds up to

Most of these decisions move work from the library to you: two calls instead of one, an array
instead of a chunk, a guard instead of an invented gain, a `bigint` instead of a float. In each
case the work is small, and what it replaces is a wrong answer that looked right.

The [validation](/docs/validation) page covers the one place edfcore does more than parse: a
full-file conformance sweep, and why it lives behind its own entry point instead of on the open
path.
