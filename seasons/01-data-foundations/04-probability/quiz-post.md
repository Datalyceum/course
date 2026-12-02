# Lesson 1.4: quiz after the lesson

**1. You pick one of the 344 penguins at random. 124 are Gentoos. What's the chance it's not a Gentoo?**

- A) 124 / 344, about 36%
- B) 1 - 0.36, about 64%
- C) It can't be worked out

**2. Biscoe has 168 penguins, and 124 of them are Gentoos. All 124 Gentoos live on Biscoe. Which is right?**

- A) P(Gentoo | Biscoe) = 74% and P(Biscoe | Gentoo) = 100%
- B) Both are 74%
- C) Both are 100%

**3. About half the penguins of every species are male. What does that tell you about sex and species?**

- A) They are close to independent: knowing the species barely changes the chance of male
- B) Sex causes species
- C) Half of all penguins are Gentoos

**4. You toss a coin 10 times and get 7 heads. What's the most sensible conclusion?**

- A) The coin is biased towards heads
- B) Ten tosses is a short run, and 7 heads happens often with a fair coin
- C) The next toss is more likely to be tails

**5. A model says 90% on 1,000 cases and is right on 700 of them. What's the problem?**

- A) Nothing, 70% is good
- B) It's overconfident: its 90% behaves like 70%, so it isn't calibrated
- C) It's underconfident

<details>
<summary>Show answers</summary>

1. B. P(not A) = 1 - P(A). It's also the chance of Adelie or Chinstrap: 44% + 20%.
2. A. Given Biscoe, count only Biscoe's 168 penguins: 124 / 168. Given Gentoo, count only the 124 Gentoos, and all of them live on Biscoe. The order matters.
3. A. When the chance of one thing is the same whatever the other is, the two are independent. Sex and species are close to that. Species and island are not.
4. B. Short runs are noisy. With a fair coin, 7 or more heads in 10 tosses happens about 17% of the time. And the coin has no memory, so the next toss is still 50/50.
5. B. A calibrated model that says 90% should be right about 90% of the time. Right only 70% of the time means it's overconfident.

</details>
