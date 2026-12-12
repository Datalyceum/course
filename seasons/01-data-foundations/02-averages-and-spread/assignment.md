# Lesson 1.2: homework

Three levels. Stop at any of them.

## Core

Take the [after-lesson quiz](quiz-post.md).

## Stretch (no code): describe flipper length

1. Open [penguins.csv](../../../data/penguins/penguins.csv) in any spreadsheet.
2. For the `flipper_length_mm` column, work out the mean, the median, the smallest and largest value, and the standard deviation. In Excel or Google Sheets: `AVERAGE`, `MEDIAN`, `MIN`, `MAX` and `STDEV.S`.
3. Do the same for each species on its own. Tip: sort by species, or use a filter.
4. Are the mean and median close? Is the spread for each species smaller or bigger than for all penguins together? Why?

Bonus: draw a histogram of flipper length (in Excel: Insert → Chart → Histogram). How many humps do you see, and which species make each one?

Post what you found in the [homework thread](https://github.com/datalyceum/course/discussions/7).

## Challenge: your own data

Find a number column you care about, from your work, your city or a public data portal: prices, waiting times, salaries, sales. Run the routine from the lesson:

1. Count the values, and the gaps.
2. Find the mean and the median.
3. Measure the spread: the range, the middle half and the standard deviation.
4. Draw a histogram and look at the shape.
5. Split by a group, if your data has one.

Are the mean and median far apart? What pulls them apart? Which one would you put in a report, and why? Post your answers in the [homework thread](https://github.com/datalyceum/course/discussions/7).

Want to do it in code? [describe-penguins.ipynb](describe-penguins.ipynb) runs every step on the penguin file with pandas. You can also run it in [Google Colab](https://colab.research.google.com/github/Datalyceum/course/blob/main/seasons/01-data-foundations/02-averages-and-spread/describe-penguins.ipynb), with nothing to install.

## Think about it

Penguins with longer flippers tend to be heavier. Does a long flipper make a penguin heavy? We come back to this in lesson 1.3.

---

Done, or stuck? Compare with the [solutions](solutions.md).
