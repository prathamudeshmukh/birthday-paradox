# Birthday Paradox

Imagine you're in a room with 22 other people. How likely is it that at least two of you share a birthday?

**[Make your guess in the interactive essay →](https://birthday-paradox-lovat.vercel.app/)**

[![Opening screen with 23 illustrated people and a slider for guessing the probability of a shared birthday](docs/preview.png)](https://birthday-paradox-lovat.vercel.app/)

## Explore the five chapters

1. [Take a guess](https://birthday-paradox-lovat.vercel.app/#guess) and compare your estimate with the exact probability.
2. [Fill the room](https://birthday-paradox-lovat.vercel.app/#room) one person at a time. Select a face to find its birthday on the calendar. A shared date turns vermilion.
3. [Find the hidden pairs](https://birthday-paradox-lovat.vercel.app/#pairs) by switching between **You & anyone** and **Any two people**. Watch how many lines appear without adding a single person.
4. [Work backwards](https://birthday-paradox-lovat.vercel.app/#math) to see how the chance of keeping every birthday distinct shrinks with each arrival.
5. [Simulate a million rooms](https://birthday-paradox-lovat.vercel.app/#experiment) and compare the observed match rate with the theoretical curve.

Try running 100 rooms twice with the same group size. How much do the results differ? Now repeat with a million rooms.

## Why the odds change so much

With 23 people in the room, there are two questions you can ask.

| Question | Pairs to check | Probability |
| --- | ---: | ---: |
| Does anyone else share your birthday? | 22 | 5.86% |
| Does any pair share a birthday? | 253 | 50.73% |

The second person creates one pair. The third creates two more. By the time the 23rd person arrives, the room has **1 + 2 + … + 22 = 253 pairs**. A match between any two strangers counts, even if your own birthday is unique.

### Calculating the probability

Adding the probabilities of all 253 matches would count some rooms more than once. Instead, calculate the chance that every birthday is different.

The first person can have any birthday. The next must avoid one day. If both birthdays are different, the third person must avoid two days. Continue until the last person arrives.

$$
P(\text{all different}) = \frac{365}{365} \times \frac{364}{365} \times \cdots \times \frac{343}{365} \approx 0.4927
$$

Everything else includes at least one match. For a group of $n$ people, where $1 \le n \le 365$,

$$
P(\text{at least one match}) = 1 - \prod_{k=0}^{n-1} \frac{365-k}{365}
$$

| People | Possible pairs | Chance of at least one match |
| ---: | ---: | ---: |
| 23 | 253 | 50.73% |
| 41 | 820 | 90.32% |
| 57 | 1,596 | 99.01% |

The model treats birthdays as independent and equally likely across 365 days. It ignores birth years, February 29 and seasonal variation. With 366 people, a shared date is guaranteed under these assumptions.

## How the simulation works

Each simulated room draws random days until a birthday repeats or everyone has a distinct birthday. A room contributes at most one match to the tally, even if several people would share a birthday.

For 100 and 10,000 rooms, each square represents one room. At one million, each square represents 100 rooms and its vermilion fraction shows how many had a match. The graph tracks the cumulative match rate against the dashed theoretical value. Random runs vary, so the line can move away from the expected value before settling closer.

## Run locally

Clone the repository and open `index.html` directly in a browser. The essay works offline and requires no dependencies, build step or API keys.

```sh
git clone https://github.com/prathamudeshmukh/birthday-paradox.git
cd birthday-paradox
```

If you prefer to serve the page locally, run `python3 -m http.server 8000` in the project directory and open [localhost:8000](http://localhost:8000).

## Implementation and deployment

The entire application lives in [index.html](index.html). Inline SVG draws the portraits. CSS Grid lays out the calendar. JavaScript draws the pair network, simulation and charts with the Canvas API.

| Function | What it does |
| --- | --- |
| `prob(n)` | Calculates the probability of at least one shared birthday. |
| `room(n)` | Links the illustrated people to calendar dates. |
| `network(n)` | Draws the pairs relevant to the selected question. |
| `simulate(amount)` | Processes random rooms in batches and updates the running rate. |
| `curve(n)` | Plots the theoretical probability and highlights the chosen group size. |

The [live site](https://birthday-paradox-lovat.vercel.app/) runs on Vercel as a static page. To deploy your own copy, import a fork into Vercel, use the repository root as the project directory, select **Other** as the framework and leave the build command empty.
