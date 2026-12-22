[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001782-blue)](https://doi.org/10.82901/nemar.nm001782)

# Electroencephalogram-based Decoding Cognitive States usingConvolutional Neural Network and Likelihood Ratio Based Score Fusion

BIDS conversion of the public Figshare release (`doi:10.6084/m9.figshare.4751320.v2`, EEG, `task-visual`) associated with Zafar, Dass, and Malik (2017), *Electroencephalogram-based decoding cognitive states using convolutional neural network and likelihood ratio based score fusion*, PLOS ONE 12(5): e0178410 (`doi:10.1371/journal.pone.0178410`). License: `CC-BY-4.0`. *(Note: the heading above reproduces the verbatim upstream Figshare v2 dataset title string, including `usingConvolutional`.)*

## Source and Attribution

- **Source Archive**: Figshare (`https://doi.org/10.6084/m9.figshare.4751320.v2`, version 2)
- **Associated Publication**: Zafar, R., Dass, S. C., & Malik, A. S. (2017). Electroencephalogram-based decoding cognitive states using convolutional neural network and likelihood ratio based score fusion. *PLOS ONE*, 12(5), e0178410 (`https://doi.org/10.1371/journal.pone.0178410`).
- **Author**: Raheel Zafar
- **License**: `CC-BY-4.0` (see `LICENSE`)
- **Ethics**: All participants submitted the written consent form before the start of the experiment. The study protocol was approved by the Universiti Teknologi PETRONAS (UTP) ethics committee under UTP Reg. No: 13–10 and the EEG data was recorded at UTP (`doi:10.1371/journal.pone.0178410`).

## Experimental Paradigm (Visual Event-Related Task)

Continuous scalp EEG was recorded at Universiti Teknologi PETRONAS (UTP) during a visual cognitive-state decoding paradigm (`task-visual`) in which participants viewed visual stimuli (40 object and 40 non-object stimulus trials in the original paradigm described by Zafar et al., 2017) used to decode cognitive states from EEG features.

## Dataset Summary and Acquisition

- **Subjects**: 4 (`sub-01`, `sub-02`, `sub-03`, `sub-04`)
- **Sessions**: None (single-session unnested subject directories)
- **Recordings**: 4 continuous BrainVision EEG recordings (`1` per subject), totaling `5240.976 s` (`1.4558 h`):
  - `sub-01_task-visual_eeg`: `1317.508 s`
  - `sub-02_task-visual_eeg`: `1310.244 s`
  - `sub-03_task-visual_eeg`: `1308.428 s`
  - `sub-04_task-visual_eeg`: `1304.796 s`
- **Channel Count**: `134` channels per recording (`128` scalp channels `EE1`–`EE128Ref` from a 128-channel EGI HydroCel sensor net plus `6` auxiliary/reference channels `PE129`, `ECzRef`, `PHEOG`, `PVEOG`, `POTHER1`, `POTHER2`; all `134` channels are typed `EEG` in `*_channels.tsv` with `EEGChannelCount: 134` and `status: good`).
- **Sampling Rate**: `250.0 Hz` (`SamplingInterval=4000.0` microseconds in `.vhdr`) across all `4` recordings.
- **Acquisition Metadata**: `RecordingType: continuous`, `PowerLineFrequency: 50` Hz, `Manufacturer: n/a`, `EEGReference: n/a`, `SoftwareFilters: n/a`, `BinaryFormat: IEEE_FLOAT_32` (BrainVision `MULTIPLEXED`).

## Event Markers and Companion Files

Each subject's EEG recording is stored as a matched BrainVision triplet (`.eeg`, `.vhdr`, `.vmrk`) exported via `pybv 0.8.1`:
- `sub-01/eeg/sub-01_task-visual_eeg.{eeg,vhdr,vmrk}`
- `sub-02/eeg/sub-02_task-visual_eeg.{eeg,vhdr,vmrk}`
- `sub-03/eeg/sub-03_task-visual_eeg.{eeg,vhdr,vmrk}`
- `sub-04/eeg/sub-04_task-visual_eeg.{eeg,vhdr,vmrk}`

All four `.vhdr` headers (`DataFile` and `MarkerFile`) and all four `.vmrk` marker files (`DataFile`) reference the matching `sub-0X_task-visual_eeg` companion filenames. Note that the upstream Figshare release contained continuous recordings without embedded stimulus triggers, so all four `.vmrk` files contain standard BrainVision `[Common Infos]` and `[Marker Infos]` header sections with `0` stimulus markers, and no `*_events.tsv` files are present.

## Directory layout

- `dataset_description.json`: BIDS dataset metadata, source DOI, references, acknowledgment, and ethics approval (`Version: 1.0.1`).
- `README.md`: Dataset overview, task and acquisition details, marker documentation, and file layout.
- `CHANGES`: Tab-delimited revision history (`1.0.0`, `1.0.1`).
- `LICENSE`: Full `CC-BY-4.0` license text.
- `participants.tsv`, `participants.json`: Participant table (`sub-01` through `sub-04`) and column definitions.
- `sub-01/` through `sub-04/`:
  - `sub-0X_scans.tsv`: Recording inventory for each subject.
  - `eeg/sub-0X_task-visual_eeg.{eeg,vhdr,vmrk}`: BrainVision continuous EEG data, header, and marker files.
  - `eeg/sub-0X_task-visual_eeg.json`: BIDS EEG sidecar metadata (`TaskName: visual`, `SamplingFrequency: 250.0`).
  - `eeg/sub-0X_task-visual_channels.tsv`: Channel table (`134` `EEG` channels).
- `derivatives/neuralreport/`: Automated NeuralReport quality-control derivative (`dataset_description.json`, `README.md`, `summary.json`, `report.html`).
