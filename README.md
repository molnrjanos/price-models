
# Price models: interactive practice lab

An interactive, browser-based lab for the second practice session of my Finance master's course on price models: **market microstructure, arbitrage and stochastic processes**. There are ten small models: you move a slider or press a button and the simulations, charts and statistics update straight away.

I built it to understand the material by rebuilding it myself, and to have something I can open before an exam and play with instead of rereading notes.



---

## What's inside

| # | Tab | What you can explore |
|---|-----|----------------------|
| 1 | **Bid-ask bounce** | Why trade prices show a negative first autocorrelation (−0.5 when the fair price is constant), and why one-minute returns have a comb-shaped distribution because of the tick size |
| 2 | **Non-synchronous trading** | How stale closing prices create fake "predictive" correlation, and the Epps effect: measured correlation collapses at high sampling frequencies |
| 3 | **Bookmaker** | Fair odds vs a stake-proportional book with a margin; how a balanced book removes the bookmaker's risk over a whole season |
| 4 | **Lottery tickets** | Certainty equivalent and risk premium with power utility; why risk disappears with independent draws but not with one common draw |
| 5 | **Risk-neutral q** | One-step replication with shares and bonds, why the real-world probability p does not matter, and Arrow prices in a three-state economy |
| 6 | **Forward price** | Cost of carry with dividends, cash-and-carry arbitrage tables, and a small game where you play the arbitrageur |
| 7 | **Random walk & casino** | Gambler's ruin (win probability B/(A+B), expected length A·B), and which transformations of a random walk stay martingales |
| 8 | **Martingale lab** | Multiplicative wealth: a process can be a martingale while almost every path goes to zero. Extra: betting systems (doubling, d'Alembert, Paroli) |
| 9 | **Exam: Markov? Martingale?** | 14 processes to classify, each checked with a simulated martingale test and a Markov test that compares futures with different pasts |
| 10 | **Stopping time** | Step through a path and see which rules can be applied without looking into the future; test the optional stopping theorem; a 10-question quiz |

Every tab ends with a short task that guides you through the key experiment.

## How to use it

No installation, build step or server is needed. It is a single HTML file.

- **Online:** open the live demo link above.
- **Locally:** download `index.html` and double-click it. It needs an internet connection the first time, because the chart library and fonts load from a CDN.

## Built with

- Plain HTML, CSS and JavaScript (no framework)
- [Chart.js 4.4.1](https://www.chartjs.org/) for the charts, loaded from cdnjs
- Inter and Source Serif 4 fonts from Google Fonts
- All simulations (random walks, GARCH, binomial models, Kolmogorov–Smirnov test and so on) are written from scratch in the page's script

## Notes on the models

- All random draws are fresh on every run, so simulated numbers change slightly each time. Theoretical values are shown next to them for comparison.
- The Markov test in tab 9 uses 20,000 simulated paths and a Kolmogorov–Smirnov comparison, so selecting a process takes about a second.
- Several tabs include "extra" sections that go beyond the original exercises.

## Acknowledgement

The exercises follow the structure of a practice session from my price models course at Eötvös Loránd University (ELTE). The code, English text and extra sections are my own work. This is an independent study project, not official course material.

## Related

- *Returns, time series, indices: practice lab*, page 1 of the same series (add the link once it is published)

## License

Code released under the [MIT License](LICENSE).
