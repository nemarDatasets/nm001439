[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001439-blue)](https://doi.org/10.82901/nemar.nm001439)

# Plug and play stability for intracortical brain-computer interfaces: A one-year demonstration of seamless brain-to-text communication

## What This Dataset Is

This BIDS `ieeg` derivative dataset contains preprocessed 20 ms (`50 Hz`) intracortical neural features from participant `sub-T5` (BrainGate2).

## Source & License

- **Dryad Upstream**: `10.5061/dryad.hqbzkh1p6` (Version `4`, https://datadryad.org/dataset/doi:10.5061/dryad.hqbzkh1p6) — **License: `CC0-1.0`**
- **Companion Paper**: Fan et al. (2023), *NeurIPS 36*, `doi:10.52202/075280-1831` (https://arxiv.org/abs/2311.03611)

## Converted vs. Omitted Files

- **Converted**: All `31` session `.mat` files (`seed_model_training_data/mat`, `online_evaluation_data/recalibration/mat`, `online_evaluation_data/no_recalibration/mat`) for participant `sub-T5` exported as `50 Hz` `IEEE_FLOAT_32` BrainVision `ieeg` (`192` channels `UTAH001`-`UTAH192`, `1315` sentence trials, **`15.4950` hours**) with sentence cues and decoded outputs in `*_events.tsv`.
- **Omitted**: TensorFlow checkpoints (`pretrained_seed_model/`), `.tfrecords`, and the `9.9 GB` n-gram WFST language model (`language_model/TLG.fst`) and original `.zip`/`.mat` containers were omitted.

## Ethics

> This study includes data from clinical trial participant T5, who is part of the BrainGate2 pilot clinical trial. This study was conducted under an FDA investigational device exemption, with institutional review board approval (see details in Supplement).
