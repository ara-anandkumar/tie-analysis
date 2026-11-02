# 10-26-2026: Meeting w/ Carli Lowe

**NGAM (It-1)**

Today's meeting mainly went into a demo of the first-phase model. What I've built so far is a standard **ML classifier**, implemented with three sub-models: Naive Bayes, Logistic Regression, and SVM (Support Vector Machine).

## Errors Encountered

- **Naive Bayes** is a model that assumes conditional independence between words, and depends solely on the frequency of a word (in relation to other words) for recurrence rate. In short, this implementation wasn't the greatest because our codes cannot be reduced to a *bag of words*. The order of words is critical to understanding conveyed meaning, and **conveyed meaning is something we want the model to consider, especially for accurate implementation of our existing framework.**
- **Logistic Regression** (*implemented with TF-IDF*) calculates independent probabilities for each unit of data (line) and whether that probability fits with one of the six code categories. The probabilities calculated for each unit are *independent* from the previous one, so general patterns from the previous unit aren't taken into account when evaluating the current unit. This method seemed feasible given that we coded every line independently from the previous one. But a logistic regression decision boundary relies on calculations derived from TF-IDF, which doesn't read into semantic meaning.
- **SVM** is just like Logistic Regression, but when drawing decision boundaries between classes, it maximizes the distance between classes to find the best generalization on unseen data. Basically, it's supposed to generalize more accurately than Logistic Regression. But given that SVM performed worse than LR, it's much better to pivot to another method.
- Expanding a unit into 3 or more separate rows because of multiple codes caused even more model uncertainty → TO DO: **determine a dominant code for lines with multiple assigned codes.**
- The ML classifier doesn't take rhetoric into account. When we code, we usually consider the *speaker* and *intention*, but the classifier doesn't consider any of that.
  - **How can I make a model understand relational relationships in language?**
  - **Can I make the model analyze for genre to analyze rhetoric more meaningfully?**
    - Assigning genre → determine the unitization of the text?
- Start with a small-scale project: **can the model determine whether a unit is ER (yes/no), and with what confidence?**

## Next Step (IMPORTANT)

- Schedule a follow-up meeting with Carli on the 30th regarding NGAM (IT-2).
- Move away from the *manifest content paradigm* (assuming conveyed meaning = word frequency + decision boundary) and toward *latent content* (incorporating structural positioning and semantics).
- Implement encoder models (`BERT`, `RoBERTa`) for contextual embeddings.

## Readings

- Chen et al. (University of Washington), *"Using Machine Learning to Support Qualitative Coding in Social Science: Shifting the Focus to Ambiguity."*
- *"The Future of Coding": Qualitative Coding with Generative Large Language Models*, https://doi.org/10.1177/00491241251339188
- Andriy Burkov, *The Hundred-Page Machine Learning Book*.

Computational Linguistics for NGAM IT-2 ~ more research for me.
