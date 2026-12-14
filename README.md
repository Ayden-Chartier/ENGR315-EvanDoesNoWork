# Is Mega Millions Actually Random?

ENGR 315 Computational Methods, JMU

**Team:** Odd Bunch
**Contributors:** Ayden Chartier, Evan Riney

## Objective and Motivation

People think the lottery has hot numbers, cold numbers, or some kind of pattern. We wanted to see if that's actually true.

**Dataset:** [Lottery Mega Millions Winning Numbers: Beginning 2002](https://catalog.data.gov/dataset/lottery-mega-millions-winning-numbers-beginning-2002) from the State of New York (data.ny.gov). It's a CSV with roughly 2,500 drawings and has four columns: draw date, the five winning numbers, the Mega Ball, and a multiplier. The game rules changed over the years, so we only use **Oct 2017 to Apr 2025** (main numbers 1-70, Mega Ball 1-25), which is about 770 drawings.

**Our three questions:**

1. **Are the numbers evenly distributed?** We expect no number to come up more than chance allows (p > 0.05).
2. **Does the total of the five numbers look like a bell curve?** Theory says the mean should be 177.5 and the standard deviation about 43.9.
3. **Is there a hidden cycle in the draws?** We expect a flat, noisy spectrum with no real peaks.

If the lottery is fair we expect to find nothing. That's still a useful result, because it shows that our tests worked.

## Details

**Prep:** load the CSV with pandas, split the winning numbers into five columns, add a column for the total, and filter to the Oct 2017 to Apr 2025 timeframe.

| Question | Method | Metrics | Tools | Plots |
|---|---|---|---|---|
| 1. Even distribution? | Chi-square goodness-of-fit test, checked with a simulation of fair draws | Counts per number, chi-square, p-value | numpy, scipy.stats | Bar chart of counts vs. expected |
| 2. Bell curve? | Fit a normal curve to the histogram of totals | Mean, standard deviation, R², Shapiro-Wilk p-value | scipy.stats, scipy.optimize.curve_fit | Histogram with fitted curve, Q-Q plot |
| 3. Hidden cycle? | FFT of the totals in date order. | Power spectrum, tallest peak vs. shuffled data, autocorrelation | numpy.fft, scipy.signal, statsmodels | Power spectrum, autocorrelation plot |

**Packages:** numpy, pandas, scipy, statsmodels, matplotlib.

**Code:** All three questions are in analysis.py.

## Results

### Question 1: Are the numbers evenly distributed?

We counted how many times each main number (1-70) and each Mega Ball (1-25) was drawn in the 776 drawings from Oct 2017 to Apr 2025, then ran a chi-square goodness-of-fit test against a perfectly uniform draw. Since numbers can't repeat within a draw, we also simulated a bunch of fair draws to see what chi-square values pure luck gives, and checked where ours landed.

**Command-line output:**
```
draws in era: 776
Q1 main numbers: chi2=63.6 (df=69), p=0.661
Q1 mega ball:    chi2=22.9 (df=24), p=0.525
Q1 most extreme main numbers: [ 3 10 31] z = [2.23 2.09 1.96]
Q1 simulated p-value (main numbers): 0.525
```
**Figure:**

![Q1 results](figures/q1_results.png)

*Figure 1. Number of times each main number (1-70) and each Mega Ball (1-25) was drawn, Oct 2017 to Apr 2025. The red dashed line is the expected count for a perfectly uniform draw. The p-values come from a chi square goodness of fit test.*

### Question 2: Bell curve?

We added up the five main numbers for each of the 776 drawings, fit a normal curve to the histogram of totals with `curve_fit`, and checked normality with a Shapiro-Wilk test and a Q-Q plot. We also compared the data to the theoretical mean and standard deviation for drawing 5 numbers out of 70 without replacement.

**Command-line output:**
```
Q2 data: mean=173.7, sd=44.5 | theory: 177.5, 43.9
Q2 fitted normal: mean=174.8 +/- 1.8, sd=45.2 +/- 1.5, R2=0.952
Q2 Shapiro-Wilk: W=0.9983, p=0.643 | skew=-0.037, excess kurtosis=-0.105
Q2 one-sample t-test vs theoretical mean 177.5: t=-2.36, p=0.018
```
**Figure:**

![Q2 results](figures/q2_results.png)

*Figure 2. Left: histogram of the sum of the five main numbers, with the fitted normal curve (red) and the theoretical normal (black dashed). Right: Q-Q plot of the totals against a normal distribution.*

### Question 3: Hidden cycle?

We put the totals in date order and took the FFT to get a power spectrum, plus a smoothed Welch spectrum. To tell whether the tallest peak means anything, we used Fisher's g (share of power in the biggest peak) and compared it against 2,000 shuffled copies of the data, where any real cycle would be destroyed. We also looked at the autocorrelation out to 30 draws.

**Command-line output:**
```
Q3 tallest peak at 0.0966 cycles/draw (period 10.3 draws), Fisher g=0.0144, perm p=0.788
Q3 autocorrelation: 1 of 30 lags outside +/-0.070 (about 1.5 expected by chance)
```

**Figure:**

![Q3 results](figures/q3_results.png)

*Figure 3. Left: power spectrum of the draw totals. Middle: smoothed (Welch) spectrum. Right: autocorrelation of the totals for lags 1-30, with the red dashed lines showing the 95% bounds expected for random data.*

## Conclusions

### Question 1: Are the numbers evenly distributed?

For the main numbers, the chi square test = 63.6 (df = 69) and p = 0.661. For the Mega Ball it gave Chi square = 22.9 (df = 24) and p = 0.525. Both are above 0.05, so we found no evidence that any number is drawn more or less than chance would predict. The simulation agrees (p = 0.525): our chi square sits right in the middle of what fair draws produce. Some numbers did show up more than others. Main number 3 was drawn the most, and 3, 10, and 31 had z-scores around 2. But with 70 numbers, a few landing around 2 is normal. So the data doesn't back up the idea of "hot" and "cold" numbers, the differences just look like random variation.

### Question 2: Bell curve?

Yes, it's a bell curve. The normal fit has R² = 0.952, the Shapiro-Wilk test gives p = 0.643, skew is about 0 (-0.04), and the Q-Q plot sits on the line, with only very few drifting off a bit. This is what we expected. The one wrinkle is the mean, ours is 173.7 versus the theoretical 177.5, and a one-sample t-test gives p = 0.018. That is technically under 0.05, but it's a gap of about 2% of the mean, it's the only test in the whole project that came out under 0.05, and when you run this many tests one doing that by luck isn't surprising. Our standard deviation (44.5) is very close to theory (43.9). So we can say the totals are bell-shaped and match theory, with a slightly low mean that we wouldn't call proof of anything. To check whether the low mean is real, we'd want to use the earlier eras too, or a lot more drawings.

### Question 3: Hidden cycle?

No, we didn't find a cycle. The tallest FFT peak holds only 1.4% of the total power, and when we shuffled the data it was beaten by shuffled versions most of the time. The spectrum looks like noise with no peaks that stick out. In the autocorrelation, only 1 of 30 lags crossed the 95% bounds, and with 30 lags we'd expect about 1.5 by chance. So one draw tells you nothing about the next one, and there's no repeating pattern in the totals. This only covers the sum of the numbers, so it doesn't rule out a pattern in individual numbers or in the Mega Ball. A natural next step would be running the same FFT on each number's on/off sequence.

## Individual Reflections

### Ayden Chartier

I had a lot of fun working on this project, I was really interested to see if our assumptions were correct. At times it was pretty stressful trying to figure out why certain functions were not working, but in the end me and Evan were able to make it work. Although I don't play the lottery, its nice to know that it isn't blatantly skewed. This project taught me a lot about coding and let me actually put some of the things we learned in class into practice. If I were to do this project again, I would utilize github more and get more work done when me and Evan weren't physically together. I would also have started the project a bit more early so that I could expand on some of the ideas more. Before this project I had a bit of experience because I made the code that runs my engineering capstone, which is a robot that leads visually impaired people through a mall. Although I wasn't brand new I hadn't actually used most of the functions that were used in this project, so it was cool to see a different side of coding. Overall, I think this was a great project and helped me learn more.

### Evan Riney

I enjoyed doing this project, I really liked the topic we chose and that made it a lot more enjoyable. I think a big part of the enjoyment came from taking a real-world data set and coming to conclusions about the numbers. It was also interesting taking something that some people believe (the lottery having hot and cold numbers) and actually putting it to the test. Although, at times, it was difficult to figure out how to code some of the tests, once we got it to work it felt very rewarding. This was also the first dedicated coding class I have taken, so this project really helped to show myself how much I have learned over the semester. If I were to do this project again, I would definitely try to get started on each part earlier and try to finish it before the due date. I also think Ayden and I could have asked for help more (if we had started earlier) and that probably would have made the project more enjoyable. Overall, I felt this was a fun, interesting way to show everything I learned over the semester. It required skills I learned in class to complete and allowed for me to apply them to a topic I found enjoyable, making the project feel worthwhile. 


## Actions That Need to Be Completed

- [x] Pick dataset and write proposal
- [x] Rough plots
- [x] Create GitHub repo and add both of us
- [x] Clean the data
- [x] Run Q1
- [x] Run Q2 and Q3
- [x] Save final figures
- [x] Write results and conclusions for Q2 and Q3
- [x] Report and presentation

## References

[1] State of New York, "Lottery Mega Millions Winning Numbers: Beginning 2002," data.ny.gov. [Online]. Available: https://catalog.data.gov/dataset/lottery-mega-millions-winning-numbers-beginning-2002.
