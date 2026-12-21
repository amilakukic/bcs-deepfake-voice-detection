# Deepfake Voice Detection for Bosnian, Croatian and Serbian

Course project for **Methods and Applications of Artificial Intelligence**,
Faculty of Electrical Engineering, University of Sarajevo.

**Team:** Amila Kukić, Una Hodžić, Mika Bjelobrk, Dževad Madžak

## About

Most existing deepfake speech detectors and datasets are in English.
This project studies how well such detectors work on Bosnian, Croatian and Serbian (BCS),
and how they can be improved with a small amount of BCS data.

We:
- build a BCS dataset of real and AI-generated (fake) speech,
- compare three models: a CNN baseline, AASIST and XLS-R,
- evaluate generalization to an unseen language and unseen speech generators,
- test robustness to noise, compression (MP3, Opus) and a telephone channel.

## Dataset

**Real speech**
- [ParlaSpeech-HR](https://huggingface.co/datasets/classla/ParlaSpeech-HR) and
  [ParlaSpeech-RS](https://huggingface.co/datasets/classla/ParlaSpeech-RS) – parliamentary speech (CC BY-SA 4.0)
- [FLEURS](https://huggingface.co/datasets/google/fleurs) – read speech in bs, hr and sr (CC BY 4.0)

**Fake speech** – the same texts synthesized with three TTS systems:
[Edge TTS](https://github.com/rany2/edge-tts), [gTTS](https://github.com/pndurette/gTTS) and
[Piper](https://github.com/rhasspy/piper).

**English data** – a subset of [ASVspoof 2019 LA](https://zenodo.org/records/6906306).

The audio data itself is not included in this repository.

## Structure

## Structure

| File | Description |
|---|---|
| `01_data_bcs` | builds the BCS dataset (real + fake speech, preprocessing) |
| `02_asvspoof` | prepares the English dataset (subset of ASVspoof 2019 LA) |
| `03_podjela_dataseta` | splits the data into train, validation and test sets (speaker-disjoint, no leakage) and defines the experiments |
| `04_baseline` | baseline model: a small CNN on log-mel spectrograms, trained and evaluated on all experiments (EER, AUC) |
| `05_aasist` | AASIST: pretrained model evaluated without training on English data, and fine-tuned on BCS experiments |
| `06_xlsr` | XLS-R (`wav2vec2-xls-r-300m`) as a frozen feature extractor: a small classifier on a learned combination of its 25 layers, trained and evaluated on all experiments (EER, AUC), with a comparison of all three models and a plot of the layer weights |
| `07_robusnost` | robustness to degraded audio: the trained CNN, AASIST and XLS-R models (no retraining) are evaluated on BCS test recordings degraded with white noise (SNR 20, 10 and 5 dB), MP3 (64 and 32 kbit/s), Opus (16 kbit/s) and a telephone channel (300–3400 Hz, 8 kHz, G.711 μ-law); EER and AUC per condition, experiment and generator, with a check whether the models use MP3 artifacts as a shortcut |
| `08_analiza_rezultata` | results analysis: combines the results of all models and experiments into tables (CSV and LaTeX) and figures (PNG and PDF) for each research question (transfer from English, unseen generators and languages, amount of BCS data, robustness), plus score distributions, DET curves, XLS-R layer weights, error analysis, confusion matrices, and control experiments showing that recording duration or speech rate alone does not reliably separate real from fake speech |

More files will be added as the project progresses.

## How to run

The code is written for **Google Colab**. Data and results are stored on Google Drive.
