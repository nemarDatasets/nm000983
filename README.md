[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000983-blue)](https://doi.org/10.82901/nemar.nm000983)

# A potential biomarker of brain activity in ASD: a pilot fNIRS study in female preschoolers

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the block-averaged haemodynamic response of one child for one stimulus condition (Homer HRF text export).

The Zenodo record (doi:10.5281/zenodo.7558642) does not describe the signal processing. Its files (`PRA_DATASET/F<n>.txt`) have the same HRF-export structure as the same group's earlier record zenodo:5101912, which describes its files as "artifact-free visually-evoked transients HDF data, exported from Homer 3 (https://github.com/BUNPC/Homer3) in '.txt' format". The processing is described in the associated paper (doi:10.3390/brainsci13060951).

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 25 participants, 50 files. Task labels (files): nirs (50).
- Each file is one averaged response of 22.02 s sampled at 10.2041 Hz: HbO, HbR and HbT concentration changes per source-detector channel (channels.tsv labels the unit M, mol/L; the source export does not state a unit and values are of order 1e-6).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://zenodo.org/record/7558642 (doi:10.5281/zenodo.7558642), licence CC-BY-4.0.
- Record creators: Mazziotti, Raffaele; Scaffei, Elena; Conti, Eugenia; Tancredi, Roberta; Stoccoro, Andrea; Costanzo, Valeria; Calderoni, Sara; Carmassi, Claudia; Baroncelli, Laura; Battini, Roberta.
- Associated paper(s): https://doi.org/10.3390/brainsci13060951

## Ethics
The experimental procedures were authorized by the Regional Pediatrics Ethics Board (Comitato Etico Pediatrico Regionale-Azienda Ospedaliero-Universitaria Meyer-Firenze, Italy; authorization number 119/2021 (13 April 2021), and were performed according to the declaration of Helsinki. Institutional Review Board Statement The STUDY was conducted in accordance with the Declaration of Helsinki, and was approved by the Institutional Review Board (or Ethics Committee) of the Regional Pediatrics Ethics Board (Comitato Etico Pediatrico Regionale-Azienda Ospedaliero-Universitaria Meyer-Firenze, Italy); authorization number 119/2021 (13 April 2021). (europepmc:PMC10296408 (title-matched doi:10.3390/brainsci13060951))
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. HbT is in a second data block of the same file (`/nirs/data2`) with the same time vector, because MNE-Python has no channel type for it and reads `/nirs/data1` only. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 50 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
