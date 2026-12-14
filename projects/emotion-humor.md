# Emotion-Aware Humor Classification — NLP Experiment

[← Back to my portfolio](../README.md)

## The question

**Can weak emotion labels improve humor classification beyond text features alone?**

That was the question I explored in this NLP project. I worked on the **downstream modeling and evaluation** using a balanced dataset of **200,000 examples**: 100K humor and 100K non-humor samples.

## My experiments

I compared two input setups:

1. **Text-only:** TF-IDF text features.
2. **Text + emotion:** TF-IDF combined with one-hot encoded weak-emotion features.

I trained and evaluated **Logistic Regression**, **Multinomial Naive Bayes**, and **Linear SVM** under both configurations.

| Experimental setup | Size |
| --- | ---: |
| Training set | **160,000** |
| Test set | **40,000** |

I used **accuracy, macro-F1, classification reports, and confusion matrices** to compare the results and understand whether emotion features made a real difference.

## What worked best

| Metric | Best result |
| --- | --- |
| Model | **Linear SVM + TF-IDF + weak-emotion features** |
| Accuracy | **94.95%** |
| Macro-F1 | **94.95%** |

The most interesting result was the improvement in the Linear SVM experiment—from roughly **92.85% with text-only features to 94.95% with emotion features**. It gave me a useful example of how auxiliary features can improve a strong baseline, even when the labels come from a weak-labeling approach.

## What I took from it

I liked that this was an **ablation-style comparison**, not just a race to find the classifier with the highest score. By holding the model family constant and changing the features, I could study whether the added signal was worth using.

## Tools

Python · scikit-learn · TF-IDF · Linear SVM · Logistic Regression · Multinomial Naive Bayes · Pandas · Jupyter

*The source repository is private.*

[← Back to more projects](../README.md#more-projects)
