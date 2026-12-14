# SafeBite — Bilingual AI Food-Label Screening

[← Back to my portfolio](../README.md) · [Source repository](https://github.com/Rawan806/safebite)

**My role:** End-to-end development during my KACST internship  
**Stack:** Flutter · Firebase · FastAPI · Python · mDeBERTa · Gemini · Google Cloud Vision OCR · ML Kit

## Why I built it

SafeBite started with a practical problem: **a child with celiac disease may need to understand a packaged-food label without a parent beside them**. I wanted the app to make ingredient information easier to access and understandable in both Arabic and English.

The user scans a **barcode** or takes a **photo of the ingredient label**. SafeBite checks the available evidence, runs the screening pipeline, and returns **Safe**, **Unsafe**, or **Needs Verification**, with product alternatives where applicable.

I developed the mobile application, data workflow, model pipeline, backend, and integration.

## From product data to a working pipeline

### 1. Cleaning and preparing SFDA data

I processed **22,502 SFDA product records**, standardized ingredients, checked duplicate and invalid entries, and validated GTINs. That work produced **20,656 unique normalized ingredient texts** I could use as training candidates.

The data needed more than a quick cleanup. Arabic and mixed-language ingredient descriptions, repeated records, and inconsistent identifiers affected both product lookup and model inputs.

### 2. Building the ingredient-screening workflow

I connected **ML Kit barcode scanning**, SFDA lookup, and **Google Cloud Vision OCR** to a decision pipeline. I built deterministic rules for explicit gluten-related ingredients and used a model/LLM layer for the cases where the text required additional interpretation.

The most important design decision was **rules first, model second, fallback when needed**:

```text
Barcode scan / label photo
           ↓
 SFDA lookup / OCR extraction
           ↓
 Ingredient text + quality checks
           ↓
 Deterministic gluten rules
           ↓
     Fine-tuned mDeBERTa
           ↓
 Confident result? ── No ──→ Gemini / Needs Verification
           │
          Yes
           ↓
 Safe / Unsafe / Needs Verification
           ↓
  Product alternatives (when relevant)
```

If OCR returns unusable text, the app does not invent an answer. I made **Needs Verification** a real outcome in the product rather than a hidden error state.

### 3. Fine-tuning mDeBERTa

I started by comparing multilingual classifiers on **80 manually labeled cases**. Those experiments helped me identify where a straightforward model could struggle, especially with ambiguous labels and warning statements.

I then curated and reviewed a **583-case pilot dataset**, corrected labeling and input issues, and fine-tuned **mDeBERTa** on ingredient descriptions with warning/allergen context.

| Evaluation | Result |
| --- | ---: |
| SFDA product records audited | **22,502** |
| Unique ingredient texts | **20,656** |
| Curated pilot cases | **583** |
| Train / validation / held-out test | **408 / 87 / 88** |
| Held-out test accuracy | **71.6%** |
| Macro-F1 | **0.693** |
| Unsafe-class recall | **91.4%** |

I paid particular attention to **unsafe-class recall** because missing an unsafe ingredient matters in this use case. The same evaluation also showed me where the model still struggled—especially with safe-class examples—which strengthened my decision to keep explicit rules and uncertainty handling in the pipeline.

### 4. Integrating the whole application

I connected the local model and fallback logic through a **FastAPI backend**, with structured responses for product lookup, ingredient decisions, uncertainty handling, and safer-alternative suggestions. On the mobile side, I built bilingual child/parent workflows using **Flutter and Firebase**.

The interesting part wasn't any single model. It was getting **data cleaning, OCR, classification, decision rules, APIs, and the interface** to behave as one workflow.

## What I'd improve next

I'd expand the ambiguous and noisy-label examples, calibrate confidence thresholds with more data, and run more real-package tests across Arabic, English, and mixed-language labels. These were the next engineering priorities after getting the hybrid backend working.

## Tools

**Mobile:** Flutter · Dart · Firebase Auth/Firestore · ML Kit  
**Backend:** Python · FastAPI · REST APIs  
**AI/OCR:** mDeBERTa · Gemini · Google Cloud Vision OCR  
**Data:** SFDA product data · Pandas · GTIN validation · Open Food Facts references

[← Back to featured work](../README.md#featured-work)
