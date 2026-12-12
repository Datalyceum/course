# Lesson 1.3: homework

Three levels. Stop at any of them.

## Core

Take the [after-lesson quiz](quiz-post.md).

## Stretch (no code): correlations in a spreadsheet

1. Open [penguins.csv](../../../data/penguins/penguins.csv) in any spreadsheet.
2. Find the correlation between `flipper_length_mm` and `body_mass_g` for all penguins. In Excel or Google Sheets: `CORREL`. Rows with an empty cell are skipped.
3. Do the same for each species on its own. Is the correlation stronger or weaker inside a species? Why?
4. Now try `bill_length_mm` and `bill_depth_mm`, for all penguins and then for each species. What happens to the sign?

Bonus: draw a scatter plot of bill length against bill depth (in Excel: Insert → Chart → Scatter). Colour the dots by species if you can.

Post what you found in the [homework thread](https://github.com/datalyceum/course/discussions/8).

## Challenge: your own data

Find two columns that move together in data you care about, from your work, your city or a public data portal: sales and advertising, temperature and energy use, study hours and grades.

1. Draw a scatter plot and find the correlation.
2. List every explanation you can think of besides "one causes the other": a hidden factor, the reverse direction, chance.
3. Split by a group, if your data has one. Does the pattern hold inside each group?
4. How was the data collected? Who or what might be missing?
5. What experiment would show whether one really causes the other?

Post your answers in the [homework thread](https://github.com/datalyceum/course/discussions/8).

Want to do it in code? [correlate-penguins.ipynb](correlate-penguins.ipynb) runs every step on the penguin file with pandas. You can also run it in [Google Colab](https://colab.research.google.com/github/Datalyceum/course/blob/main/seasons/01-data-foundations/03-correlation-and-causation/correlate-penguins.ipynb), with nothing to install.

## Think about it

A model says it's 90% sure that a photo shows a cat. What does 90% actually mean? We come back to this in lesson 1.4.

---

Done, or stuck? Solutions come out on Monday 14 December.
