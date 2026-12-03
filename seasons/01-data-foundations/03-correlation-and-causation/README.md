# Lesson 1.3: Statistics 2

**Correlation, causation, sampling and bias, on the penguin data**

| Video | Lesson post | Quizzes | Homework | Notebook |
|---|---|---|---|---|
<<<<<<< HEAD
| L13VIDEO | L13POST | [Before](quiz-pre.md) · [After](quiz-post.md) | [assignment.md](assignment.md) · [Solutions](solutions.md) | [correlate-penguins.ipynb](correlate-penguins.ipynb) (optional) |
=======
| [Watch on YouTube](https://www.youtube.com/watch?v=0gqyw0XFxOU) | [Read on Substack](https://datalyceum.substack.com/p/lesson-13-correlation-and-causation) | [Before](quiz-pre.md) · [After](quiz-post.md) | [assignment.md](assignment.md) · Solutions (Monday 14 December) | [correlate-penguins.ipynb](correlate-penguins.ipynb) (optional) |
>>>>>>> lesson-1-3

## What you will be able to do

- Read a scatter plot and put a number on how strongly two columns move together.
- Explain why two things moving together doesn't prove that one causes the other, and name the other explanations.
- Spot a hidden group that flips a pattern (Simpson's paradox).
- Say when a sample can stand for everyone, and recognise sampling and survivorship bias.

**Before you start:** [lesson 1.2](../02-averages-and-spread).

## Key ideas

- **A scatter plot** puts one column along the bottom and another up the side, one dot per row. It shows whether the two move together.
- **The correlation (r)** runs from -1 to +1. +1 means the dots sit on a rising straight line, -1 on a falling one, and 0 means no straight-line pattern. It only measures straight lines: a curve can have r near 0 and still be a real pattern, so always look at the plot.
- **Correlation is not causation.** When two things move together, check the other explanations: a hidden third factor that drives both, the arrow pointing the other way, or plain chance.
- **To show a cause, you usually need an experiment:** change one thing on purpose, at random, and watch the other.
- **Hidden groups can flip a pattern.** A trend across everyone can turn around inside each group. This is Simpson's paradox, and it's why we split by group.
- **A sample** is a few rows chosen to stand for everyone. A random sample usually does a good job. A sample picked the wrong way can be badly off.
- **Bias** is when the way the data was collected leans one way. More data doesn't fix it. **Survivorship bias** is one kind: you only see the cases that made it through.

## On real data

All numbers come from [penguins.csv](../../../data/penguins/penguins.csv).

**Flipper length and body mass** (342 penguins): r = 0.87. On average, each extra millimetre of flipper comes with about 50 g of penguin. Inside each species the link is weaker: Adelie 0.47, Chinstrap 0.64, Gentoo 0.70. Part of the overall correlation comes from the species themselves: Gentoos are big in every way.

**Bill length and bill depth** (342 penguins), a Simpson's paradox:

| Group | r |
|---|---|
| All penguins | -0.24 |
| Adelie | 0.39 |
| Chinstrap | 0.65 |
| Gentoo | 0.64 |

Across all penguins, longer bills look shallower. Inside each species, longer bills are deeper. The falling trend comes from mixing Gentoos, with long, shallow bills, and Adelies, with short, deep ones.

**Samples.** We took 1,000 random samples of 30 penguins and worked out the average body mass of each. Most of them (more than 80%) landed within 200 g of the true average, 4,202 g. A biased sample is a different story:

| Island | Penguins weighed | Average body mass |
|---|---|---|
| Biscoe | 167 | 4,716 g |
| Dream | 124 | 3,713 g |
| Torgersen | 51 | 3,706 g |

Weigh only the penguins on Biscoe and you'd say the average penguin weighs 4,716 g. Biscoe is mostly Gentoos: 124 of its 168 penguins.

You can check every number yourself in [correlate-penguins.ipynb](correlate-penguins.ipynb).

## Before you trust a pattern

1. Plot it. Look at the scatter plot, not just the number.
2. Ask what else could explain it: a hidden factor, the reverse direction, or chance.
3. Split by group, and check that the pattern holds inside each one.
4. Ask how the data was collected, and who's missing.
5. If you need to know the cause, run an experiment.

## Where this lives on Azure

| Task | Azure service |
|---|---|
| The correlation between every pair of number columns | `df.corr()` in a Microsoft Fabric notebook |
| A scatter plot with a trend line | Power BI scatter chart, with a trend line from the Analytics pane |
| Find groups that are over- or under-represented in the data | Data analysis in the Responsible AI dashboard (Azure Machine Learning) |
| Estimate real effects from historical data | Causal analysis in the Responsible AI dashboard (Azure Machine Learning) |

## The stories in the lesson

- **Chocolate and Nobel prizes.** Franz Messerli compared chocolate eaten per person with Nobel laureates per person for 23 countries and found r = 0.79. Source: F. H. Messerli, [Chocolate Consumption, Cognitive Function, and Nobel Laureates](https://www.nejm.org/doi/full/10.1056/NEJMon1211064), New England Journal of Medicine, 2012. The chart in the video is an illustration, not his data points.
- **Planes that came back.** During the Second World War, Abraham Wald worked on how to estimate where planes were vulnerable from the damage on the ones that returned.
- **Gender Shades.** Joy Buolamwini and Timnit Gebru tested commercial systems that classify gender from a face. Error rates were at most 0.8% for lighter-skinned men and up to 34.7% for darker-skinned women. Source: [Gender Shades](https://proceedings.mlr.press/v81/buolamwini18a.html), Proceedings of Machine Learning Research, 2018.

## Homework

[assignment.md](assignment.md). Then check yourself with the [after-lesson quiz](quiz-post.md).

**Next:** lesson 1.4: Probability for AI: chance and "how sure is the model?"
