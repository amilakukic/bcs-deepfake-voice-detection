# Deepfake Voice Detection for Bosnian, Croatian and Serbian

Course project for **Methods and Applications of Artificial Intelligence**
Faculty of Electrical Engineering, University of Sarajevo, 2026

**Team:** Amila Kukić, Una Hodžić, Mika Bjelobrk, Dževad Madžak

> Projekat iz predmeta Metode i primjena vještačke inteligencije. Notebookovi i dokumentacija projekta su na bosanskom jeziku.

---

## Overview

Speech synthesis and voice cloning can now produce convincing fake speech from a few seconds of
a real recording, and such fakes are already used for fraud and impersonation. Existing detectors
and public datasets (e.g. ASVspoof 2019) are almost exclusively English, and to our knowledge there
is no dedicated dataset or systematic evaluation for **Bosnian, Croatian and Serbian (BCS)**.

In this project we:

- **build a BCS dataset** of real speech from two public corpora and fake speech of the same texts
  generated with three TTS systems,
- **compare three detectors** of increasing complexity: a CNN baseline, AASIST and XLS-R,
- run **12 experiments × 3 models × 3 seeds** to answer four research questions,
- test **robustness** to noise, compression and a telephone channel, and check for
  **shortcut learning** (recording duration, speech rate, MP3 artifacts).

### Research questions

| | Question |
|---|---|
| **RQ1** | How much does the performance of detectors trained on English drop on BCS speech? |
| **RQ2** | Is the drop caused more by the change of language or by unseen speech generators? |
| **RQ3** | How much BCS data is needed for a substantial improvement? |
| **RQ4** | How robust are the detectors to noise, compression and a telephone channel? |

---

## Key results

All numbers are **equal error rates (EER, %)** on the BCS test set, mean ± standard deviation over
3 seeds (lower is better; 0 % = perfect, 50 % = chance).

| Experiment | Train | Test | CNN | AASIST | XLS-R |
|---|---|---|---:|---:|---:|
| `en_en` | EN | EN | 21.89 ± 0.16 | 23.19 ± 0.00 | **3.73 ± 0.08** |
| `en_bcs` | EN | BCS | 43.76 ± 2.10 | 65.34 ± 0.00 | **37.45 ± 0.43** |
| `en_plus_bcs_5` | EN + 5 % BCS | BCS | 7.92 ± 1.62 | 7.30 ± 0.52 | **1.23 ± 0.18** |
| `en_plus_bcs_10` | EN + 10 % BCS | BCS | 3.85 ± 1.07 | 4.61 ± 0.78 | **0.14 ± 0.05** |
| `en_plus_bcs_25` | EN + 25 % BCS | BCS | 1.21 ± 0.19 | 2.07 ± 0.45 | **0.01 ± 0.01** |
| `bcs_bcs` | BCS | BCS | 0.14 ± 0.13 | 0.10 ± 0.03 | **0.00 ± 0.00** |
| `bcs_unseen_edge_tts` | BCS without Edge TTS | real + Edge TTS | 7.19 ± 0.83 | 17.62 ± 3.29 | **3.19 ± 1.02** |
| `bcs_unseen_gtts` | BCS without gTTS | real + gTTS | 1.63 ± 1.40 | 2.34 ± 0.72 | **0.03 ± 0.03** |
| `bcs_unseen_piper` | BCS without Piper | real + Piper | 3.49 ± 0.57 | 19.19 ± 5.27 | **1.60 ± 0.62** |
| `bcs_unseen_bs` | BCS without Bosnian | Bosnian | 1.14 ± 0.87 | 6.10 ± 1.33 | **0.23 ± 0.40** |
| `bcs_unseen_hr` | BCS without Croatian | Croatian | 0.10 ± 0.17 | 0.12 ± 0.21 | **0.00 ± 0.00** |
| `bcs_unseen_sr` | BCS without Serbian | Serbian | 0.21 ± 0.14 | 0.18 ± 0.11 | **0.00 ± 0.00** |

AASIST in `en_en` and `en_bcs` is the authors' pretrained model evaluated without training, so all
three seeds give the same result.

### Main findings

- **RQ1 – English-only detectors do not transfer to BCS.** EER rises to 37–65 %. AASIST even ranks
  real BCS recordings as more likely fake than the fakes (AUC 0.29).
- **RQ2 – Unseen generators matter much more than an unseen language.** Leaving a generator out of
  training raises EER up to 3.2 % (XLS-R) and 19.2 % (AASIST); leaving Croatian or Serbian out keeps
  it below 0.25 %. Bosnian is the hardest language (up to 6.1 %), likely because it has the least
  data and comes from a single read-speech corpus.
- **RQ3 – A little BCS data goes a long way.** Adding only 5 % of the BCS training set
  (548 recordings) lowers EER below 8 % for all models; XLS-R with 25 % matches the model trained on
  all BCS data.
- **RQ4 – Noise is the main weakness.** Compression and the telephone channel barely change the
  results, while white noise at 5 dB SNR raises EER to 32.5 % (CNN) and 20.4 % (AASIST).
  XLS-R stays at 2.5 %.
- **XLS-R is the best model in all 12 experiments**, even though it is used only as a frozen feature
  extractor.

### Robustness (`bcs_bcs` models, EER %)

| Condition | CNN | AASIST | XLS-R |
|---|---:|---:|---:|
| clean | 0.14 | 0.10 | 0.00 |
| white noise, SNR 20 dB | 13.80 | 5.89 | 0.33 |
| white noise, SNR 10 dB | 23.90 | 19.95 | 0.97 |
| white noise, SNR 5 dB | 32.46 | 20.42 | 2.46 |
| MP3, 64 kbit/s | 0.20 | 0.33 | 0.00 |
| MP3, 32 kbit/s | 0.41 | 0.34 | 0.01 |
| Opus, 16 kbit/s | 0.34 | 0.23 | 0.00 |
| telephone (300–3400 Hz, 8 kHz, G.711 μ-law) | 0.39 | 1.95 | 0.00 |

### Shortcut checks

| Possible shortcut | Check | Result |
|---|---|---|
| Recording duration (generators speak at different speeds) | logistic regression on duration only | EER 41.7 %: weak cue, and all models see fixed 4 s clips |
| MP3 artifacts (Edge TTS and gTTS output MP3) | MP3-compress the *real* test recordings | EER stays below 0.5 %: the models do not rely on MP3 artifacts |
| Speech rate (not removed by fixed-length clips) | logistic regression on words per second only | EER 39.2 % overall, but 18.7 % for Piper: a possible partial shortcut, listed as a limitation |

---

## Dataset

### Real speech

| Corpus | Languages | Type | Recordings | License |
|---|---|---|---:|---|
| [ParlaSpeech-HR](https://huggingface.co/datasets/classla/ParlaSpeech-HR) / [ParlaSpeech-RS](https://huggingface.co/datasets/classla/ParlaSpeech-RS) | hr, sr | spontaneous parliamentary speech, 60 speakers × 15 recordings per language | 1,800 | CC BY-SA 4.0 |
| [FLEURS](https://huggingface.co/datasets/google/fleurs) | bs, hr, sr | read sentences, 900 per language (original split kept) | 2,700 | CC BY 4.0 |

Only recordings of 3–10 s with a known transcript are used. FLEURS is the only source of real
Bosnian speech we found.

### Fake speech

Each generator speaks the **same texts** as the real recordings, so real and fake differ only in how
they were produced, not in content.

| Generator | Description | Voices | Recordings |
|---|---|---|---:|
| [Edge TTS](https://github.com/rany2/edge-tts) | Microsoft neural voices | 2 per language | 3,720 |
| [gTTS](https://github.com/pndurette/gTTS) | Google Translate TTS | 1 per language | 3,720 |
| [Piper](https://github.com/rhasspy/piper) | local neural TTS (VITS) | 1 Serbian voice for all languages | 3,720 |

**Total BCS dataset:** 4,500 real (8.2 h) and 11,160 fake (23.3 h) recordings.
**English data:** a subset of [ASVspoof 2019 LA](https://zenodo.org/records/6906306) (9,149 recordings).

### Preprocessing and splits

- All recordings (real and fake, BCS and English) are processed identically: 16 kHz mono, leading and
  trailing silence removed, loudness normalized to −20 dBFS RMS.
- ParlaSpeech is split **by speaker** (70/10/20 %), so no speaker appears in more than one set.
  FLEURS keeps its original split. Every fake recording is in the same set as the real recording of
  the same text.
- All models receive fixed-length clips of about 4 s (longer recordings are cut, shorter ones are
  repeated), which removes recording duration as a cue.

| | Train (real / fake) | Validation (real / fake) | Test (real / fake) |
|---|---|---|---|
| BCS | 3,060 / 7,869 | 480 / 1,080 | 960 / 2,211 |
| English | 2,316 / 2,418 | 264 / 162 | 2,000 / 1,989 |

The full audio data is not included in this repository; the notebooks download and build it. A few short example clips are embedded in notebooks 01, 07 and 08.
---

## Models

| Model | Input | Parameters | How it is used |
|---|---|---:|---|
| **CNN** (baseline) | log-mel spectrogram, 80 × 401 | 97,763 | 4 convolutional blocks, trained from scratch |
| **AASIST** ([Jung et al., 2022](https://github.com/clovaai/aasist)) | raw waveform | 297,866 | official model pretrained on ASVspoof 2019 LA; evaluated without training for English-only experiments, fully fine-tuned for all others |
| **XLS-R** ([Babu et al., 2022](https://huggingface.co/facebook/wav2vec2-xls-r-300m)) | raw waveform | 300 M (frozen) | multilingual self-supervised model (128 languages, including bs, hr, sr) used as a frozen feature extractor; a small classifier learns a weighted combination of its 25 layers |

All models are trained with Adam, a class-weighted loss and early stopping on validation EER, each with
3 random seeds (0, 1, 2).
The test set is used only once, after training. Metrics: EER (primary), AUC, per-generator and
per-language EER, DET curves and confusion matrices.

---

## Repository structure

All notebooks are in [`implementacija/`](implementacija) and are meant to be run in order.

| Notebook | Description |
|---|---|
| [`01_data_bcs`](implementacija/01_data_bcs.ipynb) | builds the BCS dataset: downloads real speech, generates fake speech, preprocessing |
| [`02_asvspoof`](implementacija/02_asvspoof.ipynb) | prepares the English dataset (subset of ASVspoof 2019 LA) |
| [`03_podjela_dataseta`](implementacija/03_podjela_dataseta.ipynb) | speaker-disjoint train / validation / test split, leakage checks and definition of the 12 experiments |
| [`04_baseline`](implementacija/04_baseline.ipynb) | CNN baseline on log-mel spectrograms |
| [`05_aasist`](implementacija/05_aasist.ipynb) | AASIST: evaluation of the pretrained model and fine-tuning |
| [`06_xlsr`](implementacija/06_xlsr.ipynb) | XLS-R as a frozen feature extractor with a learned layer combination |
| [`07_robusnost`](implementacija/07_robusnost.ipynb) | robustness to noise, MP3, Opus and a telephone channel (no retraining) |
| [`08_analiza_rezultata`](implementacija/08_analiza_rezultata.ipynb) | all tables (CSV, LaTeX) and figures (PNG, PDF), error analysis, confusion matrices and shortcut checks |

---

## How to reproduce

1. Open the notebooks in **Google Colab** with a GPU runtime.
2. In each notebook, set `BASE` to a folder on your Google Drive. Data, features and results are
   stored there:
   ```
   BASE/
   ├── processed/        # BCS recordings and metadata
   ├── processed_en/     # English (ASVspoof) recordings and metadata
   ├── splits/           # splits.csv, experiments.json
   ├── features/         # log-mel spectrograms, waveforms, XLS-R features
   └── results/          # per-model results, robustness, tables and figures
   ```
3. Run the notebooks in order from `01` to `08`. The first cell of each notebook mounts Google
   Drive and installs the packages it needs. Long-running steps skip work that is already saved, so a
   notebook can be restarted after a Colab disconnect.

---

## Limitations

- Only three TTS generators; no voice cloning of specific people and no commercial state-of-the-art systems.
- Real Bosnian speech comes from a single read-speech corpus without speaker labels.
- Bosnian, Croatian and Serbian are closely related, so the unseen-language experiments test only a mild language shift.
- English and BCS real speech differ in recording conditions (studio VCTK vs. parliament and read speech), so in `en_bcs` the effect of language cannot be fully separated from recording conditions.
- Models were trained without data augmentation, which likely explains the sensitivity to noise.
- Speech rate differs between generators and is not removed by fixed-length clips.
- XLS-R was used frozen because of limited compute (a single GPU in Google Colab).

## Ethics

All corpora are publicly available under open licenses (ParlaSpeech: CC BY-SA 4.0, FLEURS: CC BY 4.0, ASVspoof 2019: Open Data Commons Attribution) and are used in accordance with them. The BCS fake speech was generated only with stock synthetic voices, without cloning the voice of any real person, and repeats the text of publicly available recordings. The goal of the project is detecting fake speech, not producing it.

## References

- X. Wang et al., *ASVspoof 2019: A large-scale public database of synthesized, converted and replayed speech*, Computer Speech & Language, 2020.
- J. Jung et al., *AASIST: Audio Anti-Spoofing using Integrated Spectro-Temporal Graph Attention Networks*, ICASSP 2022.
- A. Babu et al., *XLS-R: Self-supervised Cross-lingual Speech Representation Learning at Scale*, Interspeech 2022.
- N. M. Müller et al., *Does Audio Deepfake Detection Generalize?*, Interspeech 2022.
- N. M. Müller et al., *MLAAD: The Multi-Language Audio Anti-Spoofing Dataset*, arXiv:2401.09512.
- N. Ljubešić et al., *ParlaSpeech-HR – a Freely Available ASR Dataset for Croatian Bootstrapped from the ParlaMint Corpus*, ParlaCLARIN III, 2022.
- A. Conneau et al., *FLEURS: Few-shot Learning Evaluation of Universal Representations of Speech*, IEEE SLT 2022.
