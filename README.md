[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm002040-blue)](https://doi.org/10.82901/nemar.nm002040)

# Shining new light on sensory brain activation and physiological measurement in seals using wearable optical technology

This raw fNIRS dataset contains ten tactile recordings from five juvenile grey seals (*Halichoerus grypus*). Each seal contributed two runs of whisker stimulation.

## Source

McKnight and colleagues deposited [Figshare version 1](https://doi.org/10.6084/m9.figshare.14207933.v1) under CC-BY-4.0 (see LICENSE and the [DataCite rights record](https://api.datacite.org/dois/10.6084/m9.figshare.14207933.v1)). The [study paper](https://doi.org/10.1098/rstb.2020.0224) describes the protocol and analysis.

## Recording scope and identity

Of the 29 Homer .nirs files on Figshare, this conversion includes the ten tactile recordings. It preserves their intensity matrices, probe layout and stimulus markers in SNIRF. Homer processing results, auxiliary arrays, the analysis script (fNIRSAnalysis.asv) and the outlier table (outlier.xlsx) are excluded.

The tactile filenames identify the same five animals across two runs. Each row of participants.tsv represents one seal. Both recordings for that seal share one subject directory. The label `task-tactile` denotes whisker stimulation and `run-01` and `run-02` follow the source run numbers. The events tables preserve the original marker spelling, including L and R, without inferring which side of the animal was stimulated.

The other 19 recordings remain on Figshare. The ten visual runs (torchlight) and nine acoustic runs (sound) are numbered within each task. The available source materials do not link those run numbers to individual seals. These runs are excluded from the BIDS tree and NeuralReport.

## Acquisition and conversion

The Artinis Medical Systems BV Brite24 sampled at 10 Hz. The conversion retains that rate and all 56 intensity traces per recording (16 sources, 8 detectors, 28 pairs at two wavelengths). The source files specify 758 and 839.5 nm. The paper describes nominal 760 and 850 nm light sources and analyzes 20 long pairs after excluding eight short pairs. Its 5 Hz analysis downsampling is separate from these recordings.

The 10 included tactile recordings span 0.9432 hours in total. SNIRF dates and clock times are fixed placeholders. Relative sample times and marker onsets are in seconds. Zero event duration denotes a point marker.

## Animal ethics

The paper's Ethics section states

> Procedures for capture, handling and housing of animals conformed to the Animals (Scientific Procedures) Act 1986, under the Sea Mammal Research Units' Home Office licence (no. 70/7806) and were performed by personnel deemed competent under EU directive of the protection of animals used for scientific purposes.

## Recording Setup

Each SNIRF recording contains 56 channels per recording.
