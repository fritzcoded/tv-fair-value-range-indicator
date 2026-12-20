# Contributing

Thank you for helping to improve the indicator. You don't need to write code: a good report of a range that looks wrong is the most useful contribution.

## Report a range

Open an issue with the form "Range or alert looks wrong" and name:

- the symbol with its exchange or broker, such as `OANDA:EURUSD`, because prices differ between data feeds
- the chart's timeframe
- the time of the range's first and last bar, with the time zone
- the inputs you have changed
- what the indicator shows and what you would have expected

A screenshot helps. Before you upload it, check that it doesn't show your account name, positions or balances.

Cases like these become labelled test cases. The rules change only if an error shows up in several markets, because a rule that fixes a single chart often makes others worse.

## Suggest an idea

Open an issue with the form "Idea". Say which problem the idea solves and, if you can, name one or two charts on which it would help.

## Change the code

1. **Talk first.** Open an issue before you start on a larger change.
2. **The specification comes first.** [docs/concept.md](docs/concept.md) describes every rule. A change of a rule starts there, then follows in the script.
3. **Write for Pine Script v6.** The script uses no libraries. Put a doc block (`@function`, `@param`, `@returns`) above every function.
4. **Keep the engine copies equal.** The part between `ENGINE BEGIN` and `ENGINE END` in [src/fair_value_range.pine](src/fair_value_range.pine) is copied without changes into both files in [tests/harness/](tests/harness/).
5. **Run the tests in TradingView.** There are no tests outside of it. Add [fvr_harness.pine](tests/harness/fvr_harness.pine) and [fvr_suites.pine](tests/harness/fvr_suites.pine) to a chart with at least 12,000 bars. Each shows a table that must say PASS.
6. **Open a pull request.** Say what you changed, why, and what you measured.

Don't add market data exported from TradingView, personal data or account details to the repository. Everything in it is written in English.

## License

The project is under the [Mozilla Public License 2.0](LICENSE). By contributing you agree that your contribution is published under the same license.
