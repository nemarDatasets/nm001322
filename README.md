[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001322-blue)](https://doi.org/10.82901/nemar.nm001322)

# Data from "Spontaneous alpha power lateralization predicts detection performance in an un-cued signal detection task", PlosOne2016

## Dataset overview

Unfiltered continuous 24-bit BioSemi ActiveTwo EEG recordings (`DatasetType: "raw"`, `2048.0 Hz`, `32` scalp EEG channels + `8` `EXG` channels + `Status` trigger channel in native `.bdf` format) from `23` healthy young-adult participants performing an uncued visuospatial signal detection task (`task-signaldetection`) at Pontificia Universidad Católica de Chile:

- Upstream Zenodo release: Gonzalo Boncompte, Mario Villena-Gonzalez, Vladimir López, and Diego Cosmelli, https://doi.org/10.5281/zenodo.58525 (`CC-BY-4.0`)
- Companion article: Boncompte, Villena-Gonzalez, Cosmelli, & López (2016), *PLOS ONE* 11(8):e0160347, https://doi.org/10.1371/journal.pone.0160347

Total duration across all 23 BDF recordings is `18.72 hours` (`18.721111 h`) measured directly from the BDF headers.

## Task label and BioSemi `Status` triggers

- `task-signaldetection`: Continuous uncued visuospatial signal detection task with peripheral visual targets embedded in 60 Hz dynamic gray-disk distractors (`S1.bdf`..`S24.bdf` -> `sub-<ID>_task-signaldetection_eeg.bdf`).
- Hardware trigger transitions extracted from the 24-bit BioSemi `Status` channel (`status_<code>`) are stored in per-recording `*_events.tsv`. Because numeric trigger code assignments are not tabulated in Zenodo `58525` or the article text, their `Levels` entries in root `events.json` are marked `'not documented upstream'` (`value` preserves the exact integer `Status` code).

## Participant count and upstream archive inventory (`sourcedata/README`)

Boncompte et al. (2016) recruited 24 healthy adults (11 females, mean age 23 years; 3 discarded from final behavioral/EEG analyses due to high false-positive rates); Zenodo 10.5281/zenodo.58525 distributes 23 raw BDF files (S1..S15 and S17..S24; S16 is not present in the upstream archives), all 23 of which are included as sub-01..sub-15 and sub-17..sub-24. All 16 `.rar` archives in Zenodo `58525` were unpacked and converted with zero omitted files.

## Acquisition and channel configuration

EEG was acquired at `2048.0 Hz` (`50 Hz` Chile mains, online `CMS/DRL` common-mode loop, hardware 5th-order sinc anti-aliasing decimation filter at `417.0 Hz`, `SoftwareFilters: "n/a"`) using a 32-channel 10-20 `BioSemi ActiveTwo` system plus 6 external electrodes (`2` mastoid references and `4` EOG electrodes above/below right eye and outer canthi). Because per-pin `EXG1..EXG6` assignments are not tabulated upstream, `EXG1..EXG6` (active) and `EXG7..EXG8` (unconnected) are typed `MISC` in `*_channels.tsv`. Only the 256-byte ASCII BDF header date/subject fields were scrubbed (`01.01.85` / `X X X X`), leaving all 24-bit samples unchanged.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control report (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated during NEMAR curation; it is not upstream data.

## Licence and ethics approvals

- Licence: `CC-BY-4.0` (matching Zenodo `10.5281/zenodo.58525`).
- Ethics approval (from Boncompte et al., 2016, https://doi.org/10.1371/journal.pone.0160347, Methods -> Participants, recorded verbatim in `dataset_description.json` `EthicsApprovals`): "All of them provided written consent to participate, in accordance with Pontificia Universidad Católica de Chile’s and Helsinsky’s declaration standards. This experiment was approved by the ethics committee of the psychology school of this university and was done accordingly."
