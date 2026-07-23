# Bet Calculator

A desktop bet calculator built with Python's standard library (Tkinter). Three tools in one window:

- **Odds & Payout** — enter a stake and odds in decimal, American, or fractional format; get the payout, profit, and the odds converted to the other two formats.
- **Parlay** — combine any number of legs (each in any odds format) into a single accumulator and see the combined odds, payout, and profit.
- **Arbitrage** — enter odds for two or more outcomes (e.g. from different bookmakers) and get the implied market percentage, whether an arbitrage opportunity exists, and how to split a total stake across outcomes for a guaranteed profit.

## Running

Requires Python 3.9+ with Tkinter (bundled with most Python installs; on Debian/Ubuntu install `python3-tk` if `import tkinter` fails).

```
python3 main.py
```

## Tests

```
python3 -m unittest discover -v tests
```
