# Saudi PDPL Legal Text Analytics — Arabic NLP

[← Back to my portfolio](../README.md) · [Team repository](https://github.com/Layantt/Data-Science-Project)

## The project

Our team analyzed **43 articles from Saudi Arabia's Personal Data Protection Law (PDPL)**. We combined web scraping, Arabic text cleaning, exploratory analysis, and experiments using **Gemini** to explore how prompting strategies affect legal-text understanding.

## My work

I worked on the data preparation, exploration, and language-model experiments. In particular, I:

- Scraped and cleaned legal text, addressing **duplicate entries, HTML artifacts, and Arabic encoding/normalization issues**.
- Examined **article length, term frequency, TF-IDF patterns, and structural differences** across the text.
- Compared language and terminology patterns to help guide the prompt design.
- Built and evaluated **zero-shot, one-shot, and few-shot Gemini prompts** for Arabic legal questions and responses.
- Compared and explained the results to the project team.

## What I tested

The prompting experiments were my favorite part. I wanted to see whether adding demonstrations actually helped Gemini answer questions based on the legal material, or whether a clearly structured zero-shot prompt worked better.

In our evaluation, **zero-shot performed best at 92.7%**, outperforming the one-shot and few-shot configurations we tested.

The project taught me how much **data preparation, wording, and evaluation design** matter when working with specialized Arabic-language content.

## Tools

Python · Pandas · Arabic text preprocessing · TF-IDF · EDA · Gemini · Prompt Engineering · Matplotlib

[View the team repository](https://github.com/Layantt/Data-Science-Project)

[← Back to more projects](../README.md#more-projects)
