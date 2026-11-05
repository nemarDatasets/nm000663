# Review packet: zenodo_5147920

- cid: zenodo:5147920 | family: snirf | census format: snirf | device: unknown | licence: CC-BY-4.0 | census hours 12.23 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/zenodo_5147920/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/4efc8a880f/scripts/fnirs_bids (commit 4efc8a880f)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/4efc8a880f/scripts/fnirs_bids/configs/zenodo_5147920.json

## Gate report
```json
{
 "id": "zenodo_5147920",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1327,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 1092,
   "warning:JSON_KEY_RECOMMENDED": 235
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 52,
  "ok": 52,
  "data_exact": 52,
  "n_times_ok": 52,
  "time_equal": 52,
  "mne_ok": 52
 },
 "events": {
  "expected": 988,
  "tsv": 988,
  "src_stim_rows": 2392,
  "duplicate_rows": 988,
  "placeholder_rows": 416,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 267,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 267,
 "bytes": 347258588,
 "subjects": 26,
 "hours": 12.226,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 52, 'duplicates_by_fingerprint': 0}; selected 52; ok 52; fail 0; subjects 26 (census measured unknown); hours 12.226; subject rules {'bids': 52}
- errors: 0
- first and last recordings (of 52):
  - {"bids": "sub-323/nirs/sub-323_task-CD_run-1_nirs.snirf", "n_times_src": 3839, "n_times_out": 3839, "n_ch_src": 129, "data_exact": true, "time_equal": true, "events_src": 46, "events_tsv": 19, "events_from": "snirf_stim", "fs": 4.54545, "duration_s": 844.58, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 129}}
  - {"bids": "sub-301/nirs/sub-301_task-CD_run-1_nirs.snirf", "n_times_src": 3873, "n_times_out": 3873, "n_ch_src": 129, "data_exact": true, "time_equal": true, "events_src": 46, "events_tsv": 19, "events_from": "snirf_stim", "fs": 4.54545, "duration_s": 852.06, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 129}}
  - {"bids": "sub-301/nirs/sub-301_task-WK_run-1_nirs.snirf", "n_times_src": 3990, "n_times_out": 3990, "n_ch_src": 129, "data_exact": true, "time_equal": true, "events_src": 46, "events_tsv": 19, "events_from": "snirf_stim", "fs": 4.54545, "duration_s": 877.8, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 129}}
  - {"bids": "sub-326/nirs/sub-326_task-CD_run-1_nirs.snirf", "n_times_src": 3827, "n_times_out": 3827, "n_ch_src": 129, "data_exact": true, "time_equal": true, "events_src": 46, "events_tsv": 19, "events_from": "snirf_stim", "fs": 4.54545, "duration_s": 841.94, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 129}}
  - {"bids": "sub-326/nirs/sub-326_task-WK_run-1_nirs.snirf", "n_times_src": 3886, "n_times_out": 3886, "n_ch_src": 129, "data_exact": true, "time_equal": true, "events_src": 46, "events_tsv": 19, "events_from": "snirf_stim", "fs": 4.54545, "duration_s": 854.92, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 2, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 129}}
- aggregates over recordings: {'data_exact': 52, 'time_equal': 52, 'mne_ok': 52, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 52, 'events_from_snirf_stim': 52}

## Tree (top level + first subject; tree total 267 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-301
- sub-302
- sub-303
- sub-304
- sub-305
- sub-306
- sub-307
- sub-308
- sub-309
- sub-310
- sub-311
- sub-312
- sub-313
- sub-314
- sub-315
- sub-316
- sub-317
- sub-318
- sub-319
- sub-320

## dataset_description.json
```
{
  "Name": "Effects of Motor Pacing on Frontal-Haemodynamic Responses during Continuous Finger and Whole-Body Movements (fNIRS)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Guérin, Ségolène M. R.",
    "Vincent, Marion A.",
    "Delevoye-Turrell, Yvonne N."
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.5281/zenodo.5147920",
    "https://zenodo.org/record/5147920",
    "https://doi.org/10.1111/psyp.14226"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "4efc8a880f",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.5281/zenodo.5147920",
      "URL": "https://zenodo.org/record/5147920"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1111/psyp.14226)."
}

```
## participants.tsv
```
participant_id
sub-301
sub-302
sub-303
sub-304
sub-305
sub-306
sub-307
sub-308
sub-309
sub-310
sub-311
sub-312
sub-313
sub-314
sub-315
sub-316
sub-317
sub-318
sub-319
sub-320
sub-321
sub-322
sub-323
sub-324
sub-325
sub-326

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Effects of Motor Pacing on Frontal-Haemodynamic Responses during Continuous Finger and Whole-Body Movements (fNIRS)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Data set and code for the article "Effects of Motor Pacing on Frontal-Haemodynamic Responses during Continuous Upper-Limb and Whole-Body Movements"

## Source

- Repository: zenodo (zenodo:5147920)
- Dataset DOI: https://doi.org/10.5281/zenodo.5147920
- URL: https://zenodo.org/record/5147920
- Creators (repository metadata): Guérin, Ségolène M. R.; Vincent, Marion A.; Delevoye-Turrell, Yvonne N.
- Publication year: 2021
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1111/psyp.14226 (Effects of motor pacing on frontal‐hemodynamic responses during continuous upper‐limb and whole‐body movements) [repository metadata (DOI in repository text)]

## Contents of this copy

- Recordings converted: 52 of 52 selected (snirf files in the release); subjects: 26; total duration: 12.226 h.
- fNIRS recording files found by the census, by format: {'snirf': 52}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 26, 'r': 3, 'rmd': 2, 'cfg': 1}. They stay available from the source repository.
- Task labels: CD = circle drawing, WK = walking (task names in the release analysis scripts, behavioral_data_processing.Rmd).
- Tasks (BIDS task labels): CD, WK.
- Wavelengths (census, nm): 780; 805; 830.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 6708}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 26 converted subjects. The release has no per-subject demographic table, so only participant_id is given.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 52 of 52 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 988 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 988 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- 416 placeholder stimulus entries (a condition with no trials stored as a single 0) are not events and are not listed.
- Condition labels found by the census: 1; 2; 3; 4; 5; 6; 7; 8; 9.


```
## sample sub-301/nirs/sub-301_task-CD_run-1_nirs.json
```
{
  "TaskName": "CD",
  "SamplingFrequency": 4.54545,
  "NIRSChannelCount": 129,
  "NIRSSourceOptodeCount": 14,
  "NIRSDetectorOptodeCount": 15,
  "RecordingDuration": 852.06,
  "RecordingType": "continuous"
}

```
## sample sub-301/nirs/sub-301_task-CD_run-1_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 780	NIRSCWAMPLITUDE	S1	D1	780.0	n/a	good
S1_D2 780	NIRSCWAMPLITUDE	S1	D2	780.0	n/a	good
S2_D1 780	NIRSCWAMPLITUDE	S2	D1	780.0	n/a	good
S1_D3 780	NIRSCWAMPLITUDE	S1	D3	780.0	n/a	good
S3_D2 780	NIRSCWAMPLITUDE	S3	D2	780.0	n/a	good
S2_D3 780	NIRSCWAMPLITUDE	S2	D3	780.0	n/a	good
S3_D3 780	NIRSCWAMPLITUDE	S3	D3	780.0	n/a	good
S2_D4 780	NIRSCWAMPLITUDE	S2	D4	780.0	n/a	good
S5_D3 780	NIRSCWAMPLITUDE	S5	D3	780.0	n/a	good
S3_D5 780	NIRSCWAMPLITUDE	S3	D5	780.0	n/a	good
S4_D4 780	NIRSCWAMPLITUDE	S4	D4	780.0	n/a	good
S5_D4 780	NIRSCWAMPLITUDE	S5	D4	780.0	n/a	good
S5_D5 780	NIRSCWAMPLITUDE	S5	D5	780.0	n/a	good
S6_D5 780	NIRSCWAMPLITUDE	S6	D5	780.0	n/a	good
S4_D6 780	NIRSCWAMPLITUDE	S4	D6	780.0	n/a	good
S7_D4 780	NIRSCWAMPLITUDE	S7	D4	780.0	n/a	good
S5_D7 780	NIRSCWAMPLITUDE	S5	D7	780.0	n/a	good
S8_D5 780	NIRSCWAMPLITUDE	S8	D5	780.0	n/a	good
S6_D8 780	NIRSCWAMPLITUDE	S6	D8	780.0	n/a	good
S7_D6 780	NIRSCWAMPLITUDE	S7	D6	780.0	n/a	good
S7_D7 780	NIRSCWAMPLITUDE	S7	D7	780.0	n/a	good
S8_D7 780	NIRSCWAMPLITUDE	S8	D7	780.0	n/a	good
S8_D8 780	NIRSCWAMPLITUDE	S8	D8	780.0	n/a	good
S9_D6 780	NIRSCWAMPLITUDE	S9	D6	780.0	n/a	good
S7_D9 780	NIRSCWAMPLITUDE	S7	D9	780.0	n/a	good
S10_D7 780	NIRSCWAMPLITUDE	S10	D7	780.0	n/a	good
S8_D10 780	NIRSCWAMPLITUDE	S8	D10	780.0	n/a	good
S11_D8 780	NIRSCWAMPLITUDE	S11	D8	780.0	n/a	good
S9_D9 780	NIRSCWAMPLITUDE	S9	D9	780.0	n/a	good
S10_D9 780	NIRSCWAMPLITUDE	S10	D9	780.0	n/a	good
S10_D10 780	NIRSCWAMPLIT
```
## sample sub-301/nirs/sub-301_task-CD_run-1_events.tsv
```
onset	duration	trial_type	value
22.44	10.0	9	1.0
84.26	10.0	7	1.0
124.3	10.0	3	1.0
150.26	10.0	7	1.0
190.3	10.0	3	1.0
216.26	10.0	7	1.0
256.3	10.0	3	1.0
344.52	10.0	5	1.0
384.56	10.0	3	1.0
418.44	10.0	5	1.0
458.48	10.0	3	1.0
486.64	10.0	5	1.0
526.68	10.0	3	1.0
617.54	10.0	8	1.0
657.58	10.0	3	1.0
691.68	10.0	8	1.0
731.72	10.0	3	1.0
766.7	10.0	8	1.0
806.74	10.0	3	1.0

```
## sample sub-301/nirs/sub-301_optodes.tsv
```
name	type	x	y	z
S1	source	0.0	87.0	-3.0
S2	source	-36.0	76.0	24.0
S3	source	36.0	76.0	24.0
S4	source	-48.0	59.0	44.0
S5	source	0.0	63.0	61.0
S6	source	48.0	59.0	44.0
S7	source	-33.0	33.0	74.0
S8	source	33.0	33.0	74.0
S9	source	-63.0	0.0	61.0
S10	source	0.0	0.0	88.0
S11	source	63.0	0.0	61.0
S12	source	-33.0	-33.0	74.0
S13	source	33.0	-33.0	74.0
S14	source	0.0	-82.0	31.0
D1	detector	-27.0	83.0	-3.0
D2	detector	27.0	83.0	-3.0
D3	detector	0.0	82.0	31.0
D4	detector	-25.0	62.0	56.0
D5	detector	25.0	62.0	56.0
D6	detector	-59.0	31.0	56.0
D7	detector	0.0	34.0	81.0
D8	detector	59.0	31.0	56.0
D9	detector	-34.0	0.0	81.0
D10	detector	34.0	0.0	81.0
D11	detector	-59.0	-31.0	56.0
D12	detector	0.0	-34.0	81.0
D13	detector	59.0	-31.0	56.0
D14	detector	-36.0	-76.0	24.0
D15	detector	36.0	-76.0	24.0

```
## sample sub-301/nirs/sub-301_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
