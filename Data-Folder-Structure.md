# Data Folder Structure

> **Locked revision 1.0** — published 2026-05-14. Edit the working draft in the [main repository](https://github.com/ArdenB/APPN-Aerial-Standard-Operating-Procedures/blob/main/Protocols/DataManagement/DataFolderStructure/DataFolderStructure.md).
>
> **Field EWG review status:** ✅ Drafted · ✅ EWG feedback · ✅ Modified · ✅ Approved · ✅ Adopted &nbsp;·&nbsp; [Full tracker](Status)

<p align="center"><a href="Status"><img src="https://img.shields.io/badge/status-adopted-brightgreen" alt="status: adopted" /></a></p>
<p align="center">
  <a href="CALViS-Fieldbook"><img src="https://img.shields.io/badge/CALViS-6f901e" alt="CALViS" /></a>
  <a href="GOBI-M350-Fieldbook"><img src="https://img.shields.io/badge/GOBI%20(M350)-6f901e" alt="GOBI (M350)" /></a>
  <a href="GOBI-IF1200-Fieldbook"><img src="https://img.shields.io/badge/GOBI%20(IF1200)-6f901e" alt="GOBI (IF1200)" /></a>
  <a href="HiRes-Fieldbook"><img src="https://img.shields.io/badge/HiRes-6f901e" alt="HiRes" /></a>
  <a href="M3M-Fieldbook"><img src="https://img.shields.io/badge/M3M-6f901e" alt="M3M" /></a>
</p>


APPN aerial data follows a standard folder layout so raw, processed, and
metadata artefacts are consistent across nodes, sites, sensors, and runs.

## Reference

Full specification:
[APPN_GenricFileStorage wiki](https://github.com/ArdenB/APPN_GenricFileStorage/wiki).

## Standard path

```
./{NodeName}/{Project}/{Site}/{Sensor}/
  {YYYYMMDD}/Run_{XX}/T0_raw
```

## Per-run / per-day artefacts

All paths below are relative to the per-day folder:

```
./{NodeName}/{Project}/{Site}/{Sensor}/{YYYYMMDD}/
```

| Artefact         | Suffix under day folder        | Notes                                           |
| ---------------- | ------------------------------ | ----------------------------------------------- |
| Raw capture data | `Run_{XX}/T0_raw`              | Hyperspec cubes, LiDAR, GNSS-INS, `.graw`       |
| GCP data         | `Run_{XX}/T0_raw/Vault`        | Location may change; see fieldbook              |
| Field notes      | `FieldNotes.txt`               | Per-day, free-text issues log                   |
| Run overview     | `RunOverview.csv`              | Per-run metadata (APEx conditions, `RunFailed`) |
| Processed data   | `Run_{XX}/T1_proc`             | `.gpro` from APPN GPT pipeline                  |

> [!IMPORTANT]
> When data from a failed run is being kept (e.g. for debugging with GRYFN),
> set the `RunFailed` boolean column of `RunOverview.csv` to `True`.

## Related

- [CALViS Fieldbook](CALViS-Fieldbook)
- [GOBI M350 Fieldbook](GOBI-M350-Fieldbook)
- [GOBI IF1200 Fieldbook](GOBI-IF1200-Fieldbook)
- [QA Process](QA-Process)
