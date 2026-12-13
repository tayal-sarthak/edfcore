---
title: "API: helpers"
description: Signal lookup, envelopes for plotting, chunk assembly, BioSemi triggers and the text formatters that sit around the core read path.
section: Reference
order: 7
lead: These helpers sit on top of the reading layer. Each wraps primitives you already have, for tasks where a hand-written version is easy to get subtly wrong.
---

## Finding signals and describing the recording

`header.signals` includes the annotations channel. A "select every EEG channel" filter that forgets
this ends up decoding a TAL region as if it were samples.

```ts
import { matchSignals, declaredDurationSeconds, contiguityOf } from 'edfcore';

const eeg = matchSignals(recording.header, /^EEG /);
const byPredicate = matchSignals(recording.header, (label) => label.endsWith('-Cz'));
```

The predicate receives the label, not the signal, so a test on `s.physicalDimension` reads
`undefined` from a string and matches nothing. `matchSignals` never returns an annotations channel.
A `g` or `y` flag on the pattern is harmless. Those flags make `RegExp.prototype.test` stateful,
and without a guard each label's result would depend on the previous one, dropping about half a
montage with no error. Both this function and `filterAnnotationsByText` test against a clone with
`lastIndex` reset, so your own regex object is not mutated either (fixed in 0.2.21).

To get one channel by name, use `getSignal`. It throws `EdfChannelNotFoundError` or
`EdfAmbiguousChannelError` instead of returning `undefined`. `matchSignals` returns an array,
possibly empty.

```ts
declaredDurationSeconds(recording.header);   // what the records COVER
recording.timeline.spanSeconds;              // first record start to last record end
```

On an EDF+D file the two differ by the gaps. A gap belongs to no record, so it counts toward the
span but not the coverage.

```ts
contiguityOf(recording.index);   // 'contiguous' | 'discontinuous' | 'unknown'
```

There are three possible values. `openEdf` probes the first and last records and does not scan the
rest, so a probed index cannot rule out a gap between them. `'unknown'` is that state, and
`await buildRecordIndex(recording)` resolves it to one of the other two.

```ts
import { segmentAt } from 'edfcore';

const index = await buildRecordIndex(recording);
segmentAt(index, 3612.5);   // EdfSegment, or undefined if that instant is in a gap
```

`segmentAt` is the pure, synchronous form of `index.locate()`: a binary search over segments the
scan already produced, with no reads. It is cheap enough for a viewer to call on every mouse move.

It throws on a probed index instead of returning `undefined`. Here `undefined` means "no records
cover this instant", and a probed index has no information about the middle of the file.

On a file whose record duration is zero it returns `undefined` for every time. That is correct:
records occupy no time, so each segment's half-open interval `[start, start)` is empty and contains
no instant. Some sleep-staging files have this shape. Index them by record with `readRecords`
instead.

```ts
import { gapAt } from 'edfcore';

const gap = gapAt(index, 3612.5);   // EdfGap, or undefined if a record covers that instant
gap?.durationSeconds;
gap?.endSeconds;                    // when the recording resumes
```

`gapAt` is the complement. When `segmentAt` returns `undefined`, a viewer knows only that there is
no data under the cursor; the `EdfGap` says how long the gap is and when data resumes. For any
instant strictly inside the recording, exactly one of the two returns a value.

## Envelope decimation

A twelve-hour recording at 256 Hz is about eleven million samples per channel, and a plot is a
thousand pixels wide. Taking every 11,000th sample is the wrong way to reduce one to the other: a
spike or a spindle is a handful of samples wide, so subsampling misses it and the trace looks flat
where the event was.

`readEnvelope` keeps the minimum and maximum of each bucket, at two numbers per pixel.

```ts
import { openEdf, readEnvelope, toPhysicalEnvelope, getSignal } from 'edfcore';

const recording = await openEdf(source);
const eeg = getSignal(recording.header, 'EEG Fpz-Cz');

const [chunk] = await readEnvelope(recording, {
  signalIndices: [eeg.index],
  startSeconds: 0,
  durationSeconds: recording.timeline.spanSeconds,
  buckets: 1000,
});

chunk.signals[0].min;
chunk.signals[0].max;
chunk.signals[0].counts;
```

The shape mirrors `readWindow`: an array of chunks, one per contiguous run, empty when the window
selects nothing. Memory is bounded by the record chunk rather than by the window, so an envelope
over a whole recording costs the buckets plus one chunk.

`buckets` applies per run, not per window. Each chunk gets the full count, so a window spanning two
gaps answers a 1000-pixel width with three chunks of 1000 buckets. Each run is divided evenly into
its buckets, so bucket widths differ from run to run. On a continuous file you get one chunk with
the count you asked for; when the runs have to share one axis, use `readEnvelopeAtResolution` below.

`buckets` is clamped to the sample count of the densest signal in the run, because more buckets than
samples would leave empty buckets that mean nothing.

The argument's type is `EnvelopeSelection`: a `WindowSelection` plus `buckets`, so everything
`readWindow` accepts is accepted here.

### What comes back

`readEnvelope` resolves to `EdfEnvelopeChunk[]`, one per contiguous run.

| field | type | what it is |
|---|---|---|
| `records` | `RecordRange` | the records this run covers |
| `startSeconds`, `startTicks` | `number`, `bigint` | the run's start on the recording's axis; the ticks are exact |
| `durationSeconds`, `durationTicks` | `number`, `bigint` | its span, on the same terms as `EdfChunk.durationTicks` |
| `bucketCount` | `number` | buckets in the grid, including empty ones |
| `secondsPerBucket` | `number` | the grid's resolution |
| `byteLength` | `number` | bytes read to produce it |
| `signals` | `EdfEnvelopeSignal[]` | one per signal you asked for, in that order |
| `precededByGap` | `EdfGap \| undefined` | the discontinuity before this run, if any |
| `diagnostics` | `EdfDiagnostic[]` | anything the decode found |

Read `bucketCount` before indexing; it is not always the `buckets` you asked for. `readEnvelope`
clamps it to the densest signal's sample count, so a short run returns fewer.
`readEnvelopeAtResolution` does not clamp: its count is `ceil(runTicks / bucketTicks)`, because
reducing it would shorten the grid rather than coarsen it. A 4-second run of a 2 Hz signal at 0.25 s
per bucket reports 16 buckets with 8 of them filled.

Each entry of `signals` is an `EdfEnvelopeSignal`:

| field | type | what it is |
|---|---|---|
| `signalIndex` | `number` | which signal, by header index |
| `min`, `max` | `Int32Array` | digital extremes per bucket; convert with `toPhysicalEnvelope`, not `toPhysical` |
| `counts` | `Int32Array` | samples that landed in each bucket; `0` is an ordinary answer |
| `sampleCount` | `number` | total reduced, i.e. the sum of `counts` |
| `firstSampleIndex` | `number` | index of the first sample in the run, on this signal's own grid |
| `startSeconds`, `startTicks` | `number`, `bigint` | where this signal's first sample sits |
| `outOfDigitalRangeCount` | `number` | samples outside the header's declared digital range |

Use `counts` to tell whether a bucket holds anything. `min` and `max` are `Int32Array`s, so an empty
bucket holds a digital `0` there, which is also a valid sample value. The next section explains why
that matters.

### Physical units

Use `toPhysicalEnvelope`, not `toPhysical`.

```ts
const { min, max } = toPhysicalEnvelope(eeg, chunk.signals[0]);
```

It returns an `EdfPhysicalEnvelope`: two `Float64Array`s, `min` and `max`, and no other fields. It
is a separate type from `EdfEnvelopeSignal` for the same reason `toPhysical` is a separate call from
`decodeDigital`: the digital extremes are what the file holds, and the physical ones are derived and
exist only when a signal has a scale.

The affine transform is decreasing when `bitValue` is negative. The spec allows this, and edfcore
reports it without rejecting the file. A decreasing map sends the smallest digital value to the
largest physical one, so mapping `min` to `min` would produce an envelope whose lower bound sits
above its upper bound, and a viewer would draw it inside out. `toPhysicalEnvelope` swaps the bounds
when it has to.

An empty bucket (`counts[i] === 0`) comes back as `NaN` in both arrays. `min` and `max` are
`Int32Array`s and cannot hold a sentinel outside the sample range, so an empty bucket holds a
digital `0`. Through the transform that becomes `bitValue * offset`, which is mid-scale for any
channel whose declared range is not centred on zero. On a 0..1000 channel it is 500, a plausible
reading that would be drawn as a flat line across the empty buckets. `NaN` cannot be mistaken for a
measurement, and plotting libraries break the line at it. `counts` is unchanged and remains the
authoritative answer to how many samples a bucket holds.

### Samples already in hand

```ts
import { envelopeOfSamples } from 'edfcore';
const envelope = envelopeOfSamples(chunk.signals[0], 1000);
```

### A resolution instead of a bucket count

`readEnvelope` takes `buckets`, which matches a pixel width. A time axis is usually set in seconds
per pixel, and converting that to a bucket count by hand means deciding how to round.

```ts
import { readEnvelopeAtResolution } from 'edfcore';

const chunks = await readEnvelopeAtResolution(recording, {
  signalIndices: [eeg.index],
  startSeconds: 0,
  durationSeconds: 40,
  secondsPerBucket: 30,
});
```

The bucket count is rounded up: 40 seconds at 30 seconds per bucket is two buckets, not one.
Rounding down would drop the last ten seconds. The last bucket of a run is short by the remainder
(40 s at 30 s per bucket is one full bucket and one of 10 s), and its `counts` entry shows by how
much.

Every chunk of one call has the bucket width you asked for, whatever the chunk's length. A chunk
covers one record-aligned contiguous run, which need not match the window: an EDF+D window spanning
a gap gives two runs of different lengths, and a contiguous window that does not begin on a record
boundary gives a run wider than the window. That depends on two things:

- The bucket count comes from each run's own span, not once from the window. Before 0.2.31 one count
  was handed to every chunk, so a window of 11 s asked at 1 s per bucket came back as 0.27 s per
  bucket in one chunk and 0.09 s in the other.
- The bucket a sample lands in is decided by **when it is**, not by dividing the run evenly into
  that count. Before 0.3.9 it was the latter, so the width still followed the run whenever the span
  was not a whole multiple of the request: a 100 s run at 30 s per bucket gave four buckets of 25 s
  while a 60 s run in the same call gave two of 30 s.

Widths that disagree cannot be drawn on one axis, and that is why this function exists separately
from `readEnvelope`.

A resolution finer than the sample interval is allowed and produces empty buckets: `counts[i]` is
`0`, and `toPhysicalEnvelope` converts them to `NaN`, where plotting libraries break the line. Until
0.3.30 the bucket count was clamped to the sample count. That is right for `readEnvelope`, whose
count is a pixel width, and wrong here, because the count is `ceil(run / secondsPerBucket)` and
reducing it shortens the grid: a 4 s run of a 2 Hz signal asked at 0.25 s per bucket came back as 8
buckets covering 2 s, with the second half of the run in the last one. A resolution fine enough to
need more buckets than `maxMaterializeBytes` allows is refused with an error that names the limit.

## Streaming iteration

`readWindow` returns every chunk at once. That suits a window you are about to draw, but not a whole
recording, because the array holds every sample the window covers.

```ts
import { streamRecords } from 'edfcore';

for await (const chunk of streamRecords(recording, {
  signalIndices: [0, 1],
  startSeconds: 0,
  durationSeconds: recording.timeline.spanSeconds,
  chunkRecords: 256,
})) {
  handle(chunk); // yours — named anything but `process`, which in Node is not a function
}
```

`chunkRecords` counts records, not bytes or seconds, because the record is the only unit every
signal in an EDF file shares. Channels sample at different rates, so a second of data is a different
number of samples on each channel. It defaults to 256.

The argument's type is `StreamSelection`: a `WindowSelection` plus `chunkRecords`, which sets peak
memory to a chunk's worth of records instead of the whole window.

Every argument is checked by the CALL, not by the first turn of the loop. `streamRecords` is a plain
function that validates and returns a generator. Until 0.6.118 it was a generator function, whose
body does not run until the first `next()`, so `streamRecords(recording)` with no selection returned
an object without error. The call and the first iteration can happen in different places: a pipeline
that built the stream in one function and consumed it in another got the refusal in the second, and
a stream that was built and then dropped never reported the mistake at all.

`signalIndices` is validated before the window is resolved, so a non-existent index or the
annotations channel is refused even when the window selects no records, with the same
`EdfChannelNotFoundError` that `readWindow` throws. Before 0.2.22, a window past the end, inside an
EDF+D gap or of zero duration reported a bad channel as "no data here". A valid selection over an
empty window still yields nothing and throws nothing; that is an ordinary result.

Chunks arrive in time order, never span a gap, and carry the same `precededByGap` a `readWindow`
chunk would. They come from `readRecords`, so a streamed chunk and a read chunk are the same
object in every respect, diagnostics included.

## Joining chunks

`readWindow` splits at every discontinuity, so a window over an EDF+D file arrives as one chunk per
contiguous run. Code that wants one array (a filter, an FFT, a CSV writer) has to join them, and a
plain join loses the gap.

```ts
import { mergeChunks } from 'edfcore';

const chunks = await readWindow(recording, selection);
const one = mergeChunks(chunks);      // throws if they are not joinable
```

Concatenating two runs five minutes apart produces an array in which sample `i` and sample `i + 1`
are five minutes apart, and every time derived from an index past the join is five minutes off, with
nothing in the result to show it. `mergeChunks` throws a `RangeError` instead: for a gap, for chunks
out of order or not adjacent, for a different signal selection, and for a chunk already narrowed by
`trimToWindow`. A record-adjacency check cannot see that last case, so the check compares
`firstSampleIndex` per signal. Trim after merging, not before.

The gap check does not depend on the index. `precededByGap` is `undefined` both when there is no gap
and when nothing looked for one, and `openEdf` returns a probed index that has not looked. So
`readRecords` by record number on an EDF+D file could hand `mergeChunks` two chunks a minute apart
with that field empty on both. Since 0.2.19 the check compares the chunks' own `startSeconds` in
exact ticks. Each chunk decoded its onset from its own bytes, so no index is needed.

A single chunk is returned unchanged, so the continuous case costs no allocation.

## Annotation queries

`readAnnotations` returns every event in a record range. The obvious way to narrow that list
compares `onsetSecondsFromFirstRecord`, which is float64 seconds divided out of an exact tick count,
so an onset and a bound that should be equal may not compare equal.

```ts
import {
  filterAnnotationsByTime,
  filterAnnotationsByText,
  countAnnotationsByText,
  annotationsAt,
} from 'edfcore';

const epoch = filterAnnotationsByTime(annotations, {
  startSeconds: 3600,
  durationSeconds: 30,
});

const wake = filterAnnotationsByText(annotations, 'Sleep stage W');
const stages = countAnnotationsByText(annotations);
const underCursor = annotationsAt(annotations, 3612.5);
```

Every comparison is on `onsetTicksFromFirstRecord`. Windows are half-open, so adjacent windows
partition a recording without double-counting an epoch that ends exactly on the boundary. An
annotation with a duration is returned when it overlaps the window. Requiring containment would
return nothing for a window inside a 30-second sleep epoch.

`annotationsAt` answers for a single instant, which is what a cursor needs. The window form cannot
do this: a zero-length window has a non-positive duration, which `filterAnnotationsByTime` refuses,
so the obvious call returns nothing at every position.

The window argument is an `EdfAnnotationWindow`, with only `startSeconds` and `durationSeconds`. It
is a separate type from `WindowSelection` because these calls read nothing and so have no channel to
name; they narrow an array you already hold. For the same reason it is the only window type in the
package that never touches a `ByteSource`.

### Which onset field to compare

An annotation carries its onset four ways, and two of them are exact.

| Field | Axis | Exact |
|---|---|---|
| `onsetTicks` | header start time | yes |
| `onsetTicksFromFirstRecord` | start of record 0 | yes |
| `onsetSecondsFromHeaderStart` | header start time | no — float64 |
| `onsetSecondsFromFirstRecord` | start of record 0 | no — float64 |

`resolveTimeWindow`, `readWindow` and `readEnvelope` all put `t = 0` at the start of record 0, so
`onsetTicksFromFirstRecord` is the field that lines up with a window you have read. It differs
from `onsetTicks` by the sub-second start offset a file may declare in record 0's timekeeping TAL:
identical on a file that declares none, and up to a second apart on one that does.

Before 0.2.10 these queries compared `onsetTicks`, which put events in the neighbouring window on
files that declare an offset.

`filterAnnotationsByText` matches a string exactly, because annotation vocabularies are controlled
and a substring match on `W` would also catch spellings like `W/REM`. Pass a `RegExp` or a
predicate when you want something looser.

The match is verbatim on both sides. `annotation.text` is the TAL's bytes as written and is never
trimmed, so an event a scorer spelled `'Sleep stage W '` is not matched by `'Sleep stage W'`. The
result is an empty list, not an error. For a file whose labels carry padding, trim in a predicate:
`filterAnnotationsByText(events, (t) => t.trim() === label)`.

## The sample grid

The obvious way to find the sample at 3600 s is `Math.round(seconds * signal.sampleRateHz)`, and it
fails in three ways.

| Problem | Consequence |
|---|---|
| `sampleRateHz` is `samplesPerRecord / recordDurationSeconds` | 128 samples over 0.3 s is 426.666… with no exact float representation, and the index drifts by one over a long recording |
| `sampleRateHz` is `undefined` for a zero record duration | legal EDF, and some sleep-staging files use it; the expression yields `NaN` without an error |
| Rounding rather than flooring | a window boundary lands one sample late |

```ts
import { gridSampleIndexAt, gridSampleStartTicks, gridSampleStartSeconds } from 'edfcore';

const { sampleIndex, recordIndex, sampleWithinRecord } = gridSampleIndexAt(
  eeg,
  3600,
  recording.header.recordDurationTicks,
);

const ticks = gridSampleStartTicks(eeg, sampleIndex, recording.header.recordDurationTicks);
```

These do the arithmetic in integers on `(record, sampleWithinRecord)`, the same rule `trimToWindow`
follows, and throw a `RangeError` for a zero record duration rather than returning `NaN`.

> **Renamed in 0.3.0.** These three were `sampleIndexAt`, `sampleStartTicks` and
> `sampleStartSeconds`. Only the names changed, not the behaviour; the old names did not say which
> of two different quantities they return. See [Migrating to 0.3](/docs/migrating-to-0-3) for the
> find-and-replace, and note that the new names begin with `grid`. The recording-aware functions
> below are a separate family, not the renamed ones. On a discontinuous file
> `gridSampleStartSeconds(signal, 12, d)` and `sampleStartSecondsOf(recording, i, 12)` answer `3`
> and `10` for the same sample.

> **These measure the signal's own sample grid, not the recording clock.**
> Sample `n` is the `n`th sample the file stores for that signal, at
> `n * recordDuration / samplesPerRecord`. On a contiguous recording that is also elapsed recording
> time, so the two are the same number and the difference is easy to miss.
>
> On a discontinuous file they differ. Samples are adjacent in the array across a gap while their
> times are not, so on a file with a seven-second hole after record 2,
> `gridSampleStartSeconds(signal, 12, d)` returns `3` for a sample whose record begins at `10`, and
> `gridSampleIndexAt(signal, 10, d)` names record `10` of a six-record file. Their arguments are a
> signal, a number and a record duration, with no index or timeline, so a gap is not among their
> inputs.
>
> For a file that may be discontinuous, use the recording-aware pair below instead.

### The recording-aware form

```ts
import { sampleAt, sampleStartTicksOf, sampleStartSecondsOf } from 'edfcore';

sampleAt(recording, eeg.index, 3612.5);          // EdfSampleLocation, or undefined
sampleStartSecondsOf(recording, eeg.index, 940); // when sample 940 actually starts
```

These take the recording, which includes its gaps, so they answer the question people usually mean.
On a contiguous file they agree with the grid functions exactly (a test asserts that sample by
sample). On a discontinuous one they differ by the gaps, and `sampleAt` can return `undefined`,
which the grid functions cannot: no sample exists at that instant because it falls in a gap, before
the recording, or after it. `gridSampleIndexAt`, given only a signal and a record duration, always
returns an index, including one past the end of the file.

They refuse a probed index on a file with gaps, for the same reason `segmentAt` does.
`index.locate(seconds)` remains the read-based form; `contiguityOf(index)` tells you which regime
you are in.

There is a third regime. Where records overlap (the timeline reports
`RECORD_ONSET_SPACING_VIOLATION`), two samples start at the same instant, so
`sampleAt(sampleStartSecondsOf(recording, i, i))` can return a sample other than `i`. That result is
correct: the sample it names does start at the requested instant, and nothing distinguishes two
samples that both do. If you round-trip an index through an instant, check `contiguityOf(index)`
first, or compare the instants instead of the indices.

`gridSampleStartTicks` rounds up to a whole tick. A sample boundary need not fall on one: 128
samples over 0.3 s puts sample 1 at 23,437.5 ticks, and 100 ns is the finest unit edfcore has.
Truncating would return a tick inside the previous sample, and `gridSampleIndexAt` would map it back
to that sample. Rounding up keeps the two functions inverse for every index.

## The BioSemi Status channel

A BioSemi ActiveTwo writes BDF files whose last channel is labelled `Status`. Its 24-bit samples are
a bit field the amplifier latched at each sample, not a measurement. The low 16 bits are the
parallel trigger input.

```ts
import { getStatusSignal, readTriggers, decodeStatusWord } from 'edfcore';

if (getStatusSignal(recording.header) !== undefined) {
  const events = await readTriggers(recording, {
    startSeconds: 0,
    durationSeconds: recording.timeline.spanSeconds,
  });
}
```

`readTriggers` reports one event per change of the trigger word, not one per sample. A parallel
trigger is held for as long as the stimulus computer asserts it, so the transitions carry the
information. A return to `0` is reported too, because the release time gives the trigger its
duration.

The argument's type is `TriggerSelection`, the only selection in the package without
`signalIndices`: `readTriggers` locates the Status channel itself. A 24-bit EEG sample decoded as a
trigger word yields plausible-looking events from ordinary data, so this call gives you no way to
point it at the wrong channel.

### The two types

`readTriggers` resolves to `EdfTriggerEvent[]`; `decodeStatusWord` returns one `EdfStatusWord`.

| `EdfTriggerEvent` | type | what it is |
|---|---|---|
| `sampleIndex` | `number` | Status samples from the start of the file — a position, not a time |
| `seconds`, `ticks` | `number`, `bigint` | elapsed recording time; compare with the ticks, never the float |
| `trigger` | `number` | the code now in force, `0` on release |
| `status` | `EdfStatusWord` | the whole word this event was decoded from |
| `precededByGap` | `EdfGap \| undefined` | set on the event whose tick is a run's resume instant, and on no other |

Every event carries its full status word in `status`, so a rig that encodes something in the bits
above the trigger field can be read without a second pass.

| `EdfStatusWord` | type | what it is |
|---|---|---|
| `raw` | `number` | all 24 bits, unsigned |
| `trigger` | `number` | the low 16 — the parallel input |
| `newEpoch` | `boolean` | bit 16 |
| `cmsInRange` | `boolean` | bit 20 |
| `batteryLow` | `boolean` | bit 22 |

The table further down lists which bits are *not* these. edfcore had that distinction wrong until
0.3.54.

### Times and the window

`seconds` and `ticks` are elapsed recording time on the same axis as everything else: `t = 0` is the
start of record 0, matching `chunk.startSeconds` and the bounds you pass here. Each event is timed
from its own record's actual onset, so on an EDF+D file the times include the gaps. `sampleIndex` is
a different quantity, a count of Status samples from the start of the file, and a time derived from
it would place every event after a gap early by the length of the gap. Before 0.2.18 edfcore did
that: a stimulus the hardware latched at 10 s was reported at 2 s.

Events outside the window are never returned, even though the scan itself is record-aligned. The
first in-window sample always produces an event carrying the code in force at that instant, whether
or not it is a transition. A whole-file read follows the same rule at `t = 0`, so aligned and
unaligned windows behave alike. To get only assertions, filter on `trigger`:

```ts
const onsets = (await readTriggers(recording, window)).filter((e) => e.trigger !== 0);
```

A gap counts as a left edge too. The running trigger state does not carry across one, so the first
in-window sample of every contiguous run produces an event.

`precededByGap` is the same `EdfGap` an `EdfChunk` carries, and is `undefined` on a probed index for
the same reason. It goes on the event whose tick is the run's resume instant, and on no other. A
window that begins part-way into the first record after a gap therefore yields events, none of which
carries it: the gap precedes the run, not whichever sample the window happened to include first,
which can be a whole record later.

Until 0.3.13 the state carried across a gap, so a code held before and after a five-minute gap
returned a single event, and a consumer differencing consecutive events read one 308-second epoch
out of eight seconds of recording. No records exist between two segments, so what the trigger did
there is unknown, and reporting no event implied that it did nothing. A contiguous file has one run
and is unaffected.

`decodeStatusWord` masks the sample back to 24 unsigned bits first. `decodeDigital` sign-extends
BDF samples, as it must for a measurement, so a Status word with bit 23 set arrives negative.

Only the bits BioSemi documents are named: trigger, `newEpoch`, `cmsInRange` and `batteryLow`. `raw`
carries all 24, because a wrong trigger code is worse than none.

| Bit | Meaning | Exposed as |
|---|---|---|
| 0–15 | the sixteen parallel trigger inputs | `trigger` |
| 16 | a new epoch was started | `newEpoch` |
| 17–19, 21 | speed bits 0–2 and 3 | `raw` only |
| 20 | CMS is within range | `cmsInRange` |
| 22 | the battery is low | `batteryLow` |
| 23 | the amplifier is an ActiveTwo MK2 | `raw` only |

The flags are not the two bits directly above the trigger field: 17 and 18 are speed bits. Until
0.3.54 `cmsInRange` read speed bit 0 and `batteryLow` read speed bit 1, so both quality flags were
wrong in both directions while `trigger` and `newEpoch` were right.

This is file access, not analysis. The codes were written by the hardware at acquisition time, like
an EDF+ annotation, and nothing here inspects a biosignal.

## Text formatters

```ts
import { formatHeader } from 'edfcore';
import { formatValidationReport } from 'edfcore/validate';

console.log(formatHeader(recording.header));
console.log(formatValidationReport(report, { header: recording.header }));
```

`formatHeader` omits patient identification unless you pass `{ includePatientId: true }`. A header
carries a name and a birth date, and this string is likely to be pasted into an issue or a log, so
the default leaves them out. The data is still on `header.patient`.

Neither formatter fills in a missing value. An unresolved date prints as `unknown`, and an undefined
rate prints as an em dash, not `0 Hz` or `Infinity`.

The length line is labelled by what it measures. On a continuous file it is `duration`. On an EDF+D
or BDF+D file it is `covered`, and two lines under it say that the gaps are not in the number and
that `buildRecordIndex` reports the span. The header alone does not hold the span: it is the last
record's onset minus the first's, and those are stored in the timekeeping TALs. A four-record file
with an hour-long gap used to print `duration 00:00:04` for a recording that reaches 3604 s.

`formatAnnotations` is the third formatter, for a hypnogram or an event list:

```ts
import { formatAnnotations } from 'edfcore';

console.log(formatAnnotations(annotations, { maxItems: 20 }));
// 00:00:00.000                Sleep stage W
// 08:30:30.000  00:02:00.000  Sleep stage 1
```

The clock is computed from `onsetTicksFromFirstRecord` by integer division, not from the float
seconds. People copy times from an event list into other tools, and a millisecond field derived from
a float can be off by one. Hours do not wrap at 24, because recordings can run for 30 hours and
`30:12` is clearer than `06:12` on day two. A negative onset prints as negative: EDF+ measures
onsets from the header start time, a recording may begin after its first annotation, and clamping to
zero would move the event.

`formatValidationReport` leads with the severity counts and the distinct codes sorted by how much of
the file each affects, then a capped sample of individual entries. A sweep over a damaged file can
produce six figures of diagnostics (`TIMEKEEPING_TAL_MISSING` is per record), and printing them all
would bury the summary.

### The options types

Each formatter's options type is exported from the same entry point as the function. Use it to build
options ahead of the call, or to accept them in a wrapper of your own.

`FormatHeaderOptions`, from `edfcore`:

| field | default | what it does |
|---|---|---|
| `includePatientId` | `false` | print the identification line. Off by default, because this string tends to get pasted into issues and logs |
| `diagnosticsHint` | `true` | append "Call formatDiagnostics(header.diagnostics) for the detail" under the counts. Turn it off if you already print that detail, as `edfcore header` does |

`FormatAnnotationsOptions`, from `edfcore`:

| field | default | what it does |
|---|---|---|
| `maxItems` | every row | rows to print. The count of the rest is stated either way. A number: `Infinity` for no cap, and anything that is not a number (a flag or a query parameter still in its text form) is refused rather than coerced |
| `includeChannel` | `false` | show the `description@@channel` label EDF+ allows. Off because most files carry none |

`FormatReportOptions`, from `edfcore/validate`:

| field | default | what it does |
|---|---|---|
| `header` | none | only used to name signals; a report reads fine without it |
| `maxItems` | `20` | individual diagnostics to print. The counts above them are the summary. Refused rather than coerced when it is not a number, the same as everywhere else the option appears |
| `redactFields` | none | forwarded to `formatDiagnostics`; pass `['patientId', 'recordingId']` before a report leaves your machine (see the redaction note on the [CLI reference](/docs/cli)) |

The two defaults point opposite ways on purpose. `includePatientId` is off until you turn it on,
because forgetting it would put a person's name in an issue tracker. `diagnosticsHint` is on until
you turn it off, because forgetting it costs one redundant line.

`formatDiagnostics` takes `FormatDiagnosticsOptions`, which is the same shape one level down:
`color`, `maxItems`, and the `redactFields` the report forwards to it.

The options argument itself has to be an object. `formatAnnotations(annotations, 20)`, written to
get twenty rows, has no `maxItems` property, so until 0.6.130 the limit was read as absent, the
default applied, and every annotation printed with no `... and N more` line. All three formatters
now refuse a bare number. `undefined` and `null` still mean "no options".


## The CLI

The command line has its own page: [CLI reference](/docs/cli). Its `header`, `validate`, `events`,
`signals`, `gaps` and `json` commands run these helpers and add an exit code.
