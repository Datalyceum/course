# Lesson 1.4: homework

Three levels. Stop at any of them.

## Core

Take the [after-lesson quiz](quiz-post.md).

## Stretch (no code): conditional probability in a spreadsheet

1. Open [penguins.csv](../../../data/penguins/penguins.csv) in any spreadsheet.
2. Count the penguins on Dream, and the Chinstraps on Dream. If species is in column A and island in column B, rows 2 to 345:

   ```
   =COUNTIF(B2:B345, "Dream")
   =COUNTIFS(A2:A345, "Chinstrap", B2:B345, "Dream")
   ```

3. Work out P(Chinstrap | Dream): the share of Dream's penguins that are Chinstraps.
4. Work out P(Dream | Chinstrap): the share of Chinstraps that live on Dream.
5. Why are the two numbers so different?

Bonus: is sex independent of island? Work out the share of males on each island, and compare it with the share of males overall.

Post what you found in the [homework thread](https://github.com/datalyceum/course/discussions/categories/homework).

## Challenge: the long run

1. Toss a real coin 50 times and write down each result. Or, in a spreadsheet, put `=IF(RAND()<0.5, 1, 0)` in cells A1 to A50 (1 means heads).
2. In column B, work out the share of heads so far after each toss. In B1: `=AVERAGE($A$1:A1)`, then copy it down.
3. Draw a line chart of column B. How far from one half is it after 10 tosses? After 50?
4. If you used `RAND`, copy the formulas down to row 1,000. What happens to the line?

Post your chart in the [homework thread](https://github.com/datalyceum/course/discussions/categories/homework).

Want to do it in code? [probability-penguins.ipynb](probability-penguins.ipynb) works out every number from the lesson with pandas, including the model and its calibration. You can also run it in [Google Colab](https://colab.research.google.com/github/Datalyceum/course/blob/main/seasons/01-data-foundations/04-probability/probability-penguins.ipynb), with nothing to install.

## Think about it

A chart can show the right numbers and still give the wrong impression. How? That's lesson 1.5.

---

Done, or stuck? Solutions come out with the next lesson.
