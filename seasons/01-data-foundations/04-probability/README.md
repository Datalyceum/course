# Lesson 1.4: Probability for AI

**Chance, conditional probability and "how sure is the model?", on the penguin data**

| Video | Lesson post | Quizzes | Homework | Notebook |
|---|---|---|---|---|
| [Watch on YouTube](https://www.youtube.com/watch?v=HbSSNNPXRiU) | [Read on Substack](https://datalyceum.substack.com/p/lesson-14-probability-for-ai) | [Before](quiz-pre.md) · [After](quiz-post.md) | [assignment.md](assignment.md) · Solutions with the next lesson | [probability-penguins.ipynb](probability-penguins.ipynb) · [Open in Colab](https://colab.research.google.com/github/Datalyceum/course/blob/main/seasons/01-data-foundations/04-probability/probability-penguins.ipynb) (optional) |

## What you will be able to do

- Say what a probability means, and work one out by counting.
- Use the rules for not, or and and.
- Tell the chance of A given B from the chance of B given A, and spot when two things are independent.
- Read the probabilities a model gives, and check whether its confidence can be trusted.

**Before you start:** [lesson 1.3](../03-correlation-and-causation).

## Key ideas

- **A probability** is a number from 0 to 1 that says how likely something is. 0 means it never happens, 1 means it always does. 0.7 is the same as 70%.
- **When every outcome is equally likely, count:** the chance is the number of ways it can happen divided by the number of possible outcomes.
- **The long run.** A probability is the share you get over many tries. Short runs are noisy. This is the **law of large numbers**.
- **Not:** P(not A) = 1 - P(A).
- **Or:** if A and B can't both happen, P(A or B) = P(A) + P(B).
- **And:** count the cases where both happen. If A and B are independent, P(A and B) = P(A) × P(B).
- **Conditional probability:** P(A | B) is the chance of A given that B is true. Count only the cases where B is true. **The order matters:** P(A | B) is usually not P(B | A).
- **Independent:** knowing one thing doesn't change the chance of the other.
- **Model probabilities:** many models give a probability for each possible answer, and they add up to 1. The biggest one is the answer, and a **threshold** decides when to act on it.
- **Calibration:** a model is calibrated if, when it says 90%, it's right about 90% of the time. Check this on data the model hasn't seen.

## On real data

All numbers come from [penguins.csv](../../../data/penguins/penguins.csv), 344 penguins.

**Species and islands:**

| | Biscoe | Dream | Torgersen | All |
|---|---|---|---|---|
| Adelie | 44 | 56 | 52 | 152 |
| Chinstrap | 0 | 68 | 0 | 68 |
| Gentoo | 124 | 0 | 0 | 124 |
| All | 168 | 124 | 52 | 344 |

- P(Gentoo) = 124 / 344 = 36%. P(Adelie) = 152 / 344 = 44%. P(Chinstrap) = 68 / 344 = 20%.
- P(not Gentoo) = 1 - 0.36 = 0.64, the same as P(Adelie or Chinstrap) = 44% + 20%.
- P(Gentoo and Biscoe) = 124 / 344 = 36%.
- P(Gentoo | Biscoe) = 124 / 168 = 74%, but P(Biscoe | Gentoo) = 124 / 124 = 100%.

**Sex and species, close to independent.** 168 of the 333 penguins with a known sex are male, about 50%. Inside each species: Adelie 50%, Chinstrap 50%, Gentoo 51%. Knowing the species barely changes the chance of male. Knowing the island, on the other hand, changes the chance of each species a lot, so species and island are not independent.

**A model's probabilities.** A logistic regression that guesses the species from bill length and bill depth gets 95% right on penguins it didn't train on (5-fold cross-validation, 342 penguins). For a bill 39 mm long and 18.5 mm deep it says Adelie 99%. For a bill 45 mm long and 17 mm deep it's unsure: Chinstrap 61%, Gentoo 26%, Adelie 13%.

**Is it calibrated?** We grouped its predictions on unseen penguins by how sure it was:

| The model said | Predictions | Average confidence | Share right |
|---|---|---|---|
| under 70% | 30 | 58% | 57% |
| 70% to 90% | 51 | 82% | 94% |
| 90% to 99% | 158 | 96% | 100% |
| 99% or more | 103 | 100% | 100% |

Well matched where it's unsure, and a little too modest between 70% and 90%. You can check every number in [probability-penguins.ipynb](probability-penguins.ipynb).

## Before you trust a probability

1. Probability of what, given what? Check which way round it is.
2. Is it based on enough cases? Short runs are noisy.
3. For a model: has its confidence been checked on data it hasn't seen?

## Where this lives on Azure

| Task | Azure service |
|---|---|
| A confidence score per class that adds up to 1, with your own threshold | Sentiment analysis in Azure AI Language |
| The probability of each word a language model writes | Log probabilities (`logprobs`) in Azure OpenAI |
| Check whether a classifier's probabilities are honest | The calibration curve for automated ML classification in Azure Machine Learning |

## The stories in the lesson

- **10,000 coin tosses.** While interned in Denmark during the Second World War, the mathematician John Kerrich and a fellow prisoner tossed a coin 10,000 times and got 5,067 heads. Source: J. E. Kerrich, An Experimental Introduction to the Theory of Probability, 1946. The chart in the video is a simulated run, not his record.
- **Overconfident networks.** Chuan Guo and colleagues showed that modern deep networks are often overconfident, while an older, smaller network's confidence matched its accuracy. Source: [On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a.html), ICML 2017.
- **The mammogram.** The mistake of mixing up P(A | B) and P(B | A) is the subject of [Picture #5: Why a positive test can mislead](../../../pictures/05-why-a-positive-test-can-mislead).

## Homework

[assignment.md](assignment.md). Then check yourself with the [after-lesson quiz](quiz-post.md).

**Next:** lesson 1.5: charts that tell the truth.
