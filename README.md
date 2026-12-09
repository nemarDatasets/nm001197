[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001197-blue)](https://doi.org/10.82901/nemar.nm001197)

# High-frequency stimulation–induced secondary hyperalgesia: Data in healthy adults.

## Overview

Signal-identical BIDS-EEG (`BIDS 1.10.0`, `DatasetType: raw`) conversion of Figshare `https://figshare.com/articles/dataset/High-frequency_stimulation_induced_secondary_hyperalgesia_Data_in_healthy_adults_/33318534/1` (`DOI: 10.6084/m9.figshare.33318534.v1`, `Version 1`, `CC-BY-4.0`), accompanying Michihiro Osumi (2026, *PLoS One*, `https://doi.org/10.1371/journal.pone.0358552`).

- **Participants (`16` of `16` healthy adults, `1.623885` hours total):** The paper reports `16` pain-free right-handed healthy adults (aged `22`–`38` years, `mean = 28.5`, `SD = 4.61`; `7` women, `9` men). All `16` upstream subjects (`id1`–`id16` -> `sub-01`–`sub-16`) are present, with per-subject `age`, `handedness`, HFS electrical intensity (`mA`), HFS/pinprick NRS pain ratings, and tactile temporal-order-judgment PSS metrics transcribed from upstream `data.csv` into `participants.tsv` (per-subject sex is not released in `data.csv`).
- **Task label key (`32` BDF recordings = `2` per subject):** Both tasks are eyes-closed resting-state EEG sessions (nominal `3 min` protocol; `6` upstream files in `sub-02`, `sub-06`, and `sub-10` span `94`–`116 s` as deposited upstream):
  - `task-preclose` (upstream `id<N>pre_close.bdf`): eyes-closed resting-state EEG recorded **before** forearm high-frequency electrical stimulation (`HFS`).
  - `task-painclose` (upstream `id<N>pain_close.bdf`): eyes-closed resting-state EEG recorded **after** `10` trains of `100 Hz` forearm `HFS` during acute experimentally induced secondary hyperalgesia.
- **EEG acquisition (`2048.0 Hz` BioSemi ActiveTwo, Nara `60 Hz` mains):** `64` `10-20` scalp `EEG` electrodes (`uV`) + `Status` (`TRIG`), `CMS/DRL` active common-mode reference/ground, `417.0 Hz` 5th-order sinc anti-aliasing filter (DC `low_cutoff = n/a`). Signal bytes are identical to upstream BDFs; only header patient/recording/date strings were anonymised.

## Citation, licence basis, and ethics (`2026-12-06`)

- **Dataset citation (`SourceDatasets` / `Authors`):** Michihiro Osumi (2026). *High-frequency stimulation–induced secondary hyperalgesia: Data in healthy adults.* (`Version 1`). Figshare, `https://doi.org/10.6084/m9.figshare.33318534.v1`.
- **Licence (`CC-BY-4.0`):** DataCite `rightsList` for `10.6084/m9.figshare.33318534.v1` declares *Creative Commons Attribution 4.0 International* (`CC-BY-4.0`), matching the *Data Availability* statement in Osumi (2026) (`"The deposited dataset is released under a CC BY 4.0 license."`).
- **Ethics approvals (`EthicsApprovals`):** `"The study was approved by the Ethics Committee of Kio University (No. R5-51) and registered with the University Hospital Medical Information Network Clinical Trials Registry (UMIN000053182)."` (verbatim from *Methods — Participants* of Osumi, 2026, `https://doi.org/10.1371/journal.pone.0358552`).
