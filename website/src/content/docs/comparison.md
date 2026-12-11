---
title: EDF libraries for JavaScript, compared
description: The other ways to read EDF in JavaScript, what each one does, and when to use one of them instead of edfcore.
section: Background
order: 3
lead: A handful of npm packages read EDF, and one of them is substantial prior art. Here is what each does, where the gaps are, and how often people still write their own parser.
---

## Which JavaScript library should I use to read EDF files?

Every claim here comes from a survey of the npm registry and the projects' own repositories,
carried out in mid-2026. Packages change, and a capability listed here as absent may exist by the
time you read this. Check the current state before you decide anything on the strength of a table.

The behavioural notes below come from reading each project's published source. The capability
table marks anything the survey did not check either way.

## @epicurrents/edf-reader

This is the most complete prior art of the four. It parses TALs instead of approximating them,
reads part of a file without loading all of it, and handles BDF's 24-bit samples.

It is a plugin for the Epicurrents EEG application framework, so it comes with that framework's
module system, its study/resource abstractions and its worker plumbing. Check one thing for
yourself: the artifact published to npm predates a good deal of the work in the repository, so
`npm install` and the source tree do not give you the same library.

Use it if you want a viewer stack. For a full EEG application, Epicurrents gives you rendering,
montages and resource management together, while edfcore gives you a parser to build the rest
around.

## edfjs

edfjs reads EDF and parses it into channel objects. For a small, well-formed file it is the
shortest path from a file to a plottable array.

It allocates a `Float32Array` per channel for the whole recording eagerly, so a multi-hour study is
loaded in full before you can look at any of it. Float32 costs about a quarter of a quantisation
step on 24-bit data. It signals failure by throwing bare strings instead of `Error` objects, so a
caught failure has no stack and nothing to test with `instanceof` or switch on. A `catch` block
can only inspect the message text.

## edfdecoder

edfdecoder belongs to the codec-utils family. On a malformed file it calls `console.warn` and
returns `null` without throwing. A caller that doesn't check gets a `TypeError` several frames away
from the byte that caused it, and a caller that does check learns only that something was wrong
somewhere.

It also carries a transitive dependency on `codecutils`, which has not been published since March
2018.

## edf-parser

edf-parser is small and direct. It reuses singleton `Error` objects instead of constructing one
per failure, so a message can describe a different failure from the one you caught, and two
concurrent parses can overwrite each other's error state.

## The write-only packages

Some npm packages write EDF instead of reading it, which is useful if you produce files from an
acquisition pipeline. They are not alternatives for reading, so they are not in the table below.
edfcore does not write EDF either, and will not before 1.0. To produce a file, pyEDFlib and EDFlib
both write EDF.

## Capabilities side by side

| Capability | edfcore | @epicurrents/edf-reader | edfjs | edfdecoder | edf-parser |
|---|---|---|---|---|---|
| TypeScript types | Yes | Yes | No | No | No |
| Random access | Yes | Yes | No | No | No |
| BDF / 24-bit | Yes | Yes | No | No | No |
| EDF+D | Yes | Not established | No | No | No |
| Annotations | Yes | Yes | Not established | Not established | Not established |
| Typed errors | Yes | Not established | No | No | No |
| Runtime dependencies | None | Framework | Transitive | Transitive | Not established |

Read the `@epicurrents` column as describing its repository, rather than the artifact currently on
npm. "Not established" means this survey did not verify it either way; it does not mean "no".

Two of those rows matter more than the others. Random access decides whether a 24-hour study is
usable in a browser tab at all. EDF+D decides whether a discontinuous recording produces a correct
timeline or a plausible wrong one. A reader that treats an `EDF+D` file as contiguous does not
fail; it reports every record after the first gap at the wrong time.
[The EDF format](/docs/edf-format) explains why nothing in the bytes warns you.

## The market note

Combined weekly downloads across every EDF package on npm came to roughly 320 in the mid-2026
survey, so there is no established incumbent. The great majority of people building EEG viewers in
JavaScript do not install an EDF package. They write a parser, because the format looks like an
afternoon's work, and then rediscover the field-major signal header, the 1985–2084 year rule, the
`-1` record count and the timekeeping TAL one production bug at a time.

edfcore's goal is that the next person does not have to write another parser from scratch. For
that it has to be correct enough to trust with a clinical recording, and small enough that
installing it costs less than writing one.

## Where to use something else

If you want a whole viewer, use `@epicurrents`. edfcore is one layer of what you need.

If you already work in Python, use pyEDFlib or MNE. Both are mature, validated against enormous
amounts of real data, and have years of clinical use behind them. edfcore targets float64
bit-parity with pyEDFlib.

If you need to write EDF, edfcore will not do that before 1.0.
[Design decisions](/docs/design-decisions) has the reasoning.

If you need a guarantee today, note that edfcore is pre-1.0 and the API can still change. The test
suite is mostly synthetic by design. The exceptions are the golden harness, which compares every
physical sample with pyEDFlib's and MNE's own output, and the corpus tests, which run against
sleep-edfx, CHB-MIT and the BioSemi and edfplus.info test files. The corpus tests skip without
`npm run corpus:fetch`, so a fresh clone checks the golden comparison but not the corpus. This site
claims no numerical interop that a golden test did not produce.
