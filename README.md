# TIE Analysis (Transformative Information Encountering Project)

![Status: in progress](https://img.shields.io/badge/status-in%20progress-orange)

*Can a model code for transformative experience?*

This is my side of the **TIE** project at SJSU's Dr. Martin Luther King, Jr. Library, where I'm a UROP research assistant working with Carli V. Lowe (University Archivist).

Our team built a qualitative codebook to identify transformative experience in media, and we've coded texts line by line across genres like musical theater, documentary, and nonfiction. I wanted to see if a model could do what we do: read a line and give it the code a human coder would.

Short answer for iteration 1 (NGAM1) - **it couldn't, unfortunately**. So, below is what I built, how it failed, and where I'm planning to take it next (NGAM2) 

## The codes

We group our codes into six categories:

| Code | Category |
| --- | --- |
| CD | Cognitive Disruption |
| ER | Emotional Resonance |
| CT | Credibility & Trust |
| EA | Engagement & Accessibility |
| AA | Action & Application |
| NP | Narrative & Presentation |

## Iteration 1

I trained on three texts our team already coded: *In The Heights*, *Life After Lockup*, and *The New Jim Crow*. That came out to 833 rows once I split lines with multiple codes into one row per code. I did an 80/20 train/test split, turned each line into TF-IDF features, and compared three models: **Naive Bayes**, **Logistic Regression**, and **SVM**.

ER showed up way more than anything else in the training data, so I also retrained Logistic Regression with balanced class weights. Then I took the best model and ran it on something it had never seen: the *Captain Planet* script.

I also tried scoring how "transformative" each line was (each code's probability × a weight for its category) and plotting that across the whole script.

Everything is in [`tie_transformative_sentimentanalysis.ipynb`](tie_transformative_sentimentanalysis.ipynb), and my framing is in [`tie_documentation.ipynb`](tie_documentation.ipynb).

## Results

| Model | Macro-F1 |
| --- | --- |
| Naive Bayes | 0.097 |
| Logistic Regression | 0.100 |
| SVM | 0.088 |
| Logistic Regression (balanced) | **0.135** |

Not great. And on Captain Planet it got worse: the model coded **499 of 642 lines (77.7%) as Emotional Resonance.** "Our world is in peril!" → ER. The character roll call → ER. Even stage directions like "[Narrator]" → ER. Most of these came with ~0.2 confidence, which is barely better than guessing between six codes.

![Seen vs unseen code distribution](outputs/chart1_ith_vs_cp.png)

## What went wrong

In short, the models didn't learn our codes; they learned that **ER is the most common label** (286 of the 833 rows). Whenever a line didn't clearly look like anything, they defaulted to ER. Balancing the class weights helped a bit on the test split, but it didn't fix the unseen text at all.

The bigger issue is the approach itself:

- TF-IDF and Naive Bayes treat a line like a *bag of words*. But we code for *conveyed meaning*, and that depends on word order, context, and who's talking.
- Every line gets classified on its own. When we code, we know the speaker, their intention, and what came right before. The model doesn't get any of that.
- Splitting multi-code lines into separate rows basically told the model the same sentence belongs to three different classes, which just added to the confusion.

Basically, I was using a *manifest content* tool (word frequency + a decision boundary) for a *latent content* problem.

![Confusion matrices](outputs/confusion_matrices.png)

## Where I'm going next (iteration 2)

- Moving from word counts to contextual embeddings (BERT, RoBERTa) so the model can read meaning in context.
- Starting small: **can the model tell whether a line is ER (yes/no), and how confident is it?**
- Picking a dominant code for lines that have multiple codes, instead of duplicating rows.
- Using genre to decide how a text gets split into units, since a song, a documentary, and a speech carry rhetoric really differently.
- Checking everything against our human coders with precision, recall, and Krippendorff's alpha.
- Seeing if an **LLM with chain-of-thought reasoning** can pick up on subtlety the way we do, and checking its reasoning through **negotiated agreement**.

## Notes

- [10/26 meeting with Carli Lowe](notes/2026-10-26_meeting_carli_lowe.md): demo of iteration 1, what went wrong with each model, and next steps.
- [Can an LLM catch subtlety like we do?](notes/llm_reasoning_and_negotiated_agreement.md): my plan for using chain-of-thought reasoning and negotiated agreement to test this.

## Running it

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
jupyter lab tie_transformative_sentimentanalysis.ipynb
```

Heads up: the coded CSVs (`coded_texts/`) and the source texts (`testing_set_seen/`, `testing_set_unseen/`) aren't in this repo. The texts are copyrighted and the coding is our team's unpublished work. The notebook expects `coded_texts/{ITH,LAL,NJC}_Final_Codes.csv` with the columns `S#`, `S` (line), and `Fin.` (final codes).

## Author

**Aradhana Anandkumar**, B.S. Data Science, San José State University
