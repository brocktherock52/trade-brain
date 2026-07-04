<p align="center"><img src="assets/banner.svg" alt="Trade Brain" width="100%"></p>

# Trade Brain

Forensic analytics on my own trading history. The numbers behind the comeback.

> **Status:** Ongoing. **Code:** private (raw account data). **This repo:** the public overview.

## What it does

- Imports every real fill from brokerage history and rebuilds the book trade by trade.
- Attributes results honestly: was each loss direction, sizing, timing, or tilt?
- Outputs the rules that the live systems now enforce: position size caps, cooldown windows, kill switches.

## The finding

After a large public drawdown, the forensics were unambiguous: the losses came from position size and revenge sequences, not from picking direction badly. Direction was roughly fine. Sizing under emotion was the leak. Every trading system I run now is built around that finding, which is why they all lead with risk gates instead of signals.

## How it works

<p align="center"><img src="assets/flow.svg" alt="Pipeline" width="620"></p>

## Stack

Python, brokerage data export, pandas-style analysis, report generation.

## Disclaimer

Personal research and education only. Nothing here is financial advice, and nothing sells signals.

## Why the code is private

It contains raw account history. The conclusions are public; the account data is not.

---

Part of [BDP Industries](https://github.com/brocktherock52/ventures) &#183; Full story at [brockpivec.com](https://brockpivec.com)
