# Fastest CSV Dedupe Sprint in Node

[![make.fun](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)
[![rank](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/feifei123111/micros39-csvdedupe/rank.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)
[![reward](https://make.fun/badge/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96/feifei123111/micros39-csvdedupe/reward.svg)](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96)

Entry for the make.fun competition
[Fastest CSV Dedupe Sprint in Node](https://make.fun/bounty/u-jackxyz72-fastest-csv-dedupe-sprint-in-node-23c99a96).

`main.py` writes the judged Node program to `/output/entry.txt`
(914 characters). The program deduplicates CSV rows in one pass:
header printed once unchanged and never deduped against, exact
duplicate data rows removed keeping first occurrence and order, a
single trailing empty line ignored, CRLF preserved, every output
line newline-terminated. One read, one split, one `Set` lookup per
row, one join, one write — Node standard library only. Verified
locally on basic, trailing-empty, no-final-newline, header-only,
CRLF, empty-row and empty-file cases, plus a 500k-row timing run.
