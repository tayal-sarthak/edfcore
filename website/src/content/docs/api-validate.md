---
title: edfcore/validate
description: Reference for the validate entry point, covering validateHeader, validateRecording, ValidateOptions, ValidationReport and ObservedSignalStats field by field.
section: Reference
order: 6
lead: A separate entry point for the conformance checks that do not affect any byte offset. Nothing here changes how a byte is interpreted, and a program that never imports it reads the same samples.
---

## The surface

```ts
import { formatValidationReport, validateHeader, validateRecording } from 'edfcore/validate';
import type { ObservedSignalStats, ValidateOptions, ValidationReport } from 'edfcore/validate';

function validateHeader(header: EdfHeader): readonly EdfDiagnostic[];
function validateRecording(
  recording: EdfRecording,
  options?: ValidateOptions,
): Promise<ValidationReport>;
```

The entry point exports three functions and three types. `formatValidationReport` renders a report
as text and is covered under [API: helpers](/docs/api-helpers). The three types are declared in the
same file as every other public shape and re-exported here, so you can name a `ValidationReport`
without importing it from the universal entry point.

[The validation guide](/docs/validation) covers why the split exists and what an observed digital
range tells you about a recording.

## validateHeader

`validateHeader` is pure, synchronous and independent of `header.diagnostics`. It performs no I/O,
takes a parsed header from anywhere (`openEdf`, `readHeader` or `parseHeader`), and returns a
frozen array.

```ts
import { formatDiagnostics, readHeader } from 'edfcore';
import { fileSource } from 'edfcore/node';
import { validateHeader } from 'edfcore/validate';

const source = await fileSource('night.edf');
try {
  const header = await readHeader(source);      // two reads, no records
  console.log(formatDiagnostics(validateHeader(header)));
} finally {
  await source.close?.();
}
```

It reports in a fixed order: the record size; then, for each data signal in
`header.dataSignalIndices` order, the label convention, the prefiltering field and a blank
transducer type; then the EDF+ patient and recording identification; then the dates. Annotation
signals are skipped throughout, because their header fields describe a text region rather than a
channel.

| code | condition |
|---|---|
| `RECORD_SIZE_ABOVE_RECOMMENDED` | `header.recordByteLength` exceeds 61,440 bytes |
| `LABEL_CONVENTION_NONCONFORMANT` | the label is not `"<type> <sensor>"` with a recognised type |
| `PREFILTERING_NONCONFORMANT` | the prefiltering field is neither blank, nor a "no filtering" spelling, nor space-separated `HP:`/`LP:`/`N:`/`G:` terms |
| `TRANSDUCER_TYPE_BLANK` | a data signal leaves the transducer field empty |
| `PATIENT_ID_NONCONFORMANT` | `header.patient.conformant` is false, on an EDF+ or BDF+ file |
| `RECORDING_ID_NONCONFORMANT` | `header.recording.conformant` is false, on an EDF+ or BDF+ file |
| `DATE_UNPARSEABLE` | the 8-byte startdate field is unreadable, whether or not the EDF+ `Startdate` rescues the date |
| `STARTTIME_UNPARSEABLE` | `header.startTime.clockSource` is `'none'` |
| `DATE_FIELDS_DISAGREE` | the header date and the recording-id `Startdate` name different days |
| `DATE_IMPLAUSIBLE` | the start date is not a real day, or the patient birthdate is after it |

Four of those exist nowhere else in edfcore: `LABEL_CONVENTION_NONCONFORMANT`,
`PREFILTERING_NONCONFORMANT` and `TRANSDUCER_TYPE_BLANK`, which are the recommendations of EDF+
additional specification 9, and `DATE_IMPLAUSIBLE`. None of them can be fatal.
`EdfDiagnosticCode` is an open union so codes can be added here without breaking a `switch` in your
code, as long as you keep the `default` branch.

The other six are also emitted by the parser, so a report stands on its own instead of only making
sense next to `header.diagnostics`.

A few details are easy to miss.

The label check wants a type from `EEG`, `ECG`, `EOG`, `ERG`, `EMG`, `MEG`, `MCG`, `EP`, `Temp`,
`Resp`, `SaO2`, `Light`, `Sound` and `Event`, matched case-sensitively, followed by more text. A
bare `'EEG'` with no sensor is reported. This is only a recommendation: a label outside the list
is readable, decodable and common. edfcore has no montage vocabulary and never infers a
channel type from a label.

The prefiltering check passes a blank field and `'None'`, `'none'`, `'NONE'` and `'No filtering'`.
Anything else must consist only of `HP:`, `LP:`, `N:` and `G:` terms.

The identification checks are skipped when `header.variant` has no `+` in it, because those two
fields are free text in plain EDF and BDF and have no grammar to conform to.

`DATE_IMPLAUSIBLE` covers two conditions, and in practice you'll only see the second. A start date
that is not a real day never gets here: the parser rejects both date fields outright when they do
not name an existing day, and reports `DATE_UNPARSEABLE`. The birthdate check is the reachable
one. Its usual cause is a two-digit header year resolved through the 1985–2084 rule for a recording
made outside that window.

Since 0.2.40, `tests/unit/dates-validation.test.ts` pins both sides of this, because it depends on
two modules: `resolveStartTime` leaves `resolvedDate` undefined for an impossible date, so
`validateRecording` never sees one. The unreachable branch stays in place in case the parser ever
resolves a best-effort date instead of refusing.

## validateRecording

`validateRecording` runs the full sweep. It reads the file and reports how much it read.

```ts
import { buildRecordIndex, openEdf } from 'edfcore';
import { fileSource } from 'edfcore/node';
import { validateRecording } from 'edfcore/validate';

const source = await fileSource('night.edf');
try {
  const recording = await openEdf(source);
  const index = await buildRecordIndex(recording);

  const report = await validateRecording(recording, {
    index,
    scanSamples: true,
    onProgress: (done, total) => process.stderr.write(`\r${done}/${total} records`),
  });

  console.log(report.ok, report.recordsScanned, report.bytesRead);
} finally {
  await source.close?.();
}
```

`report.diagnostics` concatenates five sources in a fixed order: `header.diagnostics`, then
`validateHeader(header)`, then `timeline.diagnostics`, then whatever the traversal decoded, then the
structural findings below. Duplicates are kept, because deduplicating would drop the second of two
different occurrences of the same code, and for a per-record code that second occurrence is the
information you want.

Two codes come from the structural check and from nowhere else in this module.
`DISCONTINUITY_IN_CONTINUOUS_FILE` fires when the reserved field says the file is continuous but
the onsets fall into more than one segment. `RECORD_ONSET_SPACING_VIOLATION` fires for a gap whose
duration is negative, meaning two segments overlap in time.

Record onsets that go backwards still throw instead of being reported. That is
`TIMELINE_NOT_MONOTONIC`, an `EdfFormatError`, and it is fatal everywhere in edfcore; the sweep is
where a file that hid the violation from the two opening probes gets caught. I/O failures propagate
too: an `EdfSourceError` or an aborted `options.signal` reaches you unchanged.

### ValidateOptions

```ts
interface ValidateOptions extends ReadOptions {
  readonly signal?: AbortSignalLike;
  readonly maxMaterializeBytes?: number;
  readonly index?: EdfRecordIndex;
  readonly scanSamples?: boolean;
  readonly onProgress?: (done: number, total: number) => void;
}
```

| option | default | effect |
|---|---|---|
| `signal` | none | passed to every read; an aborted signal throws an `Error` named `'AbortError'` |
| `maxMaterializeBytes` | 256 MiB | the per-read ceiling, and it also sizes the traversal's working set |
| `index` | none | a **complete** index whose onsets the sweep reuses instead of reading them again |
| `scanSamples` | `false` | read every sample and fill `signalStats` |
| `onProgress` | none | called once per chunk with `(recordsScanned, header.recordCount)` |

The traversal walks the file in chunks of at most 4 MiB, or `maxMaterializeBytes`, whichever is
smaller. It never reads fewer than one record, even when a single record is larger than that. That
bound is shared with `buildRecordIndex`, so a sweep and an index build have the same working set.

`index` is used only when it covers this file completely: `coverage === 'complete'`, a
`recordCount` equal to `header.recordCount`, and both `segments` and `gaps` present. A probed index
(the one `openEdf` gives you) is ignored and the sweep reads the file itself. Passing one is not an
error, but it has no effect.

`onProgress` fires once per chunk while the traversal runs, and does not fire when the sweep reads
nothing.

`scanSamples` is never implied. It is the only part of validation that touches sample data, and its
cost is proportional to the size of the recording, so on a 13 GiB BDF you turn it on deliberately.

### What the sweep reads

The sweep reads the file in two cases: when you ask for `scanSamples`, and when the file carries
per-record timestamps and no usable index supplies them. Otherwise it reads nothing, and
`recordsScanned` and `bytesRead` are `0`.

| situation | records scanned |
|---|---|
| plain EDF or BDF, no `scanSamples` | none |
| EDF+ or BDF+, no usable index, no `scanSamples` | every record |
| EDF+ or BDF+, complete index supplied, no `scanSamples` | none |
| any file, `scanSamples: true` | every record |

A plain EDF has no annotation signal and therefore no timekeeping TALs. Record `r` starts at
`r * recordDuration` by definition, so there is nothing to verify and the sweep is pure header
arithmetic.

### ValidationReport

```ts
interface ValidationReport {
  readonly ok: boolean;
  readonly diagnostics: readonly EdfDiagnostic[];
  readonly recordsScanned: number;
  readonly bytesRead: number;
  readonly signalStats: readonly ObservedSignalStats[];
}
```

| field | type | meaning |
|---|---|---|
| `ok` | `boolean` | true when no diagnostic has severity `'error'` |
| `diagnostics` | `readonly EdfDiagnostic[]` | frozen; everything known about the recording, duplicates included |
| `recordsScanned` | `number` | records the traversal actually read; `0` when it read nothing |
| `bytesRead` | `number` | bytes the traversal actually read |
| `signalStats` | `readonly ObservedSignalStats[]` | frozen; empty unless `scanSamples: true` |

A true `ok` does not mean the file is conformant, and a false `ok` does not mean it is
unreadable. In practice the error-severity codes that survive to a report are the four scaling
ones: `DEGENERATE_DIGITAL_RANGE`, `DEGENERATE_PHYSICAL_RANGE`, `INVERTED_DIGITAL_RANGE` and
`LOG_TRANSFORMED_CHANNEL`. Each means one signal has no defined conversion to physical units, while
`decodeDigital` on that same signal keeps returning the right integers. The always-fatal codes
never reach a report, because a file carrying one cannot be opened.

`recordsScanned` and `bytesRead` are measured, not estimated, so a report that finds a file clean
also tells you how much of the file it checked.

### ObservedSignalStats

```ts
interface ObservedSignalStats {
  readonly signalIndex: number;
  readonly observedDigitalMin: number;
  readonly observedDigitalMax: number;
  readonly outOfDigitalRangeCount: number;
  readonly sampleCount: number;
}
```

| field | type | meaning |
|---|---|---|
| `signalIndex` | `number` | index into `header.signals` |
| `observedDigitalMin` | `number` | smallest digital value seen in the whole file |
| `observedDigitalMax` | `number` | largest digital value seen |
| `outOfDigitalRangeCount` | `number` | samples outside the declared digital range |
| `sampleCount` | `number` | samples examined for this signal |

One entry per data signal, in `header.dataSignalIndices` order. Annotation signals are not included,
because their bytes are text.

These are digital counts (the raw integers on disk, before any scaling). Comparing them with the
range the header declares is the cheapest recording-quality check available. An observed range far
narrower than the declared one means the acquisition range was set much wider than the signal ever
used. Observed extremes sitting on the declared bounds are the signature of a clipped amplifier.

An `outOfDigitalRangeCount` above zero means the declared range is wrong, not the samples, and
edfcore never clamps. The count is taken against the `min`/`max` of the declared pair rather than
the pair as written, so an inverted declaration does not report every sample in the file as out of
range.

A `sampleCount` of `0` means the signal has no samples in the file at all: a signal declaring zero
samples per record, or a file with zero records. `observedDigitalMin` and `observedDigitalMax` are
both `0` in that case rather than infinities, so the struct stays numeric. Check
`sampleCount === 0` to detect it.

## Scope

Validation does not repair anything, and nothing in edfcore writes. It does not modify the
recording, the header or the source, so calling `validateRecording` twice gives the same report.
It does not gate reading either: a file with a hundred warnings can still be read. To make failures
throw at parse time, pass `strict: true` to `openEdf`, which is a separate mechanism in the core
entry point.

It does not certify conformance either. The golden harness under `tests/corpus/` compares edfcore's
physical values sample by sample with pyEDFlib's, and separately with MNE's, but that tests
decoding, not conformance. A clean report means edfcore found no problems, which is a smaller claim
than "this file is conformant".

## Where to go next

- [Validation](/docs/validation): the narrative, with a full conformance report end to end.
- [Errors and diagnostic codes](/docs/api-errors): the complete code table, including the four
  codes this module owns.
- [Types](/docs/api-types): `EdfDiagnostic`, `EdfRecordIndex` and every other shape named above.
