# Edge Hunt

A research engine built to kill trading strategies before they cost real money.

**Status:** research complete. The engine and data are private.

## The idea

Most strategies that look good in a backtest are luck. Edge Hunt generates a very large number of candidate strategies and puts them through several filter stages in a row. A strategy only counts if it survives every stage.

## The result

- **52.1 million strategies tested.**
- **None survived every stage.**

That negative result is the point. The pipeline stopped overfitted ideas from reaching a live account, which is the same discipline as walking away from an investment that only works in the best case.

## What is not in this repo

No strategy generator, filter design, market data or candidate strategies.
