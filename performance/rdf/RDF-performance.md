# RDF performance

How long Flyover's RDF workflow takes, measured after every change to
`main`. Each run puts `main` (the candidate) next to the last release (the
baseline) on the same machine and does the same work on both, several
times over. A metric shows the candidate's median and, in brackets, how it
differs from the baseline: `36.6 s (+30 %)` is 30 % slower than the last
release. ⚠️ marks a metric that got worse by the threshold or more, 🟢 one
that got better.

The seconds of two rows are not comparable: the runs were on different
machines. The percentages are, because both sides of a run shared one.

What is measured, and how to run it yourself, is in
[`performance/README.md`](https://github.com/MaastrichtU-CDS/Flyover/blob/main/performance/README.md).
Every run's full result is kept beside this page, in the `results` folder
of the wiki's repository.

## Runs on main

| Date | Candidate | Baseline | Scenario | Conversion | Annotation | Read queries | Flyover's peak memory | Outcome |
|---|---|---|---|---|---|---|---|---|
| 2026-11-27 | main@a2fd4f3 | release:v3.5.1 | repeated-intake/annotate-new | 4.98 s (+6 %) | 29.5 s (+5 %) | 3.22 s (-2 %) | 134 MB (+1 %) | [ok](https://github.com/MaastrichtU-CDS/Flyover/actions/runs/45994295819) |
| 2026-11-27 | main@a2fd4f3 | release:v3.5.1 | repeated-intake/annotate-all | 6.44 s (+7 %) | 121 s (+11 %) | 5.04 s (-3 %) | 134 MB (+0 %) | [ok](https://github.com/MaastrichtU-CDS/Flyover/actions/runs/45994295819) |
