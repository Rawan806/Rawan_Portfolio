# Wadi'ah — Multimodal AI-Assisted Lost & Found

[← Back to my portfolio](../README.md) · [Project repository](https://github.com/Rawan806/2025_GP_18)

**Graduation project · September 2025–May 2026**  
**Stack:** Flutter · Firebase · FastAPI · TensorFlow Lite · MobileNetV3Small · multilingual MiniLM

## The idea

Wadi'ah is a bilingual mobile lost-and-found system designed for **Al-Masjid Al-Haram**. The problem we wanted to solve was bigger than filling out lost-item forms: with many reports and limited descriptions, how can staff find the most promising matches quickly while still verifying ownership properly?

We built a workflow for visitors to report lost items, staff to register found items, and AI to suggest the **Top 5 matching candidates**. Staff review the results, ask for ownership evidence, and approve the handover.

## What I built

I led much of the end-to-end development within our university team, including the main **Flutter/Firebase screens**, visitor and staff workflows, the **multimodal matching pipeline**, dynamic indexing, and testing/refinement.

My work covered:

- Lost-item reporting, found-item registration, report tracking, and staff review flows.
- Image and multilingual text similarity search, with **Top-5 candidate ranking**.
- Dynamic indexing of new items and staff-initiated **rematching**.
- Firebase data and image integration, AI search integration, ownership verification, and **PIN-based handover**.
- Functional testing, debugging, and user-experience improvements.

The project was collaborative; a teammate handled the **SMS integration**.

## How the AI matching works

### Image retrieval

I used **MobileNetV3Small through TensorFlow Lite** to create image embeddings. The system compares vectors using **cosine similarity** and ranks the closest found items for staff review.

### Arabic/English text retrieval

A lost-item report may not include a photo. For those cases I combined attributes such as **item type, color, brand, location, and description**, then encoded the text with **paraphrase-multilingual-MiniLM-L12-v2** through SentenceTransformers.

This gives the system another way to retrieve candidate items even when two people describe the same object differently.

### Dynamic indexing

I designed the retrieval flow so that new found items can be added to the index without regenerating the entire collection. Staff can request updated matches when new reports or information become available.

## Human verification is part of the design

Similarity is useful for finding candidates, but it doesn't prove ownership. I built the matching experience around **staff decisions**: compare the item details, review evidence, accept or reject suggestions, and use a secure PIN for final handover.

## Testing and results

I tested the model workflow with **8 test cases** and supported the application evaluation through a **20-participant usability study**.

| Test | Result |
| --- | --- |
| Model workflow cases | **8** |
| Usability participants | **20** |
| Average task completion | **~3 minutes** |
| Matching response time | **Under 30 seconds** |

The tests helped us evaluate the complete reporting-and-matching workflow, not just a standalone embedding model.

## System architecture

- **Flutter/Dart:** bilingual visitor and staff interfaces.
- **Firebase Authentication:** account and role access.
- **Cloud Firestore / Storage:** reports, match metadata, and item images.
- **FastAPI / Python:** embedding search and indexing services.
- **TFLite / SentenceTransformers:** visual and multilingual text embeddings.

## Selected screens

![Wadi'ah visitor and staff screens](../assets/wadiah-ui-showcase.png)

[View the project repository](https://github.com/Rawan806/2025_GP_18)

[← Back to featured work](../README.md#featured-work)
