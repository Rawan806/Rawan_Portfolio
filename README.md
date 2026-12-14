<div align="center">

# Rawan Alqahtani

**Data Science & AI · Applied Machine Learning · NLP · Computer Vision**

Information Technology graduate, King Saud University · Riyadh, Saudi Arabia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rawan-alqahtani-6901b02a7/)
[![GitHub](https://img.shields.io/badge/GitHub-Rawan806-181717?logo=github&logoColor=white)](https://github.com/Rawan806)
[![Email](https://img.shields.io/badge/Email-Contact-334155?logo=gmail&logoColor=white)](mailto:rawanalq88@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-View_PDF-0F766E)](assets/Rawan_Alqahtani_CV.pdf)

*I like taking a problem from a rough idea to a working system, then testing whether it actually does what I intended.*

[Featured work](#featured-work) · [More projects](#more-projects) · [Experience](#experience) · [Skills](#technical-skills) · [Resume](#resume)

</div>

---

## About me

I'm an **Information Technology graduate specializing in Data Science & AI**. I work across applied machine learning, NLP, computer vision, and backend development. What interests me most is the part where a model becomes useful: preparing real data, choosing the right approach, evaluating results, and connecting everything into an application or research workflow.

During my internship at **King Abdulaziz City for Science and Technology (KACST)**, I built **SafeBite**, an end-to-end bilingual food-label screening system combining OCR, ingredient rules, a fine-tuned language model, and FastAPI. I also worked on the **KACST–MIT Jibo robotics study**, where I independently developed and presented a vision feasibility demo on the physical robot and created behavioral research instruments and analyses.

My university projects gave me a different kind of depth: multimodal retrieval for **Wadi'ah**, distributed ML with **Apache Spark**, and NLP and classification experiments with careful model comparisons.

## Featured work

### 01 · SafeBite — Bilingual AI Food-Label Screening

**Applied NLP · Model Fine-tuning · OCR · FastAPI · Flutter**

I built SafeBite during my KACST internship to help children with celiac disease and their families understand packaged-food ingredients. The app combines barcode lookup and OCR with a **rule-first, fine-tuned mDeBERTa pipeline** and a **selective Gemini fallback**.

- Cleaned and audited **22,502 SFDA product records** and prepared **20,656 unique normalized ingredient texts**.
- Curated **583 reviewed examples** and fine-tuned mDeBERTa.
- Achieved **0.693 macro-F1** and **91.4% unsafe-class recall** on the **88-example held-out pilot test**.
- Connected the screening flow to the mobile app through a **FastAPI backend**, returning **Safe, Unsafe, or Needs Verification** with product alternatives when relevant.

[Read my SafeBite case study](projects/safebite.md) · [Code](https://github.com/Rawan806/safebite)

### 02 · Wadi'ah — Multimodal Lost & Found

**Computer Vision · Multilingual Embeddings · Flutter/Firebase · Human-in-the-loop AI**

I led much of the development of Wadi'ah, a bilingual lost-and-found application designed for **Al-Masjid Al-Haram**. It retrieves the **Top 5 image or text matches**, then lets staff verify ownership before handing over an item.

- Built image-based retrieval using **MobileNetV3Small / TensorFlow Lite** and cosine similarity.
- Implemented Arabic/English text matching with **multilingual MiniLM embeddings**.
- Integrated dynamic indexing, staff rematching, report tracking, and ownership-verification workflows.
- Tested the model workflow with **8 cases** and the application with **20 usability participants**; average task completion was around **3 minutes** with matching responses under **30 seconds** in the reported tests.

<p align="center">
  <img src="assets/wadiah-ui-showcase.png" alt="Wadi'ah mobile application screens" width="95%">
</p>

[Read my Wadi'ah case study](projects/wadiah.md) · [Code](https://github.com/Rawan806/2025_GP_18)

### 03 · Jibo — Vision Feasibility & Human–Robot Interaction | KACST–MIT

**Robot Perception · Computer Vision · Experimental Design · Behavioral Analysis**

This was one of the most interesting parts of my internship because I got to work on **both the robotics and research sides of the same problem**.

I **built, tested, and presented a vision feasibility demo on the actual Jibo robot entirely on my own**. I investigated its live perception services, measured roughly **12–13 FPS**, tested person tracking across positions and a **two-person position swap**, and designed a group-awareness approach for a classroom with multiple robots.

I also **independently authored the study's behavioral observation and coding materials**: structured session protocols, **six group-level indicators**, **three self-awareness codes**, scoring rubrics, video/Wizard-of-Oz log alignment, and cross-session analysis of a pilot and two experimental sessions.

I presented my vision demo to the lead researcher and MIT collaborators. They were enthusiastic about the work and asked me to investigate additional directions; my internship ended before that next phase.

[Read my Jibo vision & HRI case study](projects/jibo-sel.md)

## More projects

| Project | What I did | Details |
| --- | --- | --- |
| **RUH Flights Big Data Analytics** | Built the **Spark ML** stage for **153,308 flight records**; Random Forest **F1 0.9241**, **ROC-AUC 0.9578** | [Case study](projects/kkia-big-data.md) · [Code](https://github.com/Rawan806/KKIA_BigData-Group4) |
| **Emotion-Aware Humor Classification** | Compared text-only and weak-emotion features on **200K samples**; best Linear SVM **94.95% accuracy and macro-F1** | [Case study](projects/emotion-humor.md) |
| **Saudi PDPL Legal Text Analytics** | Analyzed **43 articles** and compared Gemini prompting strategies; zero-shot achieved **92.7%** in the project evaluation | [Case study](projects/pdpl-legal-text-analytics.md) · [Code](https://github.com/Layantt/Data-Science-Project) |
| **Early Cardiovascular Disease Classification** | Engineered features on **~70K records**, compared three algorithms, and tuned Random Forest to **0.8015 ROC-AUC** | [Case study](projects/cardiovascular-risk.md) · [Code](https://github.com/Rawan806/ML-early-risk-prediction) |

## Experience

**AI & Software Development Intern — King Abdulaziz City for Science and Technology (KACST)**  
*June–November 2026*

My work covered three very different kinds of problems:

- **Applied AI development:** Owned SafeBite end to end, including the Flutter application, SFDA data preparation, OCR, model fine-tuning, inference routing, and FastAPI integration.
- **Robotics and research:** Independently developed a Jibo vision feasibility demo and created behavioral observation and analysis materials for the KACST–MIT HRI study. I also worked with the team on robot interaction workflows involving ROSbridge/MCP and Wizard-of-Oz tools.
- **Dataset quality:** Annotated and quality-checked **200+ satellite images** with the AI team, resolving ambiguous labels and aligning annotations with the dataset guidelines.

## Technical skills

| Area | Tools and methods |
| --- | --- |
| **Machine learning & AI** | scikit-learn · TensorFlow / TensorFlow Lite · mDeBERTa fine-tuning · NLP · computer vision · embeddings and retrieval · OCR · LLM/VLM workflows · evaluation |
| **Programming & data** | Python · SQL (Oracle, MySQL) · Scala · Java · Pandas · NumPy · Apache Spark / Spark SQL |
| **Data analysis** | Data cleaning and validation · EDA · feature engineering · annotation · visualization · Excel · Power BI |
| **Engineering** | FastAPI · Flask · REST APIs · Flutter · Firebase · Git/GitHub · Jupyter · Google Colab · Linux (Ubuntu) |

## Professional development

- **Cloud Machine Learning Engineering & MLOps** — Duke University, October 2026
- **Machine Learning in Production** — DeepLearning.AI *(in progress)*
- **Data-Driven Strategic Insights with AI** — SDAIA ICAN, Microsoft Fabric workshop, March 2026

## Resume

[**View my current CV (PDF)**](assets/Rawan_Alqahtani_CV.pdf)

## Contact

[LinkedIn](https://www.linkedin.com/in/rawan-alqahtani-6901b02a7/) · [GitHub](https://github.com/Rawan806) · [Email](mailto:rawanalq88@gmail.com)
