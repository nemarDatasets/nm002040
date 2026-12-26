# Shining new light on sensory brain activation and physiological measurement in seals using wearable optical technology

This raw fNIRS dataset contains 29 recordings from a study of five juvenile grey seals (*Halichoerus grypus*). Ten tactile recordings can be paired by animal. The other 19 recordings have a task and run number but no documented animal assignment.

## Source

McKnight and colleagues deposited [Figshare version 1](https://doi.org/10.6084/m9.figshare.14207933.v1) under CC-BY-4.0 (see LICENSE and the [DataCite rights record](https://api.datacite.org/dois/10.6084/m9.figshare.14207933.v1)). The [study paper](https://doi.org/10.1098/rstb.2020.0224) describes the protocol and analysis.

## Recording scope and identity

The 10 paired tactile Homer .nirs intensity matrices were converted to SNIRF. The 10 visual and 9 acoustic runs lack animal-ID keys and remain available upstream on Figshare. The archive's analysis script (fNIRSAnalysis.asv) and outlier table (outlier.xlsx) remain on Figshare. This conversion retains the intensity data, probe layout and stimulus markers. It excludes Homer processing results and auxiliary arrays.

- **Tactile** — The source filenames identify five animals with two repeated runs each. Each animal has one stable subject label in participants.tsv and one directory containing both task-tactile runs (01 and 02). The experiment stimulated the whiskers. L and R retain the source marker convention without assigning anatomical laterality.
- **Visual** — Ten task-visual runs (01–10) on Figshare record torchlight stimulation; they are not included here because they lack animal-ID keys.
- **Acoustic** — Nine task-acoustic runs (01–09) on Figshare record sound presentation; they are not included here because they lack animal-ID keys.

The visual and acoustic filenames number recordings within each task. The source files, analysis materials and paper provide no key linking these numbers to individual seals. Only the ten paired tactile recordings are included in this BIDS dataset and NeuralReport.

## Acquisition and conversion

The Artinis Medical Systems BV Brite24 sampled at 10 Hz. The conversion retains that rate and all 56 intensity traces per recording (16 sources, 8 detectors, 28 pairs at two wavelengths). The source files specify 758 and 839.5 nm. The paper describes nominal 760 and 850 nm light sources and analyzes 20 long pairs after excluding eight short pairs. Its 5 Hz analysis downsampling is separate from these recordings.

The 10 included tactile recordings span 0.9432 hours in total. SNIRF dates and clock times are fixed placeholders. Relative sample times and marker onsets are in seconds. Zero event duration denotes a point marker.

## Animal ethics

The paper's Ethics section states

> Procedures for capture, handling and housing of animals conformed to the Animals (Scientific Procedures) Act 1986, under the Sea Mammal Research Units' Home Office licence (no. 70/7806) and were performed by personnel deemed competent under EU directive of the protection of animals used for scientific purposes.
