Poker Monte Carlo Simulator
If you play poker you already know that Pocket Aces are great and 7-2 offsuit is the worst. But what do the actual numbers look like when you run the math over millions of hands?

I built this project to answer that by running a massive Monte Carlo simulation. The code plays as many times as you want (20,000,000) hands of poker down to the river, tracking exactly how often each of the 169 possible starting hands wins and what kinds of final hands (like Flushes, Full Houses, or simple Pairs) they actually end up making when they take down the pot.

The Results
When you run the notebook, it processes the raw simulation data into a clean table sorted by win rate. Here is a look at how the top and bottom of the table shape up:

| Hand | Winrate % | High Card % | Pair % | Two Pair % | 3-of-a-Kind % |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **AA** | 84.40 | 0.0 | 34.1 | 40.0 | 12.8 |
| **KK** | 79.34 | 0.0 | 34.5 | 38.4 | 13.6 |
| **QQ** | 75.51 | 0.0 | 34.4 | 37.3 | 14.0 |
| *...* | | | | | |
| **72o** | 28.86 | 0.0 | 33.5 | 40.0 | 9.3 |
