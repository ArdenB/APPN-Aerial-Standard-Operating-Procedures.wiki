> [!CAUTION]
> **This repository is deprecated.** It has been superseded by the official APPN repository: **[APPN-Field-Protocols-and-Pipelines](https://github.com/aus-plant-phenomics-network/APPN-Field-Protocols-and-Pipelines)**. All changes must be made there — this repository is no longer maintained and its content may be out of date.

# Quality Control and Reporting

> **Locked revision 1.00** — published 2026-06-04. Edit the working draft in the [main repository](https://github.com/ArdenB/APPN-Aerial-Standard-Operating-Procedures/blob/main/Protocols/Background/QCandReporting/QC_and_Reporting.md).
>
> **This document last changed in revision 1.00.**
>
> **Field EWG review status:** ✅ Drafted · ⬜ EWG feedback · ⬜ Modified · ⬜ Approved · ✅ Adopted &nbsp;·&nbsp; [Full tracker](Status)

<p align="center"><a href="Status"><img src="https://img.shields.io/badge/status-adopted-brightgreen" alt="status: adopted" /></a></p>
<p align="center">
  <a href="CALViS-Fieldbook"><img src="https://img.shields.io/badge/CALViS-6f901e" alt="CALViS" /></a>
  <a href="GOBI-M350-Fieldbook"><img src="https://img.shields.io/badge/GOBI%20(M350)-6f901e" alt="GOBI (M350)" /></a>
  <a href="GOBI-IF1200-Fieldbook"><img src="https://img.shields.io/badge/GOBI%20(IF1200)-6f901e" alt="GOBI (IF1200)" /></a>
  <a href="HiRes-Fieldbook"><img src="https://img.shields.io/badge/HiRes-6f901e" alt="HiRes" /></a>
  <a href="M3M-Fieldbook"><img src="https://img.shields.io/badge/M3M-6f901e" alt="M3M" /></a>
</p>


This page outlines the **quality control (QC) checks** applied to standard
APPN UAV data products, and provides guidance on how users can **assess,
interpret, and report data quality** in downstream analysis and publications.

The intent is to support transparency, informed use, and consistent reporting,
rather than to present data products as error-free or universally applicable.

For the operator-facing spectral and QGIS QC workflow used during routine data
preparation, see [Aerial Data QC](QA-Process).

---

## Scope and intent

- QC information is provided to help users understand the strengths and
  limitations of standard APPN UAV data products.
- QC checks are primarily focused on **data completeness, internal
  consistency, and gross errors**.
- Fitness for purpose ultimately depends on the scientific question,
  experimental design, and environmental conditions at the time of data
  capture.

---

## Quality control during acquisition

Standard APPN operations follow documented platform-specific SOPs (e.g. CALViS
and GOBI Fieldbooks) designed to minimise avoidable sources of error during
data capture.

Typical acquisition-level QC elements include:

- Verification of GNSS-INS operation and stability prior to and during flight
- Use of calibrated reflectance panels for hyperspectral data
- Oversampling and overlap constraints to reduce interpolation artefacts
- Monitoring of sensor health, logging continuity, and environmental
  conditions
- Immediate post-flight confirmation that expected raw data files were
  recorded

These checks aim to ensure that data are suitable for downstream processing,
but do not guarantee that all data will be optimal for every analysis.

---

## Quality control during processing

Standard processing pipelines apply a series of automated and semi-automated
checks as part of routine product generation.

Typical processing-stage QC includes:

- Removal of extreme outliers in LiDAR point clouds
- Consistency checks between LiDAR-derived surfaces and optical products
- Verification of expected spatial resolution and spatial extent
- Radiometric scaling and metadata checks for hyperspectral products
- Detection of missing or incomplete output products

Processing logs and configuration files provide traceability of the parameters
used to generate each output.

---

## What users should check

Users are encouraged to perform basic QC checks before analysis, including:

- Confirming spatial coverage and alignment of products (e.g. DSM,
  orthomosaics)
- Inspecting for obvious artefacts (striping, seams, missing lines)
- Reviewing metadata for spatial resolution, coordinate reference system, and
  processing version
- Assessing whether environmental conditions (wind, cloud, sun angle) may have
  influenced data quality

For hyperspectral data, users should also consider signal-to-noise
characteristics and band-specific artefacts relevant to their application.

---

## Quality metrics and error reporting

Not all standard data products are delivered with formal error estimates or
uncertainty surfaces at this stage but will in the future.

Where available, supplementary information may include:

- Nominal spatial resolution and point density
- Acquisition geometry (altitude, overlap, flight direction)
- Basic completeness indicators (e.g. missing data flags)

Users requiring formal error propagation or uncertainty quantification should
treat standard products as inputs to further analysis rather than final
error-bounded measurements.

---

## Reporting and citation guidance

When publishing or reporting results derived from APPN UAV data, users are
encouraged to:

- Clearly state the platform and standard pipeline used (e.g. CALViS standard
  pipeline)
- Report nominal spatial resolution rather than implying pixel-scale accuracy
- Describe any additional processing, filtering, or corrections applied by the
  user
- Note known limitations or deviations from standard operating procedures

Where possible, reference the relevant APPN documentation or pipeline version
to support reproducibility.

---

## Deviations and non-standard workflows

Any deviation from standard acquisition or processing workflows may affect
data quality and comparability.

Users should:

- Document deviations clearly in project records and publications
- Avoid direct comparison with standard datasets without appropriate caveats
- Consult APPN staff if uncertainty exists around data interpretation
