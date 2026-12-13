---
title: Annotations
description: Read EDF+ events (onsets, durations, text and channel labels) and convert an event time into an exact sample index.
section: Guides
order: 4
lead: EDF+ stores events as text inside one of the signals. Read them with readAnnotations, pick one of the two onset conventions, and use integer arithmetic to turn an event time into a sample index without drift.
---

## Where the events live

EDF+ adds events to the format as an extra channel. One signal in the header is labelled
`EDF Annotations`, or `BDF Annotations` in a BDF+ file. edfcore accepts either label in either
family, because the label names the channel's *role*. In every data record, that signal's block of
bytes holds text instead of samples.

The text is a Time-stamped Annotations List, a TAL:

```text
Onset [ 0x15 Duration ] 0x14 *( Text 0x14 ) 0x00
```

The onset carries a mandatory sign. The duration never does. `0x14` terminates the timestamp and
each text run, `0x15` separates onset from duration, and `0x00` ends the TAL. A record's region
holds as many TALs as fit, and the rest of the region is `0x00` padding.

The region is exactly `samplesPerRecord * bytesPerSample` bytes. The annotations signal declares a
`samplesPerRecord` like any other, and that number is what buys the writer room for text. A signal
declaring 60 samples in a 2-byte EDF file gives every record 120 bytes of annotation space:

```ts
const { header } = recording;
const region = header.signals[header.annotationSignalIndices[0]];

region.kind;              // 'annotations'
region.label;             // 'EDF Annotations'
region.samplesPerRecord;  // 60
region.recordByteLength;  // 120 — the region size, per record
region.recordByteOffset;  // 768 — where it begins inside each record
region.scale;             // undefined — there is nothing to scale
```

Parsing stops at the end of that region. A TAL with no terminating `0x00` before the region ends is
discarded, not continued into the next signal's block. Those bytes are samples, and decoding them as
text would produce annotations that are not in the file.

## How do I read EDF+ annotations and event times?

`readAnnotations` takes a recording and a record range, and returns everything in it:

```ts
import { openEdf, readAnnotations } from 'edfcore';
import { fileSource } from 'edfcore/node';

const source = await fileSource('./study.edf');
const recording = await openEdf(source);

const { annotations, recordOnsetTicks, diagnostics } = await readAnnotations(recording, {
  start: 0,
  count: recording.header.recordCount,
});

for (const event of annotations) {
  console.log(event.onsetSecondsFromFirstRecord, event.durationSeconds, event.text);
}
// -0.75 undefined pre-stimulus baseline
// 1     30        Sleep stage W
// 1.25  undefined spike
// 2     30        Sleep stage 1

// fileSource opens a descriptor and closing it is yours.
await source.close();
```

The record range is required and has no default. Annotation regions are interleaved with the samples
inside each record, so reading the events means reading the records. A full-file scan reads every
byte of every record:

```text
a 200-record file with 632-byte records

{ start: 0, count: 200 }   one read of 126,400 bytes   the whole file
{ start: 0, count:  10 }   one read of   6,320 bytes
```

On a twelve-hour study, a full scan reads or downloads the whole file. Writing
`{ start: 0, count: recording.header.recordCount }` at the call site keeps that cost visible in your
code. See [large files](/docs/large-files) for the read patterns of every other call.

One annotation object is produced per non-empty **text run**, not per TAL. A TAL carrying two texts
at the same timestamp yields two annotations that share an onset and a duration. Empty runs are
dropped, since an empty text is how the grammar terminates a timestamp.

The list is sorted by `onsetTicks`, then `signalIndex`, then `byteOffsetInRecord`, then the order
the TALs appear on disk. That order is total and is pinned by a test, so two runs over the same
file produce the same array.

## The timekeeping TAL

EDF+ specification 2.2.1 reserves the first TAL of the first annotations signal in every data record
for timekeeping. It carries that record's own start time relative to the header startdate/starttime,
no duration, and one empty text:

```text
+13.25 0x14 0x14 0x00
```

"First" means position: if a record's slot-0 TAL is malformed, its second TAL is not promoted into
the timekeeping role.

edfcore removes it from `annotations` and returns it separately:

```ts
result.recordOnsetTicks;  // BigInt64Array, one entry per record in the decoded range
```

There is one entry per record, with no holes and no sentinel values. A record whose timekeeping TAL
is missing or unparseable gets the derived onset `start + recordIndex * recordDuration`. edfcore
also reports a `TIMEKEEPING_TAL_MISSING` diagnostic naming that record. This array is the primitive
every timeline in edfcore is built from. See [discontinuous recordings](/docs/discontinuous).

A plain EDF or BDF file has no annotations signal. `readAnnotations` still works on it and returns
an empty list with no diagnostics. `recordOnsetTicks` is the arithmetic grid
`recordIndex * recordDuration`, which is what a record onset means in a file that doesn't store one.

## Two onset conventions

An onset written `+13.25` is 13.25 seconds after a reference point, and EDF+ readers do not agree on
which one.

The spec (EDF+ 2.2.4) measures from the header's startdate and starttime. The header start time is
only accurate to the second, because it is an `hh.mm.ss` field. The true start of record 0 is the
onset in record 0's own timekeeping TAL, which may be a sub-second value in `[0, 1)`. The two
reference points differ by that offset. EDFlib, pyEDFlib and MNE all report from the second one.

edfcore reports both, as two separately named fields:

| field | measured from | exact | value in the example below |
|---|---|---|---|
| `onsetSecondsFromHeaderStart` | the header startdate/starttime, verbatim on disk | no | `1.25` |
| `onsetSecondsFromFirstRecord` | the true start of record 0 | no | `1` |
| `onsetTicks` | the header startdate/starttime, verbatim on disk | yes | `12500000n` |
| `onsetTicksFromFirstRecord` | the true start of record 0 | yes | `10000000n` |

They differ by `recording.timeline.startOffsetSeconds`, which is record 0's timekeeping onset
(`0.25` in the example file):

```ts
recording.timeline.startOffsetSeconds;  // 0.25
recording.timeline.startOffsetTicks;    // 2500000n

event.onsetSecondsFromHeaderStart;      // 1.25
event.onsetSecondsFromFirstRecord;      // 1
event.onsetTicks;                       // 12500000n
event.onsetTicksFromFirstRecord;        // 10000000n
```

`onsetSecondsFromFirstRecord` is the one that lines up with everything else edfcore reports. `t = 0`
in this library is the start of record 0. `chunk.startSeconds`, `segment.startSeconds`,
`gap.durationSeconds` and the bounds you pass to `readWindow` and `trimToWindow` all live on that
axis. Use `onsetSecondsFromHeaderStart` when you compare against a wall clock, a paper report, or
another tool that quotes the on-disk value.

edfcore exposes two named fields instead of one field plus an option. The wrong convention shifts
every event in the recording by the sub-second offset, which is too small to notice by eye and large
enough to move an ERP epoch to the other side of a stimulus.

> **Note**
> When the decoded range does not start at record 0, record 0's start is not in the bytes you asked
> for. edfcore derives it as `onset(first decoded record) − recordIndex × recordDuration`. That is
> exact for a contiguous file and wrong by the elapsed gaps for an EDF+D one, so the derived value
> is used only when it lands inside `[0, 1)`. Otherwise rebasing is switched off and the two fields
> come back equal. Decode from record 0 whenever you intend to use `onsetSecondsFromFirstRecord`.

## How do I convert an event onset to a sample index?

Both seconds fields are float64 and both are lossy. The exact value is `onsetTicks`, a `bigint`
count of 100 ns ticks:

```ts
event.onsetTicks;                  // 12500000n — from the header start time
event.onsetTicksFromFirstRecord;   // 10000000n — from the start of record 0
event.onsetRaw;                    // '+1.25' — the digits exactly as the file wrote them
```

There are two exact fields because both axes have a use. `onsetTicks` is the number the file wrote,
which is what you want when reconciling against a wall clock or another system's export.
`readAnnotations` supplies the rebasing origin from the timeline, so a partial range answers the
same as a whole-file one. It could not derive that origin on its own: a range that does not contain
record 0 has to infer it from an observed onset, which only works while the records in between are
contiguous, and on an EDF+D file the inference lands outside `[0, 1)` and the rebasing switches off.
Before 0.2.28, `readAnnotations(recording, chunk.records)` (the pairing this page recommends)
reported the same event a quarter of a second later than a whole-file decode did. Calling
`decodeAnnotations` directly on such a range still needs `startOffsetTicks` passed by hand.

`onsetTicksFromFirstRecord` is on the axis every read in edfcore uses: `resolveTimeWindow`,
`readWindow` and `readEnvelope` all put `t = 0` at the start of record 0. Compare it against a
window you have read. It is the tick form of `onsetSecondsFromFirstRecord`.

Onsets are parsed digit by digit into `bigint`, and neither `parseFloat` nor `Number()` is used on
that path. Onsets written `+0.1` and `+0.3` reach you as integers, so equality, ordering and
subtraction follow the digits on disk, not binary floating-point rounding. Use `onsetTicks` for
sorting, grouping into epochs and testing whether two markers coincide:

```ts
const stimulus = annotations.find((a) => a.text === 'stim');
const response = annotations.find((a) => a.text === 'button');

if (stimulus !== undefined && response !== undefined) {
  const latencyTicks = response.onsetTicks - stimulus.onsetTicks;  // exact
  console.log(Number(latencyTicks) / 10_000, 'ms');                // 10^4 ticks per millisecond
}
```

Fractional digits beyond the seventh are below tick resolution and are truncated, not rounded. A
rounded onset names a time that is in no file, and for a stimulus marker that can be the difference
between a pre- and a post-stimulus sample. The extra digits must still be digits: `+1.00000000x`
fails the grammar and is reported, not accepted.

`onsetRaw` keeps the original text, so a round-trip through edfcore never loses precision you had.

## Durations

A TAL carries a duration only when it contains a `0x15` separator. When it does not, all three
duration fields are `undefined`:

```ts
event.durationSeconds;  // 30 | undefined
event.durationTicks;    // 300000000n | undefined
event.durationRaw;      // '30' | undefined
```

A missing duration is `undefined`, not `0`. On disk, an instantaneous marker and an event whose
writer omitted the duration look the same, and edfcore does not distinguish them. A duration never
carries a sign. If a `0x15` is followed by something that isn't `1*DIGIT [ "." 1*DIGIT ]`, the whole
TAL is malformed: it is skipped with a `TAL_MALFORMED` diagnostic, not partly read.

## Negative onsets

An onset before the file start is legal EDF+ and is how a pre-stimulus event is written:

```ts
event.onsetSecondsFromHeaderStart;  // -0.5
event.onsetTicks;                   // -5000000n
```

edfcore reports `NEGATIVE_ANNOTATION_ONSET` for it at severity `info`, which means the file is
correct and nothing needs fixing. The diagnostic is emitted once per `readAnnotations` call, not
once per event.

Arithmetic on onsets has to handle negative values. `bigint` division truncates toward zero, which
is not flooring for a negative value, and using it unchanged puts a pre-stimulus event one sample
late. The worked example below floors explicitly.

## `description@@channel`

EDF+ scopes an event to a channel by suffixing the description with `@@` and the channel's label.
edfcore splits it at the last `@@`, because the channel label is the suffix and the description may
contain anything:

```ts
event.text;          // 'spike'
event.channelLabel;  // 'EEG Fpz-Cz'
```

A trailing `@@` with nothing after it is not a channel label, and the text keeps it as written.
`@@Fp1` with nothing before it gives an empty description and the channel, because the run itself is
not empty.

`channelLabel` is the text from the file and is not resolved to a signal; the writer may have scoped
an event to a channel that is not in this file. Resolve it yourself when you need the signal, and
handle the case where nothing matches:

```ts
import { findSignals } from 'edfcore';

const [target] = event.channelLabel === undefined
  ? []
  : findSignals(recording.header, event.channelLabel);
```

`findSignals` returns every match. Some published files repeat a label (CHB-MIT has `T8-P8` twice),
and `getSignal` throws `EdfAmbiguousChannelError` for them instead of picking one.

## More than one annotations signal

EDF+ permits several. All of them are read by default, and only the first one carries timekeeping:

```ts
recording.header.annotationSignalIndices;  // [1, 2]
```

The first TAL of signal 2 is an ordinary annotation, and it stays in the list.

Restrict the read with `signalIndices` when you only want one of them:

```ts
const result = await readAnnotations(
  recording,
  { start: 0, count: recording.header.recordCount },
  { signalIndices: [2] },
);
```

If you leave out the file's first annotations signal, no timekeeping TAL is read. Every entry of
`result.recordOnsetTicks` then falls back to the nominal grid, and no diagnostic is emitted for it.
Read all of them when you need both a secondary signal's events and the true record onsets.

Passing a data signal index throws a plain `RangeError`, not an `EdfError`, because the mistake is
in the call and not in the file:

```ts
await readAnnotations(recording, records, { signalIndices: [0] });
// RangeError: signal 0 is not an annotation signal. This file's
// annotation signals are [1]. Next: pass one of those, or omit signalIndices to read them all.
```

An index the file does not have throws `EdfChannelNotFoundError` carrying `selector` and
`availableLabels`, as every other read that takes a signal index does.

## Provenance

Each annotation records where it was stored, down to the byte:

| field | meaning |
|---|---|
| `signalIndex` | which annotations signal held it |
| `recordIndex` | which data record it was stored in |
| `byteOffsetInRecord` | offset of the text run within that record |
| `onsetRaw`, `durationRaw` | the digits exactly as written |
| `textEncoding` | `'utf-8'` or `'latin-1-fallback'` |

`recordIndex` is where the event was *stored*, which is not necessarily the record its onset falls
in. Writers usually put an event in the record covering it, but nothing in the format requires
that, so use the onset for time and `recordIndex` only for provenance.

With `recordIndex` and `byteOffsetInRecord` you can find the bytes in a hexdump:
`header.headerByteLength + recordIndex * header.recordByteLength + byteOffsetInRecord`.

## Text encoding

Annotation text is UTF-8 in EDF+. edfcore decodes it with a strict decoder, so invalid UTF-8 is
detected instead of being replaced with `U+FFFD`. A run that fails is decoded as ISO-8859-1, and
`textEncoding` records the fallback:

```ts
event.text;          // 'café'
event.textEncoding;  // 'latin-1-fallback'
```

The fallback also raises `ANNOTATION_TEXT_NOT_UTF8`, carrying the offending bytes:

```text
warning [ANNOTATION_TEXT_NOT_UTF8] annotation region of signal 1 ("EDF Annotations") in record 0:
the text run is not valid UTF-8 and was decoded as ISO-8859-1 instead. ...
  at byte offset 810 (4 bytes), annotation region, signal 1, record 0
  raw: "caf\xe9"
  bytes: 63 61 66 e9  |caf.|
  spec: EDF+ specification 2.2 (the 'EDF Annotations' signal)
```

Latin-1 is a guess, but it maps every byte to one character and back, so no bytes are lost. If your
writer used a different code page, `byteOffsetInRecord` and the diagnostic's `rawBytes` give you the
bytes to decode yourself.

Text is returned as written. It is not trimmed or case-folded, and a leading byte-order mark is kept
as a character.

## From an event onset to a sample index

`Math.round(onset * sampleRateHz)` drifts. `sampleRateHz` is derived: a file declaring 256 samples
in a 3-second record has a rate of 85.333… Hz, which no float holds exactly, and the error grows
with time. When the record duration is zero, which is legal EDF, the rate is `undefined`.

Do it in integers instead. Every quantity below comes from the header as written:

```ts
import { openEdf, readAnnotations, readRecords, getSignal, toPhysical } from 'edfcore';
import { fileSource } from 'edfcore/node';

const source = await fileSource('./study.edf');
const recording = await openEdf(source);
const { header, timeline } = recording;
const signal = getSignal(header, 'EEG Fpz-Cz');

const { annotations } = await readAnnotations(recording, {
  start: 0,
  count: header.recordCount,
});

/** `recordDurationTicks` is positive; bigint `/` truncates, so negatives need the correction. */
function floorDiv(a: bigint, b: bigint): bigint {
  const quotient = a / b;
  return a % b === 0n || a > 0n ? quotient : quotient - 1n;
}

function sampleIndexOf(onsetTicks: bigint): bigint {
  // 1. Put the event on edfcore's axis, where t = 0 is the start of record 0.
  const elapsedTicks = onsetTicks - timeline.startOffsetTicks;
  // 2. Sample n sits at n * recordDuration / samplesPerRecord. Invert that, in ticks.
  return floorDiv(elapsedTicks * BigInt(signal.samplesPerRecord), header.recordDurationTicks);
}

for (const event of annotations) {
  if (!event.text.startsWith('Sleep stage')) continue;

  const sampleIndex = sampleIndexOf(event.onsetTicks);
  // 3. A pre-stimulus event lands before the first sample; there is nothing to read.
  if (sampleIndex < 0n || sampleIndex >= BigInt(signal.sampleCount)) continue;

  // 4. Records are the unit of I/O, so split the index into a record and an offset in it.
  const samplesPerRecord = BigInt(signal.samplesPerRecord);
  const recordIndex = Number(sampleIndex / samplesPerRecord);
  const offsetInRecord = Number(sampleIndex % samplesPerRecord);

  const chunk = await readRecords(recording, {
    records: { start: recordIndex, count: 1 },
    signalIndices: [signal.index],
  });
  // 5. One signal was asked for, so there is one here — but the index has to be narrowed.
  const [series] = chunk.signals;
  if (series === undefined) continue;
  const microvolts = toPhysical(signal, series.digital);

  console.log(event.text, sampleIndex, microvolts[offsetInRecord]);
}
// Sleep stage W 256n 0.007629510948348211
// Sleep stage 1 512n 0.007629510948348211

// fileSource opens a descriptor and closing it is yours.
await source.close();
```

Step by step:

Step 1 rebases the onset. `onsetTicks` is measured from the header start time; every other time in
edfcore is measured from the start of record 0. Subtracting `timeline.startOffsetTicks` moves the
event onto the same axis as `chunk.startSeconds` and `trimToWindow`'s bounds. Both values are exact
ticks, so nothing is lost. (`onsetSecondsFromFirstRecord` is this same quantity as a float: use it
for display, and the ticks for arithmetic.)

Step 2 does the conversion. Sample *n* of a signal starts at
`n × recordDuration / samplesPerRecord`, so the sample containing time *t* is
`floor(t × samplesPerRecord / recordDuration)`. In ticks, that is one `bigint` multiply and one
floored divide. It needs no sample rate and no float bound, and nothing is divided before the
comparison. The floor matters for negative onsets: `bigint` division truncates toward zero, which
rounds a pre-stimulus event *up*, toward the file start, by one sample.

Step 3 handles events outside the samples. A negative index means the event precedes the recording,
which is normal for pre-stimulus markers. `signal.sampleCount` is `samplesPerRecord × recordCount`,
so the upper bound catches an event stamped past the end.

Step 4 turns a sample index into a read. `sampleIndex` is non-negative by now, so plain `/` and `%`
on the `bigint` already floor. `chunk.signals[0].firstSampleIndex` comes back as
`recordIndex × samplesPerRecord`, which confirms that the two agree.

Each signal has its own grid. Run the same function with a 128 Hz channel's `samplesPerRecord` and
you get that channel's index for the same instant. Do not reuse an index computed for another
signal.

> **Warning**
> This formula assumes record *r* starts at `r × recordDuration`, which holds for EDF, BDF and
> EDF+C but not for EDF+D. On a discontinuous file it gives you a position on the *time* axis,
> which is not a position on the sample grid: the samples do not exist during a gap. Use
> `index.locate(seconds)` to find the record first. See
> [discontinuous recordings](/docs/discontinuous).

## Where to go next

- [Discontinuous recordings](/docs/discontinuous): what the timekeeping TALs mean when the
  recording has gaps in it, and how to read across one.
- [Diagnostics](/docs/diagnostics): the TAL and timekeeping codes in full, and what `strict` does
  to them.
- [Reading signals](/docs/reading-signals): chunks, `trimToWindow`, and the sample grid these
  onsets are being mapped onto.
