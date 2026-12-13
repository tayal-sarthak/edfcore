---
title: Discontinuous recordings
description: Detect gaps in an EDF+D file, build a complete record index, and read across a discontinuity.
section: Guides
order: 5
lead: An EDF+D recording has gaps, and each record's start time is stored only inside the file. edfcore reads those times to find the gaps, some calls throw until it has, and a window that spans a gap comes back as one chunk per contiguous run.
---

## What a discontinuity is

A data record in EDF is a fixed slice of time (one second, thirty seconds, whatever the header
declares). In a continuous recording, record *r* begins at `startOffset + r × recordDuration`, so
you can compute which record holds any instant without reading the file.

In a discontinuous recording you can't. The records are still fixed-length and still stored back
to back on disk, but the time between two adjacent records can be anything. Each record's start is
stored in that record's timekeeping TAL, so to know where record 3 sits on the time axis you have
to read record 3.

```text
record         0     1     2   │← 10 s gap →│    3     4     5
starts at     0s    1s    2s   │  3s .. 13s │   13s   14s   15s
byte offset  768  1400  2032   │            │  2664  3296  3928
```

This is common. A sleep study pauses while the amplifier is disconnected for a bathroom break.
Long-term epilepsy monitoring saves only the minutes around each detected event and drops the
hours between them. A telemetry system reconnects after a dropout. None of these files is corrupt.
EDF+D exists so that a writer can mark a gap instead of joining the two halves.

Reading such a file as if it were contiguous puts record 3 at t = 3 s when it starts at t = 13 s.
Nothing throws and the waveform looks normal, but every event you align against it is ten seconds
off.

## Detecting a gap

Use two header fields and one comparison on the timeline:

```ts
import { openEdf } from 'edfcore';
import { fileSource } from 'edfcore/node';

const source = await fileSource('./overnight.edf');
const recording = await openEdf(source);

recording.header.variant;              // 'EDF+D'
recording.header.continuity;           // 'discontinuous'

recording.timeline.spanSeconds;        // 16 — last record's end minus record 0's start
recording.timeline.coveredSeconds;     //  6 — the sum of the record durations

// fileSource opens a descriptor and closing it is yours.
await source.close();
```

`variant` is the reserved field's marker, one of `EDF`, `EDF+C`, `EDF+D`, `BDF`, `BDF+C`, `BDF+D`.
`continuity` reduces that to the distinction that changes how you read. It's `'continuous'` for
plain EDF, BDF, EDF+C and BDF+C, and `'discontinuous'` for the two `+D` variants.

`spanSeconds` and `coveredSeconds` are computed independently, one from the two ends of the
recording and the other from `recordCount × recordDuration`, so when they agree, that tells you
something about the file.

The difference `spanSeconds - coveredSeconds` has a sign. A positive value is time inside the
recording that no record covers: ten seconds in the file above. Negative means records OVERLAP:
the sum of their durations exceeds the distance from the first start to the last end, because at
least one record begins before the previous one ended, so two records cover the same instant.
`coveredSeconds` is the sum of the record durations and nothing subtracts a double-counted second
from it, so on an overlapping file it can exceed the span.

The two probes can detect this case, and `resolveTimeWindow` handles it separately. Asked for a
window against a probed index, it splits the same comparison by sign, and instead of a gap it
reports `records covering 6 s are packed into a 3.5 s span, so at least one
record starts before the previous one ends`. `edfcore gaps` counts gaps and overlaps separately
for the same reason, and an overlap gets `RECORD_ONSET_SPACING_VIOLATION` at open time.

> **Warning**
> `EDF+C` is the writer's claim, and the format does not enforce it: some files marked continuous
> contain gaps. Compare `spanSeconds` against `coveredSeconds` on every file instead of trusting
> `continuity`. When they disagree on a file marked continuous, edfcore reports
> `DISCONTINUITY_IN_CONTINUOUS_FILE` and the calls below behave as they would on an EDF+D file.

## The probed index

`openEdf` does not scan. On an EDF+ or BDF+ file it reads the header in two ranges, then probes
two records (the first and the last) for their timekeeping onsets. That is four reads, whatever the
file size:

```text
{ offset:    0, length: 256 }   the fixed header
{ offset:  256, length: 512 }   the per-signal header
{ offset:  768, length: 632 }   record 0
{ offset: 3928, length: 632 }   record 5
```

Two probes detect any net drift of the timeline, which is what `spanSeconds ≠ coveredSeconds`
above reports. They don't prove contiguity: if an overlap elsewhere cancels a gap exactly, both
ends sit where a contiguous file would put them. Only reading every onset rules that out.

The index `openEdf` returns marks what it hasn't checked:

```ts
recording.index.coverage;   // 'probed'
recording.index.segments;   // undefined
recording.index.gaps;       // undefined
recording.index.recordCount;
```

`segments` and `gaps` are `undefined`, not `[]`, because an empty array would say "this recording
has no gaps" when nothing has checked. The fields are declared
`readonly segments: readonly EdfSegment[] | undefined`, so `strictNullChecks` makes you handle the
`undefined`.

A file with no annotations signal (plain EDF or BDF) is not probed. Without a timekeeping TAL
there are no per-record onsets on disk, so record *r* starts at `r × recordDuration` by
definition.

### Time windows on a probed index

If you ask a probed index to map seconds to records on a file that has a gap, it throws:

```ts
await readWindow(recording, { startSeconds: 0, durationSeconds: 20, signalIndices: [0] });
// RangeError: this file cannot be mapped from seconds to records: its 6 records
// span 16 s but cover only 6 s, so it contains at least one gap, and a probed index knows
// where neither the discontinuity nor the records after it start. Exactly: 160000000 against
// 60000000 ticks of 100 ns. Next: await buildRecordIndex(recording) and pass the index it
// returns, or locate the window with index.locate(seconds).
```

This is a plain `RangeError`, not an `EdfError`, and `isEdfError` returns `false` for it: nothing
is wrong with the file, but the question can't be answered from what has been read.

### `locate`

The throw applies only to mapping a window to records without knowing the onsets.
`index.locate(seconds)` answers the same kind of question exactly, at the cost of extra reads:

```ts
await recording.index.locate(13.5);
// { recordIndex: 3, recordStartSeconds: 13, offsetInRecordSeconds: 0.5 }

await recording.index.locate(5);
// undefined — that instant is inside the gap
```

It's a binary search over the record onsets, which are monotonic, so it costs `O(log recordCount)`
one-record reads on a probed index. Every onset it reads is memoised, so a second `locate` nearby
usually needs no reads:

```text
locate(13.5)  →  3 reads   (records 0 and 5 were already memoised by openEdf)
locate(13.9)  →  0 reads
```

`undefined` means the instant is in a gap or outside the recording, never that the lookup failed.
Monotonicity is verified at every pair the search observes. A violation is fatal
(`TIMELINE_NOT_MONOTONIC`) instead of producing a plausible record.

## Building the complete index

`buildRecordIndex` reads every record's onset and returns an index with the full structure:

```ts
import { buildRecordIndex } from 'edfcore';

const index = await buildRecordIndex(recording, {
  onProgress: (done, total) => console.log(`${done}/${total} records`),
});

index.coverage;  // 'complete'
```

This is one of only two functions that read the whole file (`validateRecording` is the other),
and edfcore never calls it implicitly. It reads in bounded chunks (at most about 4 MiB in flight,
or less if you lower `maxMaterializeBytes`), so memory use does not grow with the file.
`onProgress` fires once per chunk with the number of records finished; the callback is there
because the cost is proportional to the file.

A file with no annotations signal is not scanned, because its onsets are arithmetic. `onProgress`
is still called once, with the traversal complete, so a progress bar still reaches the end.

`buildRecordIndex` returns no diagnostics: an `EdfRecordIndex` describes structure only, and
`validateRecording` from `edfcore/validate` is the call that reports on a traversal.
`buildRecordIndex` still throws `TIMELINE_NOT_MONOTONIC` if record onsets go backwards anywhere in
the file.

`EdfRecording` is a plain struct, so you use the result by rebuilding one:

```ts
const located = { ...recording, index };
```

## Segments and gaps

Once `coverage` is `'complete'`, the structure is available:

```ts
index.segments;
// [ { index: 0, records: { start: 0, count: 3 },
//     startSeconds: 0,  startTicks: 0n,         durationSeconds: 3, endSeconds: 3  },
//   { index: 1, records: { start: 3, count: 3 },
//     startSeconds: 13, startTicks: 130000000n, durationSeconds: 3, endSeconds: 16 } ]

index.gaps;
// [ { beforeSegmentIndex: 0, afterSegmentIndex: 1,
//     startSeconds: 3, endSeconds: 13, durationSeconds: 10 } ]
```

A segment is a maximal run of records with no gap inside it. Segments cover every record exactly
once and are in time order. There's one gap between each adjacent pair, so
`gaps.length === segments.length - 1` for any file that has records.

A new segment starts wherever `onset[r] !== onset[r - 1] + recordDurationTicks`, compared in
exact ticks, because a float tolerance would hide a one-sample overlap.

All times here are elapsed recording time, measured from the start of record 0, on the same axis
as `chunk.startSeconds` and `readWindow`'s bounds. A gap's `durationSeconds` is
`endSeconds - startSeconds`. A negative one means records overlap in time, which is a spacing
violation the [validation sweep](/docs/diagnostics) reports.

### An overlap is a negative gap

EDF+D lets a file spread its records out, but not start a record before the previous one ends.
Some files do it anyway, and edfcore reports the records as they are, without reordering them.

An overlap uses the same `EdfGap` shape. Its `durationSeconds` is negative, and the two segments
it sits between overlap in time:

```ts
index.gaps.map((g) => g.durationSeconds);   // [-1, 1]  — the first pair overlaps by a second
```

`validateRecording` reports it as `RECORD_ONSET_SPACING_VIOLATION`, naming the segments. Two
consequences:

- Summing `durationSeconds` to get "time lost to gaps" is only right if you expect a negative term.
- Where two segments cover the same instant, `segmentAt` and `sampleAt` return one of them, because
  more than one sample exists at that time.

A probed index cannot see any of this when a gap and an overlap cancel. Net drift is then zero,
the file opens with no diagnostic, and `contiguityOf` returns `'unknown'`. To find out, build the
complete index with `buildRecordIndex`.

## Reading across a gap

In the fragments below, `located` is the recording rebuilt around the complete index and `signal`
is the channel you want. `readWindow` returns one chunk per contiguous run the window touches:

```ts
const chunks = await readWindow(located, {
  startSeconds: 2,
  durationSeconds: 12,
  signalIndices: [signal.index],
});

chunks.length;                              // 2
chunks[0].startSeconds;                     // 2
chunks[0].precededByGap;                    // undefined
chunks[1].startSeconds;                     // 13
chunks[1].precededByGap.durationSeconds;    // 10
```

It returns an array on a continuous file too, where the array has exactly one element.

edfcore does not fill gaps, and no option enables it, because there are no samples during a gap. A
window that falls entirely inside a gap returns an empty array:

```ts
await readWindow(located, { startSeconds: 5, durationSeconds: 3, signalIndices: [signal.index] });
// []
```

`[]` means "no samples exist in that interval", never that the read failed.

`precededByGap` is the `EdfGap` immediately before a chunk's first record. It is `undefined`
whenever the index is still `'probed'`, because the onsets in between have not been read.

Runs are read one after another, not concurrently, so the requests you observe are the ones
`readWindow` issued, in order. Concurrency over a `ByteSource` is up to the source (`httpSource`
takes `maxConcurrency`).

### `readRecords` across a gap

`readRecords` takes a record range, so a gap never makes it throw: you named the records. Note what
`durationSeconds` means in that case:

```ts
const chunk = await readRecords(located, {
  records: { start: 2, count: 2 },   // record 2 and record 3, either side of the gap
  signalIndices: [signal.index],
});

chunk.startSeconds;              // 2
chunk.durationSeconds;           // 12  — the SPAN, not the time covered
chunk.signals[0].sampleCount;    // 512 — two records' worth of samples
```

The chunk spans twelve seconds and holds two seconds of data. Its samples are not on a uniform
grid, and `trimToWindow` assumes one contiguous run, so do not apply it to a chunk that straddles
a gap. Use `readWindow` when you want time-aligned samples and `readRecords` when you want
specific records.

## The whole flow

```ts
import {
  openEdf,
  buildRecordIndex,
  readWindow,
  trimToWindow,
  getSignal,
} from 'edfcore';
import { fileSource } from 'edfcore/node';

const source = await fileSource('./overnight.edf');
const recording = await openEdf(source);
const { header, timeline } = recording;

// 1. Is there anything to worry about? Two fields and one comparison, no extra I/O.
const suspect =
  header.continuity === 'discontinuous' || timeline.spanSeconds !== timeline.coveredSeconds;

// 2. Pay for the structure only when there is structure to find.
const index = suspect
  ? await buildRecordIndex(recording, {
      onProgress: (done, total) => console.log(`${done}/${total} records`),
    })
  : recording.index;

const located = { ...recording, index };

for (const segment of index.segments ?? []) {
  console.log(`segment ${segment.index}: ${segment.startSeconds}..${segment.endSeconds} s`);
}
for (const gap of index.gaps ?? []) {
  console.log(`gap of ${gap.durationSeconds} s at ${gap.startSeconds} s`);
}
// segment 0: 0..3 s
// segment 1: 13..16 s
// gap of 10 s at 3 s

// 3. Read a window that spans the gap. One chunk per contiguous run.
const signal = getSignal(header, 'EEG Fpz-Cz');
const chunks = await readWindow(located, {
  startSeconds: 2,
  durationSeconds: 12,
  signalIndices: [signal.index],
});

for (const chunk of chunks) {
  if (chunk.precededByGap !== undefined) {
    console.log(`${chunk.precededByGap.durationSeconds} s gap before this chunk`);
  }
  const [series] = chunk.signals;
  if (series === undefined) continue;
  // Chunks are record-aligned and usually wider than the window; narrow them exactly.
  const exact = trimToWindow(header, series, 2, 12);
  console.log(`${exact.sampleCount} samples from ${exact.startSeconds} s`);
}
// 256 samples from 2 s
// 10 s gap before this chunk
// 256 samples from 13 s

// 4. A single instant, rather than a window.
await index.locate(5);     // undefined — inside the gap
await index.locate(13.5);  // { recordIndex: 3, recordStartSeconds: 13, offsetInRecordSeconds: 0.5 }

// fileSource opens a descriptor and closing it is yours.
await source.close();
```

Step 2 is the pattern to copy. On a continuous file, building a complete index is a full traversal that tells you
nothing new. Gate it on the two-probe result that `openEdf` already gave you at no extra cost, and
keep the probed index otherwise: `readWindow` works against a probed index on a file whose span
and coverage agree.

## Where to go next

- [Annotations](/docs/annotations): the timekeeping TALs that every onset on this page came from,
  and how to place an event on a signal's sample grid.
- [Large files](/docs/large-files): the read pattern of every call, and how to measure it on your
  own file.
- [Diagnostics](/docs/diagnostics): `DISCONTINUITY_IN_CONTINUOUS_FILE`,
  `RECORD_ONSET_SPACING_VIOLATION`, `TIMELINE_NOT_MONOTONIC`, and the conformance sweep that finds
  them all in one traversal.
