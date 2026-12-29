[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000663-blue)](https://doi.org/10.82901/nemar.nm000663)

# Effects of Motor Pacing on Frontal-Haemodynamic Responses during Continuous Finger and Whole-Body Movements

This raw BIDS-NIRS dataset contains 52 frontal continuous-wave fNIRS recordings from 26 participant labels in the Zenodo deposit. Each label has one circle drawing run and one walking run. The release covers the deposited recordings before the article’s analysis exclusions.

## Source

Guérin, Vincent and Delevoye-Turrell, [Zenodo record 5147920](https://zenodo.org/records/5147920), Version 1, DOI https://doi.org/10.5281/zenodo.5147920. The data are licensed under CC-BY-4.0 (see `LICENSE`). Please cite the dataset, [the associated article](https://doi.org/10.1111/psyp.14226) and this BIDS release.

The conversion covers the 52 SNIRF filenames in `nirs_data.zip`. The ten standalone SNIRF files on Zenodo match names and sizes in that archive and do not count as additional runs. The archive’s Wavelet configuration, behavioural measurements, motion capture and original analysis scripts remain at the source. None of the four source ZIP archives is included here.

## Recordings and events

- `task-CD` denotes clockwise circle drawing on a touchscreen. `task-WK` denotes walking in place. Both use `run-1`, with no session directories.
- The Shimadzu FOIRE-3000/16 recordings have 14 sources, 15 detectors and 129 light-intensity channels each. Each channel table has 129 rows. The montage covers frontal and motor regions with Cz as a placement reference.
- The SNIRF time vectors advance by 0.22 seconds per sample (4.54545 Hz, approximately 4.55 Hz). The conversion preserves the time vectors and signal samples without filtering or resampling.
- The 52 event tables contain 988 events (494 in `task-CD`, 494 in `task-WK`). Numeric `trial_type` trigger codes are preserved directly from the source SNIRF stim groups (exact semantic labels are not encoded in the source SNIRF): `3` (468 total: 234 in `task-CD` [9/run], 234 in `task-WK` [9/run]), `5` (156 total: 78 in `task-CD` [3/run], 78 in `task-WK` [3/run]), `6` (26 total: `task-WK` only [1/run]), `7` (156 total: 78 in `task-CD` [3/run], 78 in `task-WK` [3/run]), `8` (156 total: 78 in `task-CD` [3/run], 78 in `task-WK` [3/run]), and `9` (26 total: `task-CD` only [1/run]). Each table lists duplicate stimulus entries once and excludes empty condition placeholders. The SNIRF stimulus groups retain their original structure; see `task-CD_events.json` and `task-WK_events.json` for `Levels`.
- `participants.tsv` contains only `participant_id`. SNIRF headers use the BIDS label and fixed placeholders of 1985-01-01 and 00:00:00 for the acquisition date and time.

## Comparison with the article

The article reports 25 participants in the footnote to section 3.1 and a sampling rate of 2.27 Hz in section 2.4.1. The deposit contains 26 paired labels and a 4.54545 Hz time base. The source does not explain both discrepancies or identify which label to exclude. This release keeps all 26 pairs and makes no assignment to the article’s analysis sample.

## Ethics

Guérin et al. (2023), section 2.1, state “The ethics committee of the University of Lille (France) approved the study (reference 2017-8-S52).”

## Code and derivatives

`code/conversion/` contains the converter and configuration. `code/processing/` contains a separate processing workflow. The historical checks in `code/review/` describe earlier conversion stages. The montage derivative includes fsaverage coordinates. NeuralReport provides the QC summary and HTML report.

## Directory layout

```text
README.md  CHANGES  LICENSE  dataset_description.json
participants.tsv  participants.json
task-CD_events.json  task-WK_events.json
sub-*/nirs/  (*_nirs.snirf, *_nirs.json, *_channels.tsv, *_events.tsv,
              *_optodes.tsv, *_coordsystem.json)
code/README  code/conversion/  code/pipeline/  code/processing/
code/qc/  code/review/  code/track2/  code/summary.json
derivatives/fnirs-montage/
derivatives/neuralreport/
```
