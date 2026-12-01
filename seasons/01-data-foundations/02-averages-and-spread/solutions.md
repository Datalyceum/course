# Lesson 1.2: homework solutions

Try the [homework](assignment.md) first. Your numbers can differ a little depending on your spreadsheet and how you handle the two empty rows, so compare your reasoning as well as your numbers.

## Core

The answers to the [after-lesson quiz](quiz-post.md) are at the bottom of the quiz, under **Show answers**:

1. **B, the mean goes up and the median stays the same.** The mean adds up every value, so one huge typo moves it from 4,202 to 4,313 g. The median only looks at the middle of the sorted list, so it stays at 4,050 g.
2. **B, each species has its own typical size.** Mixing light and heavy species spreads the values out. Inside one species they sit closer to their own middle.
3. **A, two groups are mixed together.** Adelie and Chinstrap penguins make the hump around 190 mm, Gentoos the one around 215 mm.
4. **A, half of the penguins weigh between 3,550 and 4,750 g.** A quarter are lighter and a quarter are heavier.

## Stretch: describe flipper length

[penguins.csv](../../../data/penguins/penguins.csv) has 344 rows. Two penguins have no measurements, so 342 have a flipper length. Spreadsheet functions skip empty cells, so you don't need to delete those rows.

| Group | Penguins | Mean | Median | Smallest | Largest | Standard deviation |
|---|---|---|---|---|---|---|
| All penguins | 342 | 200.9 mm | 197 mm | 172 mm | 231 mm | 14.1 mm |
| Adelie | 151 | 190.0 mm | 190 mm | 172 mm | 210 mm | 6.5 mm |
| Chinstrap | 68 | 195.8 mm | 196 mm | 178 mm | 212 mm | 7.1 mm |
| Gentoo | 123 | 217.2 mm | 216 mm | 203 mm | 231 mm | 6.5 mm |

The formulas, if your flipper lengths are in column E, rows 2 to 345:

```
=AVERAGE(E2:E345)    =MEDIAN(E2:E345)    =MIN(E2:E345)    =MAX(E2:E345)    =STDEV.S(E2:E345)
```

For one species, sort by species and select only that block of rows, or use `AVERAGEIF(A2:A345, "Gentoo", E2:E345)` for the mean.

**Are the mean and median close?** Inside each species, yes: within about one millimetre. For all penguins together the mean (200.9 mm) sits almost 4 mm above the median (197 mm). There are more Adelies and Chinstraps with short flippers than Gentoos with long ones, so the middle penguin is on the short side, while the long-flippered Gentoos pull the mean up.

**Is the spread smaller inside each species?** Much smaller: 6.5 to 7.1 mm instead of 14.1 mm. Mixing three species with different typical flipper lengths adds most of the spread, the same thing we saw with body mass in the lesson.

**Bonus: the histogram.** Two humps, one around 190 mm made by Adelie and Chinstrap penguins, and one around 215 mm made by Gentoos. The average flipper, 201 mm, falls in the dip between them.

## Challenge: your own data

There's no single answer. A good write-up says:

- how many values there are, and how many gaps;
- the mean and the median, and why they differ if they do (a long tail of big values, a few errors, or two groups mixed together);
- the range, the middle half and the standard deviation;
- what the histogram looks like: one hump or two, and a long tail or not;
- whether splitting by a group changes the picture;
- which number you'd put in a report, and why. For anything with a long tail of big values, such as salaries, prices or waiting times, the median usually describes a typical case better, and good reports give both.

## Think about it

Penguins with longer flippers do tend to be heavier. Whether a long flipper *makes* a penguin heavy is a different question. That's lesson 1.3.
