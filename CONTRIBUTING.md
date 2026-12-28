# Contributing — Let's Build This Together

[中文版](CONTRIBUTING.zh-CN.md)

This project is not meant to be maintained by one person alone.

Trading is a craft learned in public: one trader notices a pattern, another finds its failure case, a third turns the lesson into cleaner code. These indicators started as one person's working tools. They will become better — more honest, more robust, more useful — if the people who actually trade with them help shape what comes next.

**If you trade, code, test, translate, or simply have a good sample to share, you are warmly invited to take part.**

## Ways to contribute

- **Improve the logic** — refine a setup, fix a bug, reduce false signals, or make a module easier to read and maintain.
- **Share trading samples** — post chart examples with the symbol, timeframe, settings, and what happened next. Failure cases are just as valuable as winners; they are how the filters get smarter.
- **Bring backtest or forward-test notes** — sample size, market, timeframe, fees/slippage assumptions, and the conditions where a setup worked or broke down.
- **Expand the toolbox** — propose a new module or indicator, or adapt an existing idea to a market or timeframe you know well.
- **Improve the docs and translations** — clearer explanations, better examples, and READMEs in more languages help the next trader get started.
- **Report issues** — a clear bug report with a screenshot and your settings is a real contribution, even without code.

## Ground rules

1. **Evidence over hype.** Explain *why* a change should help and show samples where you can. No profit guarantees, no cherry-picked screenshots presented as proof.
2. **No hidden repainting.** If a signal uses future information or changes after the bar closes, say so explicitly. `request.security` calls must not use lookahead to peek at unfinished higher-timeframe bars.
3. **Keep it readable.** Small, focused changes with clear names and comments are easier to review and merge than one giant rewrite. For large changes, open an issue first so we can discuss the direction.
4. **No secrets, ever.** Never commit API keys, webhooks, account details, or private subscription links.
5. **Respect each other.** We are here to learn from one another — critique ideas and code, not people. Credit the work you build on.

## How to submit

1. Fork the repository and create a branch for your change.
2. Make your change and test it in TradingView's Pine Editor (note the symbol and timeframe you tested on).
3. Open a pull request describing what changed, why, and how you tested it. Screenshots or samples are very welcome.
4. Not sure yet? Open an issue or a discussion first — questions and half-formed ideas are welcome too.

## How review works

Every submission is reviewed before it can be merged — including an AI-assisted first pass that checks for hidden repainting, secrets, spam or promotional links, and whether the change is supported by samples or a clear explanation. The maintainer makes the final decision.

Contributions that are correct and genuinely helpful will be merged and credited, and the project will be upgraded with them. Low-quality, off-topic, or promotional submissions may be closed without merging — that is not personal, it is how the signal stays clean. If your idea is not merged, you are still welcome to keep developing it in your own fork.

By contributing, you agree that your contribution is licensed under the MIT License, the same license as this project.

---

*One person can write an indicator. A community can turn it into a craft. Thank you for helping these tools — and each other — get better.*
