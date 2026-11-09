# Further Analysis: Can an LLM Catch Subtlety Like We Do?

**NGAM (It-2)**, following up on my 10/26 meeting with Carli.

## Where I'm at

In It-1, I built a standard **ML classifier** with three sub-models: Naive Bayes, Logistic Regression, and SVM. None of them worked the way I wanted, but each one taught me something about what our codes actually need, and that's what It-2 is built on.

- **Naive Bayes** (macro-F1: 0.097) assumes conditional independence between words, and depends solely on the frequency of a word (in relation to other words). In short, this implementation wasn't the greatest because our codes cannot be reduced to a *bag of words*. The order of words is critical to understanding conveyed meaning, and **conveyed meaning is something I need the model to consider.**
- **Logistic Regression** (*implemented with TF-IDF*, macro-F1: 0.100, or 0.135 once I balanced the class weights) calculates an independent probability for each unit (line) and whether it fits one of the six code categories. Since each unit is *independent* from the previous one, patterns from earlier lines aren't taken into account. I thought this would be feasible, given that we code every line on its own. But the decision boundary relies on TF-IDF, which doesn't read into semantic meaning.
- **SVM** (macro-F1: 0.088) is just like Logistic Regression, but it maximizes the distance between classes to generalize better on unseen data. Basically, it's supposed to be more accurate than LR, but it performed worse, so it's much better for me to pivot to another method.

Then I ran the best model on Captain Planet, and **77.7% of the lines got coded ER**, almost all at ~0.2 confidence. I realized the model wasn't really *reading* anything. It was counting words and falling back on ER, because ER was the most common label in our training data (286 of 833 rows).

So, putting the three models together, here's what I took away:
- Word frequency → can't capture *conveyed meaning* (Naive Bayes)
- Lines coded in isolation → lose the *speaker*, the *intention*, and what came before (Logistic Regression)
- A better decision boundary → doesn't help if the features don't carry meaning in the first place (SVM)

When we code, we take into account who's speaking, what they mean, what's implied but never said, and how a line lands given everything before it. I call that **subtlety**, and none of it is in word frequencies. So for It-2, I'm moving away from the *manifest content paradigm* and toward *latent content*. My question isn't "which classifier scores higher" anymore. It's:

**Can an LLM, reasoning step by step, pick up on subtlety as well as a human coder can? And can I verify that the same way we verify each other, through negotiated agreement?**

## Why an LLM + chain-of-thought

- I want a model that reads a line *in context* (the speaker, the lines around it, the genre), and an LLM can do that.
- With **chain-of-thought (CoT)** prompting, I can have the model explain its reasoning *before* it gives a code. I'd ask it who's speaking, what they're doing rhetorically, what a reader might feel, and which code in our codebook fits and why.
- I care most about the reasoning. A classifier just gives me a label. A CoT rationale gives me something I can actually **argue with**, the same way I'd argue with another coder during negotiation.

## How I'd test it

1. **Prompt:** I'll give the model our codebook definitions, a few coded examples per category, the genre, and a window of surrounding lines. I'll have it reason first, then give a code (or no code) and a confidence.
2. **Code independently:** I'll have the LLM code the same units we coded, *without* seeing our final codes (same as how we code on our own before meeting).
3. **Raw agreement:** I'll calculate Krippendorff's alpha between the LLM and each of us, and compare it with the alpha between us as human coders. I'll also look at precision/recall per code, especially ER.
4. **Negotiated agreement:** I'll put the LLM's reasoning on the table like any other coder's. For each disagreement, I want to know:
   - **Does its reasoning hold up when we actually discuss it?**
   - **Does it change our minds, or do we end up moving away from it?**
   - If it's wrong, *why*? Did it miss sarcasm, take something literally, or ignore who's talking?
5. **Before vs. after:** I want to see how much of the disagreement is "it caught something we didn't" vs. "it missed what we caught."

## What counts as "subtle"?

I don't want to hand-pick which lines are "subtle," because that's just my own bias. Our process already marks them for me: the lines where we **disagreed at first and had to negotiate** are the ambiguous ones. (This ties back to Chen et al.'s point that ambiguity is a signal, not just noise.)

So I can split every text into:
- **Easy units:** we agreed right away.
- **Subtle units:** we disagreed and worked it out through negotiation.

If the LLM matches us on the easy units but falls apart on the subtle ones, then it can't do what we do, and I'll know exactly where it breaks. If it holds up on the subtle ones *and* its reasoning survives negotiation, that's real evidence.

## Subtle shifts across a whole text

Subtlety isn't only line by line. Sometimes it's about *when* a text turns: when it stops setting things up and starts unsettling you. That turn is a lot of what makes an encounter transformative.

- I'll have the LLM go through a full text unit by unit and flag where it thinks the text **shifts** (tone, rhetoric, or dominant code changes and doesn't go back), and explain why.
- Separately, I'll ask us coders to mark where we felt the turns.
- Then I'll compare → does the LLM land on the same turning points? Earlier, later, ones we missed? Does its explanation sound like how we'd describe the shift?

## Things I need to watch out for

- **I realized CoT (Chain of Thought) doesn't really equate to understanding.** I know a model can give reasoning that sounds great but isn't what actually drove its answer. That's why I'm using negotiation as my check: I need the reasoning to hold up when we push back on it.
- **I have to consider that it might already "know" the text.** Something like *In The Heights* is famous enough that I can't tell if the model is recalling or reading. That's why I think Captain Planet and the unseen texts matter a lot here.
- **I want consistency:** I'll run each unit more than once and see if the code and reasoning stay the same.
- **I need it to use our framework, not its own:** I'll make sure it codes using *our* codebook definitions, not its own idea of what "emotional" means.

## Readings to connect

- Chen et al., *"Using Machine Learning to Support Qualitative Coding in Social Science: Shifting the Focus to Ambiguity"*: disagreement as information.
- *"The Future of Coding": Qualitative Coding with Generative Large Language Models* (https://doi.org/10.1177/00491241251339188): how others set up LLM coding and checked it.
- L.A. Paul on transformative experience: does the model "understanding" a turn say anything about a reader actually being changed?

## Small next steps (for me)

1. I'll write the CoT prompt with our codebook and keep testing on ~20 *Captain Planet* units.
2. I'll start with **ER yes/no + reasoning** before going to all six categories.
3. I'll pull out the units where we disagreed at first, and see how the LLM does on just those.
4. I'll bring 3–4 of the LLM's rationales to my next meeting with Carli and walk through them like it's another coder.

~ more research for me.
