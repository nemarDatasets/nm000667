VERDICT: PASS

# QA review: osf_vsb8h (fNIRS Hackathon, podcast listening, 8 simultaneous recordings, SNIRF), converter snapshot 4efc8a880f, no dataset config

## Summary
The near-native SNIRF copy is correct. All 8 recordings: 36 channels (18 pairs x 760/850 nm, dataType 1), 100 Hz uniform time,
data/time exact, 60 events each (28 Start/End pairs + 4 rest markers). events.tsv onsets equal SNIRF stim onsets minus time[0]
(e.g. 547.743 - 0.850 = 546.893). Privacy is clean: the 10 dropped tags include the export date, measurement name and study
description. The date in the source file names is gone from the tree, and MeasurementDate is reduced to day 01. 8 subjects =
census 8 = 8 CND subject files. There are no P0/P1 findings. Follow-ups: the task label, the cited (submitted) paper, the meaning of the
labels (device serials) and the not-converted CND files.

## Findings

### P2
1. **Task label "unknown"** (all files `_task-unknown_`; gate warning). Every source file name has `_CNSP_podcast_`, and
   README_fNIRS.txt describes podcast listening. Fix: `task_regex` `_CNSP_([A-Za-z]+)_` -> `podcast` (tested on the 8 census paths).
2. **README "Known gaps: no associated paper identified" omits the citation the release gives**. The release README_fNIRS.txt cites
   "Wilroth, Sotero, Tafakkor, Mesquita, Ip, Lau, Hannah & Di Liberto (2026, submitted)" with no DOI. Fix: `known_gaps`/note saying the release
   cites a submitted manuscript (authors/year as given, no DOI). Do not set `paper_doi`.
3. **The not-converted files are only "{'mat': 10}"** (README Contents). They are 8 per-subject CND files (dataSub1-8.mat: HbO, HbR and
   their sum at 25 Hz, cut into 28 trials), the stimulus features (dataStim.mat at 10 Hz, alternateStims/dataStim_25Hz.mat) and
   README_fNIRS.txt (census exts txt:1, not listed). The release does not say which dataSubN belongs to which device/file.
   Fix: `not_converted_note` (PROPOSED_CONFIG).

### P3
4. **Subject labels are device serial numbers**. In every source file SubjectID equals the DeviceID tag, and all 8 files share the same
   start time and the same stim times: the 8 participants were recorded at the same time, one device each (README_fNIRS: "participants
   simultaneously listened"). The labels are fine as pseudonyms, but participants.json ("source code kept") should say what they are.
   Fix: `participants_note`.
5. **Short-separation channels not marked**. In the 2-D layout, S2-D1 and S7-D5 are 10 mm apart against 30 mm for the others. README_fNIRS
   mentions "2 short separation channels". channels.tsv marks all 36 as good. Fix: README note now; a channel annotation later (code).
6. **Trial structure as point events**. "Device 1: S - Start (12130)" / "E - End (12130)" are 28 pairs with duration 1.0 (as in the source).
   The trial durations (about 2 min) are only implicit. Optional: an `events_note` explaining the pairs. The "(12130)" is the trigger device
   serial, also named in aux7/aux8 (Out_12130/In_12130).

## Checks performed
- Read packet, BRIEF, the census CSV row and measure3/rec/osf_vsb8h.json (8 recordings; exts mat 10, snirf 8, txt 1). Listed the source tree
  and read README_fNIRS.txt.
- h5py on source + output sub-25117: metaDataTags (the source has 16 tags, the output 6; MeasurementDate day 01; time of day kept by policy),
  stim names/data, aux names, time[0] and uniform dt, measurementList1, wavelengths, 2-D probe only.
- All 8 source files: SubjectID == DeviceID, identical MeasurementTime and stim onsets, time[0] 0.83-1.18 s.
- conversion_report: 8/8 data_exact/time_equal/mne_ok, events 60/60 each. Binary grep of the whole BIDS tree for the source date/time
  strings: no hit. privacy.json 0 findings.

## Not covered
- The CND .mat files were not opened (whether their channels match the 18 SNIRF pairs).
- No check against existing NEMAR datasets for duplicates (no NEMAR access in this review).

## PROPOSED_CONFIG
```json
{
  "task_regex": "_CNSP_([A-Za-z]+)_",
  "participants_note": [
    "Subject labels are the serial numbers of the eight fNIRS devices (SubjectID equals DeviceID in every source file); the eight participants were recorded at the same time, one device each."
  ],
  "events_note": "'Device 1: S - Start (12130)' and 'Device 1: E - End (12130)' mark the start and end of each of the 28 podcast trials (12130 is the trigger device, also recorded as aux Out_12130/In_12130); 'R - test', 'Q - rest end', 'R - Rest' and 'Q - End of Rest' are the rest-period markers as named in the source.",
  "not_converted_note": "Not converted: dataCND/dataSub1-8.mat (per-subject HbO, HbR and total haemoglobin at 25 Hz cut into the 28 trials, CND format; the release does not map dataSubN to a device/file), dataCND/dataStim.mat and alternateStims/dataStim_25Hz.mat (stimulus features), and README_fNIRS.txt (release description; it lists 2 short-separation channels).",
  "known_gaps": [
    "No published paper: the release README cites Wilroth, Sotero, Tafakkor, Mesquita, Ip, Lau, Hannah & Di Liberto (2026, submitted), without a DOI.",
    "Short-separation channels (S2-D1 and S7-D5, 10 mm in the probe layout) are not flagged in channels.tsv."
  ]
}
```
