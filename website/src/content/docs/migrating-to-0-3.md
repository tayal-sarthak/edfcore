---
title: Migrating to 0.3
description: What changes in 0.3.0, why, and the find-and-replace that covers most of it.
section: Guides
order: 9
lead: 0.3.0 renamed three functions and changed nothing else. If your recordings are contiguous (every plain EDF and every EDF+C), a find-and-replace completes the migration.
---

## The change

Three functions were renamed in 0.3.0. Nothing else in the public API changed, and no arithmetic changed.

| 0.2 | 0.3 |
|---|---|
| `sampleIndexAt` | `gridSampleIndexAt` |
| `sampleStartTicks` | `gridSampleStartTicks` |
| `sampleStartSeconds` | `gridSampleStartSeconds` |

The arguments, return values and rounding are unchanged. The old names were marked `@deprecated` in
0.2.62, a release ahead of the change, so editors pointed to the replacements before the rename
landed.

## Why a rename is worth a minor bump

These functions measure the signal's own **sample grid**: sample `n` is the `n`th sample the file
stores for that signal, at `n × recordDuration / samplesPerRecord`. On a contiguous recording that
is also elapsed recording time, and the two give the same number, so the difference was easy to
miss.

On a discontinuous file they differ. Samples are adjacent in the array across a gap while
their times are not, so on a file with a seven-second hole after record 2:

```ts
gridSampleStartSeconds(signal, 12, d);   // 3   — the twelfth sample on the grid
// record 3 truly begins at 10 s
```

Both numbers are correct for what they measure. The old name did not say which of the two it returned.

This project has shipped seven separate fixes for one defect: a function deriving a time from the
nominal grid while every other function used the record's true onset. `readTriggers` reported a
stimulus latched at 10 s as 2 s; `filterAnnotationsByTime` put events in the neighbouring window;
`mergeChunks` could not see a gap; and `sampleAt` itself shipped with the seventh in 0.2.61 and
was fixed in 0.2.68. Each was found late, and each was found because two functions disagreed
rather than because one looked wrong. The `grid` prefix is what stops the seventh: you
cannot call `gridSampleStartSeconds` and believe you asked for elapsed recording time.

The functions themselves were never wrong, and they remain in the API under their new names. They
are the right tool when you have a signal and no recording, which is why they take no index.

## If your file might have gaps

Use the recording-aware forms added in 0.2.61. They take the recording, so they can see the gaps:

```ts
import { sampleAt, sampleStartTicksOf, sampleStartSecondsOf } from 'edfcore';

sampleAt(recording, eeg.index, 3612.5);           // EdfSampleLocation, or undefined
sampleStartSecondsOf(recording, eeg.index, 940);  // when sample 940 actually starts
```

`sampleAt` can return **`undefined`**, which the grid form structurally cannot: no sample exists at
that instant, because it falls in a gap, before the recording, or after it. Given only a signal and
a record duration, `gridSampleIndexAt` always returns an index — including one past the end of the
file.

Both throw when given a probed index on a file with gaps, instead of guessing. `contiguityOf(index)`
tells you which regime you are in; `await buildRecordIndex(recording)` turns `'unknown'` into an
answer.

## Doing the migration

If your recordings are contiguous (every plain EDF and every EDF+C, which is most files), the rename
is the only thing that affects you:

```bash
sed -i '' \
  -e 's/\bsampleIndexAt\b/gridSampleIndexAt/g' \
  -e 's/\bsampleStartTicks\b/gridSampleStartTicks/g' \
  -e 's/\bsampleStartSeconds\b/gridSampleStartSeconds/g' \
  $(git ls-files '*.ts' '*.js')
```

Mind the order if you write your own: `sampleStartSeconds` is not a prefix of anything here, but
`sampleStartTicks` and `sampleStartTicksOf` are distinct names and a substring replace would damage
the second. The `\b` word boundaries above prevent that.

If you handle EDF+D, treat the rename as a prompt to check each call site. Wherever you convert
between a time and a sample index on a file that may have gaps, use the recording-aware form
instead. `tests/property/timebase.test.ts` in the repository shows both regimes side by side against
one fixture.

## What is not changing

- No behaviour changed. The 0.3.0 release renamed symbols and nothing else.
- No other export is removed or renamed.
- The three entry points, the error hierarchy, and the `ByteSource` contract are unchanged.
