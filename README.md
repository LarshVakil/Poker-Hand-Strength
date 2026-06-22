Poker Monte Carlo Simulator
If you play poker you already know that Pocket Aces are great and 7-2 offsuit is the worst. But what do the actual numbers look like when you run the math over millions of hands?

I built this project to answer that by running a massive Monte Carlo simulation. The code plays as many times as you want (20,000,000) hands of poker down to the river, tracking exactly how often each of the 169 possible starting hands wins and what kinds of final hands (like Flushes, Full Houses, or simple Pairs) they actually end up making when they take down the pot.

The Results
When you run the notebook, it processes the raw simulation data into a clean table sorted by win rate. Here is a look at how the top and bottom of the table shape up:

Winrate %  High Card %  Pair %  Two Pair %  3-of-a-Kind %  Straight %  Flush %  Full House %  4-of-a-Kind %  Str. Flush %  
AA       84.40          0.0    34.1        40.0           12.8         0.8      2.2           9.1            1.0           0.0  
KK       79.34          0.0    34.5        38.4           13.6         0.9      1.9           9.6            1.0           0.0  
QQ       75.51          0.0    34.4        37.3           14.0         1.5      1.8          10.1            1.0           0.0  
...
32o      29.21          0.0    28.4        38.2            9.2        13.6      4.0           6.1            0.4           0.0  
72o      28.86          0.0    33.5        40.0            9.3         6.4      4.1           6.2            0.4           0.0
