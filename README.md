[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000667-blue)](https://doi.org/10.82901/nemar.nm000667)

# fNIRS Hackathon Data (podcast dialogue listening, 8 adults)

BIDS-NIRS conversion (SNIRF) of the raw functional near-infrared spectroscopy recordings in "fNIRS Hackathon Data" by Jaimy Hannah and Giovanni M. Di Liberto. Eight people sat together and listened to podcast dialogue clips while fNIRS was recorded from all of them at the same time.

## Overview

- 8 participants, 1 recording each, 8 SNIRF recordings, 9.914 h in total (about 74 minutes per participant).
- Raw continuous-wave light intensity at 760 and 850 nm, 100 Hz.
- 18 source-detector pairs (16 long-separation and 2 short-separation), 2 wavelengths: 36 channels per recording.

## Source

- Repository: OSF project vsb8h, version 1 (14 April 2026, as stated in the source README)
- URL: https://osf.io/vsb8h
- DOI: the OSF project has no DOI of its own; the URL above is its identifier.
- Creators: Jaimy Hannah; Giovanni M. Di Liberto
- Licence stated by the source: CC-BY-4.0
- Paper describing the experiment: Wilroth et al. (2026), "Investigating neural speech processing with functional near infrared spectroscopy: considerations for temporal response functions", bioRxiv, https://doi.org/10.64898/2026.03.20.713212

## Task

The label `task-podcastlistening` stands for the podcast listening experiment described in the source README and the paper. The experiment took place at the 1st CNSP Hackathon in Maastricht, the Netherlands. The 28 clips were presented through loudspeakers in one session, in a pre-determined random order, each followed by a short break in which participants rated their interest in the dialogue. The original audio is available from the authors on request and is not included.

## Participants

participants.tsv lists the 8 participants by the code used in the source release. The release has no per-participant table. The paper reports the group only: four female and four male, 25 to 43 years of age (mean 30.63).

## Recording

Brite Ultra System with Brite MKII devices (Artinis Medical Systems), 10 sources and 8 detectors per person, over frontal and temporal regions. The paper gives 16 long-separation and two short-separation channels, which matches the 18 pairs in the files. The source README instead counts 16 channels including the 2 short-separation ones.

## Events

Each recording has 60 events: 28 clip starts ("Device 1: S - Start (12130)"), 28 clip ends ("Device 1: E - End (12130)") and four rest markers ("R - Rest", "Q - End of Rest", "R - test", "Q - rest end"), 480 events in all. `trial_type` is the stimulus name stored in the source file. The paper notes that triggers were sent by hand with button presses, so event times are not precise to the sample. The release does not say which clip was played in which trial of the raw files.

## Conversion

- Signals, time vector and probe were copied unchanged from the 8 raw SNIRF files of the source. Nothing was filtered, resampled, cropped or rescaled.
- Only the metadata tags of the SNIRF files were rewritten: the subject identifier is the BIDS label and the measurement date is reduced to 1 January of the recording year. The device, export, recording-software and study tags were dropped; units and the time of day were kept.
- The source and detector labels are stored without compression; their values are unchanged.
- The source stores a flat 2-D probe layout. optodes.tsv gives x and y of that layout, with z as n/a; these are not anatomical positions.

## Not included

The source also holds 10 MATLAB files: 8 with preprocessed fNIRS at 25 Hz (one per participant) and 2 with stimulus features. They are not needed to use the raw recordings and are not part of this copy. They remain available, with the original SNIRF files, at https://osf.io/vsb8h.

## Quality report

derivatives/neuralreport/ holds an automatic quality summary of the recordings.

## Ethics

From the paper: "The study was approved by the School of Computer Science and Statistics Research Ethics Committee at the University of Dublin, Trinity College, and all participants provided written informed consent."

## Licence and citation

CC-BY-4.0, as in the source; see LICENSE. Please cite Jaimy Hannah and Giovanni M. Di Liberto, "fNIRS Hackathon Data", https://osf.io/vsb8h, and the paper above.
