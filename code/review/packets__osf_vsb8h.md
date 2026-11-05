# Review packet: osf_vsb8h

- cid: osf:vsb8h | family: snirf | census format: snirf | device: unknown | licence: CC-BY-4.0 | census hours 9.91 | census participants 8
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_vsb8h/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/4efc8a880f/scripts/fnirs_bids (commit 4efc8a880f)
- dataset config: none (template defaults)

## Gate report
```json
{
 "id": "osf_vsb8h",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 241,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 168,
   "warning:JSON_KEY_RECOMMENDED": 73
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 8,
  "ok": 8,
  "data_exact": 8,
  "n_times_ok": 8,
  "time_equal": 8,
  "mne_ok": 8
 },
 "events": {
  "expected": 480,
  "tsv": 480,
  "src_stim_rows": 480,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 54,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 54,
 "bytes": 252982494,
 "subjects": 8,
 "hours": 9.914,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 8, 'duplicates_by_fingerprint': 0}; selected 8; ok 8; fail 0; subjects 8 (census measured 8); hours 9.914; subject rules {'auto:stem_token': 8}
- errors: 0
- first and last recordings (of 8):
  - {"bids": "sub-25117/nirs/sub-25117_task-unknown_nirs.snirf", "n_times_src": 446166, "n_times_out": 446166, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "snirf_stim", "fs": 100.0, "duration_s": 4461.66, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 10, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-25118/nirs/sub-25118_task-unknown_nirs.snirf", "n_times_src": 446150, "n_times_out": 446150, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "snirf_stim", "fs": 100.0, "duration_s": 4461.5, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 10, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-25119/nirs/sub-25119_task-unknown_nirs.snirf", "n_times_src": 446138, "n_times_out": 446138, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "snirf_stim", "fs": 100.0, "duration_s": 4461.38, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 10, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-25262/nirs/sub-25262_task-unknown_nirs.snirf", "n_times_src": 446153, "n_times_out": 446153, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "snirf_stim", "fs": 100.0, "duration_s": 4461.53, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 10, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 36}}
  - {"bids": "sub-25264/nirs/sub-25264_task-unknown_nirs.snirf", "n_times_src": 446145, "n_times_out": 446145, "n_ch_src": 36, "data_exact": true, "time_equal": true, "events_src": 60, "events_tsv": 60, "events_from": "snirf_stim", "fs": 100.0, "duration_s": 4461.45, "pos_dim": 2, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 10, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 36}}
- aggregates over recordings: {'data_exact': 8, 'time_equal': 8, 'mne_ok': 8, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 8, 'events_from_snirf_stim': 8}

## Tree (top level + first subject; tree total 54 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-25117
- sub-25118
- sub-25119
- sub-25120
- sub-25127
- sub-25140
- sub-25262
- sub-25264
- task-unknown_events.json
- sub-25117/nirs/sub-25117_task-unknown_channels.tsv
- sub-25117/nirs/sub-25117_task-unknown_nirs.json
- sub-25117/nirs/sub-25117_optodes.tsv
- sub-25117/nirs/sub-25117_task-unknown_events.tsv
- sub-25117/nirs/sub-25117_task-unknown_nirs.snirf
- sub-25117/nirs/sub-25117_coordsystem.json

## dataset_description.json
```
{
  "Name": "fNIRS Hackathon Data",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Jaimy Hannah",
    "Giovanni M. Di Liberto"
  ],
  "ReferencesAndLinks": [
    "https://osf.io/vsb8h"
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
      "URL": "https://osf.io/vsb8h"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id
sub-25117
sub-25118
sub-25119
sub-25120
sub-25127
sub-25140
sub-25262
sub-25264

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
# fNIRS Hackathon Data

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

Data from the fNIRS podcast listening experiment in CND

## Source

- Repository: osf (osf:vsb8h)
- URL: https://osf.io/vsb8h
- Creators (repository metadata): Jaimy Hannah; Giovanni M. Di Liberto
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)

## Contents of this copy

- Recordings converted: 8 of 8 selected (snirf files in the release); subjects: 8; total duration: 9.914 h.
- fNIRS recording files found by the census, by format: {'snirf': 8}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 10}. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 288}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 8 converted subjects. The release has no per-subject demographic table, so only participant_id is given.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 8 of 8 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 480 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census: R - test; Q - rest end; Device 1: S - Start (12130); Device 1: E - End (12130); R - Rest; Q - End of Rest.

## Known gaps

- no associated paper identified.


```
## sample sub-25117/nirs/sub-25117_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 100.0,
  "NIRSChannelCount": 36,
  "NIRSSourceOptodeCount": 10,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 4461.66,
  "RecordingType": "continuous"
}

```
## sample sub-25117/nirs/sub-25117_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	n/a	good
S3_D1 850	NIRSCWAMPLITUDE	S3	D1	850.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	850.0	n/a	good
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.0	n/a	good
S5_D3 850	NIRSCWAMPLITUDE	S5	D3	850.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	n/a	good
S5_D4 850	NIRSCWAMPLITUDE	S5	D4	850.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D5 850	NIRSCWAMPLITUDE	S6	D5	850.0	n/a	good
S7_D5 760	NIRSCWAMPLITUDE	S7	D5	760.0	n/a	good
S7_D5 850	NIRSCWAMPLITUDE	S7	D5	850.0	n/a	good
S8_D5 760	NIRSCWAMPLITUDE	S8	D5	760.0	n/a	good
S8_D5 850	NIRSCWAMPLITUDE	S8	D5	850.0	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	n/a	good
S6_D6 850	NIRSCWAMPLITUDE	S6	D6	850.0	n/a	good
S8_D6 760	NIRSCWAMPLITUDE	S8	D6	760.0	n/a	good
S8_D6 850	NIRSCWAMPLITUDE	S8	D6	850.0	n/a	good
S9_D7 760	NIRSCWAMPLITUDE	S9	D7	760.0	n/a	good
S9_D7 850	NIRSCWAMPLITUDE	S9	D7	850.0	n/a	good
S10_D7 760	NIRSCWAMPLITUDE	S10	D
```
## sample sub-25117/nirs/sub-25117_task-unknown_events.tsv
```
onset	duration	trial_type	value
183.0066929	1.0	R - test	1.0
506.3716068	1.0	Q - rest end	1.0
546.8934879	1.0	Device 1: S - Start (12130)	1.0
586.223505	1.0	Device 1: E - End (12130)	1.0
649.6135197	1.0	Device 1: S - Start (12130)	1.0
726.1035099	1.0	Device 1: E - End (12130)	1.0
788.6035099	1.0	Device 1: S - Start (12130)	1.0
867.6635075	1.0	Device 1: E - End (12130)	1.0
887.6735172	1.0	Device 1: S - Start (12130)	1.0
978.183527	1.0	Device 1: E - End (12130)	1.0
1006.153498	1.0	Device 1: S - Start (12130)	1.0
1075.153498	1.0	Device 1: E - End (12130)	1.0
1092.783503	1.0	Device 1: S - Start (12130)	1.0
1143.303522	1.0	Device 1: E - End (12130)	1.0
1179.453547	1.0	Device 1: S - Start (12130)	1.0
1270.653498	1.0	Device 1: E - End (12130)	1.0
1286.253473	1.0	Device 1: S - Start (12130)	1.0
1399.813532	1.0	Device 1: E - End (12130)	1.0
1429.023493	1.0	Device 1: S - Start (12130)	1.0
1483.453547	1.0	Device 1: E - End (12130)	1.0
1499.933527	1.0	Device 1: S - Start (12130)	1.0
1562.583551	1.0	Device 1: E - End (12130)	1.0
1595.353449	1.0	Device 1: S - Start (12130)	1.0
1675.583551	1.0	Device 1: E - End (12130)	1.0
1687.923517	1.0	Device 1: S - Start (12130)	1.0
1794.113459	1.0	Device 1: E - End (12130)	1.0
1824.153498	1.0	Device 1: S - Start (12130)	1.0
1942.203547	1.0	Device 1: E - End (12130)	1.0
1961.813532	1.0	Device 1: S - Start (12130)	1.0
2055.513605	1.0	Device 1: E - End (12130)	1.0
2505.415949	1.0	R - Rest	1.0
2810.724787	1.0	Q - End of Rest	1.0
2827.513605	1.0	Device 1: S
```
## sample sub-25117/nirs/sub-25117_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	0.0	30.0	n/a	n/a	n/a	n/a
S2	source	-10.0	0.0	n/a	n/a	n/a	n/a
S3	source	30.0	0.0	n/a	n/a	n/a	n/a
S4	source	105.0	30.0	n/a	n/a	n/a	n/a
S5	source	135.0	0.0	n/a	n/a	n/a	n/a
S6	source	135.0	120.0	n/a	n/a	n/a	n/a
S7	source	145.0	90.0	n/a	n/a	n/a	n/a
S8	source	105.0	90.0	n/a	n/a	n/a	n/a
S9	source	30.0	120.0	n/a	n/a	n/a	n/a
S10	source	0.0	90.0	n/a	n/a	n/a	n/a
D1	detector	0.0	0.0	n/a	n/a	n/a	n/a
D2	detector	30.0	30.0	n/a	n/a	n/a	n/a
D3	detector	135.0	30.0	n/a	n/a	n/a	n/a
D4	detector	105.0	0.0	n/a	n/a	n/a	n/a
D5	detector	135.0	90.0	n/a	n/a	n/a	n/a
D6	detector	105.0	120.0	n/a	n/a	n/a	n/a
D7	detector	30.0	90.0	n/a	n/a	n/a	n/a
D8	detector	0.0	120.0	n/a	n/a	n/a	n/a

```
## sample sub-25117/nirs/sub-25117_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
