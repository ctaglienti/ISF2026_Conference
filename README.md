# ISF 2026 — Detecting and Disrupting AI-Enabled Threats

**Texas Information Security Forum (ISF) 2026 · May 20–21, Austin TX**
**Session: Detecting and Disrupting AI-Enabled Threats**
**Presenter: Carmen Taglienti · Northeastern University MASI Program**

---

## Overview

This repository contains all materials from the ISF 2026 session covering three categories of AI-enabled cyber threats facing Texas state and local government agencies — and how to detect them using only open-source, zero-cost tools.

All notebooks run on **Google Colab** with no local installation required.

---

## Repository Contents

### Presentation

| File | Description |
|------|-------------|
| `ISF2026_AI_Threats_Taglienti.pptx` | Full slide deck for the ISF 2026 session |

---

### Jupyter Notebooks

Each topic has two versions: a **DEMO** notebook (pre-run with outputs, for presenter use) and a **WORKSHEET** notebook (clean cells for hands-on participant exercises).

#### NB1 — AI Phishing Detection: Linguistic Marker Analysis

| File | Description |
|------|-------------|
| `NB1_AI_Phishing_Detection_DEMO.ipynb` | Demo version with pre-run outputs |
| `NB1_AI_Phishing_Detection_WORKSHEET.ipynb` | Blank worksheet for participants |

**What it covers:**

Generative AI changes the statistical fingerprint of phishing emails in measurable ways. This notebook demonstrates a vendor-neutral, open-source framework for detecting those signatures:

- **Burstiness analysis** — Human writing has variable sentence lengths; LLM output is unnaturally uniform. Coefficient of variation (CV) of sentence lengths is a primary detection signal.
- **Type-Token Ratio (TTR)** — LLMs repeat key terms for clarity, producing lower lexical diversity than human writing.
- **Readability scoring** — AI phishing is grammatically flawless; Flesch-Kincaid scores are consistently higher than pre-2020 mass-phishing emails.
- **Urgency & authority density** — Keyword density of time-pressure terms and government authority markers is measurably elevated in AI-crafted phishing.
- **Named entity (OSINT) injection detection** — AI models inject real agency names, legislation numbers, and executive titles. spaCy NER detects anomalously high named entity density.
- **Composite risk scorer** — A 0–100 risk score combining all features, with a live interactive widget for pasting and scoring arbitrary emails.
- **4-way email classification** — AI-authored vs. human-authored × phishing vs. legitimate, plotted on a 2D decision space.

**Libraries:** `nltk`, `spaCy`, `textstat`, `scikit-learn`, `matplotlib`, `pandas`

---

#### NB2 — Voice Spoofing & Audio Impersonation Analysis

| File | Description |
|------|-------------|
| `NB2_Voice_Spoofing_DEMO.ipynb` | Demo version with pre-run outputs |
| `NB2_Voice_Spoofing_WORKSHEET.ipynb` | Blank worksheet for participants |

**What it covers:**

AI voice cloning requires only seconds of source audio and produces output that bypasses casual human detection. This notebook demonstrates the acoustic fingerprints that distinguish synthetic from genuine human speech:

- **Pitch regularity (F0 CV)** — Human F0 has natural jitter and prosodic drift; TTS models produce unnaturally low pitch variance.
- **Spectral flatness** — TTS audio has an over-smooth frequency spectrum in voiced regions; real speech is irregular.
- **MFCC & delta-MFCC variance** — Mel-frequency cepstral coefficients show less temporal variation in synthetic audio — a detectable artifact.
- **Amplitude envelope regularity** — Human speech has breath-group pauses and shimmer; TTS outputs are suspiciously uniform.
- **Noise floor analysis** — TTS output is studio-clean; real recordings have a non-zero noise floor.
- **Composite voice risk scorer** — 0–100 score combining all acoustic features.
- **Live audio upload analyzer** — Upload any `.wav` or `.mp3` file for immediate forensic scoring.
- **Liveness challenge protocol** — Behavioral defenses (callback procedures, spontaneous challenges, shared passphrases) that require no technology.

**Libraries:** `librosa`, `scipy`, `numpy`, `matplotlib`, `soundfile`

---

#### NB3 — Image & PDF Forensics: Metadata & Manipulation Detection

| File | Description |
|------|-------------|
| `NB3_Image_PDF_Forensics_DEMO.ipynb` | Demo version with pre-run outputs |
| `NB3_Image_PDF_Forensics_WORKSHEET.ipynb` | Blank worksheet for participants |

**What it covers:**

AI-enabled social engineering relies on fabricated documents, stolen images, and spoofed domains. This notebook demonstrates how to detect manipulation at zero cost:

- **EXIF metadata analysis** — Extracts and red-flags: AI generator software names in the Software field, missing camera Make, unusual creation timestamps (2–5am), and low image noise floor characteristic of AI-generated images.
- **Error-Level Analysis (ELA)** — Re-saves images at known JPEG quality and computes the difference; composited/tampered regions show as bright hot-spots because they have different prior compression history.
- **PDF metadata forensics** — Flags suspicious PDF producers (Ghostscript, Cairo, ReportLab), missing Author fields, creation-to-modification time gaps, and systematically stripped metadata — all indicators of forged documents.
- **Domain verification & WHOIS scoring** — Structural analysis of URLs against Texas official domain patterns (`.texas.gov`, `.state.tx.us`), lookalike detection, and domain age scoring (domains < 180 days old are the strongest single red flag).
- **Unified risk dashboard** — Combined risk scores across image, PDF, and domain analysis for a single artifact.

**Libraries:** `Pillow`, `piexif`, `PyPDF2`, `python-whois`, `numpy`, `matplotlib`

---

### Incident Response Playbooks

Standalone HTML files — open in any browser, print to PDF for field use.

| File | Description |
|------|-------------|
| `PLAYBOOK1_AI_Phishing_Response.html` | Step-by-step IR workflow for AI-generated phishing incidents |
| `PLAYBOOK2_Voice_Impersonation_Response.html` | IR workflow for voice cloning / vishing incidents |
| `PLAYBOOK3_Deepfake_Executive_Impersonation.html` | IR workflow for deepfake executive impersonation incidents |

Each playbook includes: detection triggers, immediate containment steps, evidence preservation, escalation paths to the Texas Cyber Command (TxCC), and staff communication templates.

---

## Running the Notebooks

All notebooks are designed for **Google Colab** — no local setup required.

1. Open [colab.research.google.com](https://colab.research.google.com)
2. File → Open notebook → GitHub tab → paste this repo URL
3. Select the notebook you want to run
4. Runtime → Run all

Each notebook installs its own dependencies in Cell 1 (~60 seconds on a fresh Colab runtime).

---

## Texas Agency Context

All techniques in this session are:
- **Zero-cost** — every library is open-source; no commercial vendor required
- **Colab-compatible** — runnable by any agency with a Google account and a browser
- **TRAIGA-aligned** — compatible with Texas Risk and Authorization Management Program audit requirements
- **TxCC-integrated** — escalation paths reference Texas Cyber Command reporting procedures

---

## Contact

**Carmen Taglienti**
Northeastern University · Master of Science in Analytics and Information (MASI)
carminetag@gmail.com

*Session: "Detecting and Disrupting AI-Enabled Threats" · Texas ISF 2026 · Austin TX*
