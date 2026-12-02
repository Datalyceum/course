# Lesson 1.3: homework solutions

Try the [homework](assignment.md) first. Your numbers can differ a little in the last decimal depending on your spreadsheet, so compare your reasoning as well as your numbers.

## Core

The answers to the [after-lesson quiz](quiz-post.md) are at the bottom of the quiz, under **Show answers**:

1. **B, a strong, roughly straight-line link.** r = 0.87 says longer flippers go with heavier penguins. It doesn't say why.
2. **B, a relationship that isn't a straight line.** The correlation only measures straight lines, so a clear curve can have r near 0. Always look at the plot.
3. **B, mixing species creates the falling trend.** This is Simpson's paradox: Gentoos have long, shallow bills and Adelies short, deep ones.
4. **C, Biscoe is mostly Gentoos.** The sample leans towards the heaviest species. Weighing more penguins on Biscoe wouldn't fix it.
5. **B, assign classes at random.** Random assignment is an experiment. Schools that chose the method can differ in many other ways.

## Stretch: correlations in a spreadsheet

[penguins.csv](../../../data/penguins/penguins.csv) has 344 rows. Two penguins have no measurements, so 342 rows have all four numbers. `CORREL` skips rows with an empty cell.

If species is in column A, flipper length in E and body mass in F, rows 2 to 345:

```
=CORREL(E2:E345, F2:F345)
```

For one species, sort by species and select only that block of rows.

| Group | Penguins | Flipper length and body mass | Bill length and bill depth |
|---|---|---|---|
| All penguins | 342 | 0.87 | -0.24 |
| Adelie | 151 | 0.47 | 0.39 |
| Chinstrap | 68 | 0.64 | 0.65 |
| Gentoo | 123 | 0.70 | 0.64 |

**Flipper length and body mass.** The link is weaker inside each species (0.47 to 0.70) than across all penguins (0.87). Part of the overall correlation comes from the species themselves: Gentoos have both the longest flippers and the most weight, Adelies the shortest flippers and the least. Inside one species, penguins are more alike, so there's less of a pattern to find, though it's still clearly positive.

**Bill length and bill depth.** The sign flips. Across all penguins the correlation is negative, -0.24, so longer bills look shallower. Inside every species it's positive, between 0.39 and 0.65, so longer bills are deeper. That's Simpson's paradox, the same one as in the lesson: mixing Gentoos (long, shallow bills) with Adelies (short, deep bills) makes a falling trend that isn't there inside any group.

**Bonus: the scatter plot.** Coloured by species, you see three separate clouds, each rising from bottom left to top right. Without the colours, the clouds together look like one cloud that falls slightly.

## Challenge: your own data

There's no single answer. A good write-up:

- shows the scatter plot and the correlation, and says whether the pattern looks like a straight line;
- lists other explanations: a hidden factor that drives both (temperature behind both ice cream sales and swimming), the reverse direction (busier shops hire more staff, not the other way round), or chance (with enough pairs of columns, some line up by luck);
- splits by group if it can, and says whether the pattern holds inside each group or flips;
- says how the data was collected and who might be missing, for example only customers who answered a survey, or only machines that are still running;
- describes an experiment that would settle it: change one thing on purpose, at random, and compare.

## Think about it

A model that says it's 90% sure should be right about 9 times in 10 when it says that. Whether it really is, and how to check, is lesson 1.4.
