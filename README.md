[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001643-blue)](https://doi.org/10.82901/nemar.nm001643)

# Dataset accompanying 'The Representation of Priors and Decisions in The Human Parietal Cortex'

This is a derivative MEG dataset containing source-localized, time-frequency power epochs rather than raw sensor recordings.

Source and scope
================
This conversion is from the immutable Zenodo release https://doi.org/10.5281/zenodo.10209832 (CC BY 4.0). The registry title above is retained verbatim. The source release contains five MATLAB data files, one MATLAB analysis script, and sixty text files of figure-summary values. Participant-level neural signals are the 26 structures in data_2.mat through data_5.mat, and all 26 were converted. data_1.mat contains a neural mass model rather than participant recordings and was omitted. The analysis script and sixty figure-summary text files were also omitted because they are code or summary tables, not additional neurophysiology recordings.

Data representation
===================
Each participant structure contains eight source-space virtual channels and 100 samples per epoch from -2.00 through 2.95 seconds at a deposited sampling rate of 20 Hz. Twenty-four structures contain 600 epochs and two contain 450 epochs, for 15,300 epochs total. For BIDS storage, each participant's epochs are concatenated in source order into one FIF file; events.tsv identifies every five-second epoch. No samples were interpolated or rescaled during this conversion. Channel physical units are not documented by the source and are therefore recorded as n/a. The labels lHTag/rHTag, lFEF/rFEF, lPar/rPar, and lHTagOcc/rHTagOcc are the source labels for paired left/right virtual channels. The task label dotmotion means the dot-motion perceptual decision-making task described by the record and paper.

Processing provenance
=====================
The paper reports original MEG acquisition at 1.2 kHz with an Elekta Neuromag VectorView 306 system. Source processing used MaxFilter, downsampling to 200 Hz, 1-80 Hz band-pass and 50 Hz band-stop filtering, artifact rejection, ICA, LCMV beamforming, and sliding-window time-frequency analysis. The deposited arrays are source-space power time series sampled at 20 Hz, so DatasetType is derivative and the processing is recorded in GeneratedBy.

Participants and ethics
=======================
The source states a final imaging sample of 26 participants, matching the 26 participant structures and 26 sub-* directories here. Conversion labels sub-p01 through sub-p26 preserve source structure order and do not assert any identity outside this release. The paper states exactly: "Ethical approval for the study was granted by the local ethics board (Medical Sciences Interdivisional Research Ethics Committee, R53476/RE004), and all participants provided written informed consent."

License and citation
====================
The source release is licensed CC BY 4.0. Cite the versioned dataset DOI 10.5281/zenodo.10209832 and the associated article, Marshall et al. (2024), https://doi.org/10.1371/journal.pbio.3002383.
