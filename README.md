# Jayson Qin

Applied AI engineer in Vancouver, BC. I put AI agents in front of real users, then fix what breaks.

**[Portfolio and case studies](https://jaysonqin-dev.github.io)** · [LinkedIn](https://www.linkedin.com/in/jaysonqin/)

## In real use

- **[An AI analyst for a product R&D team](https://jaysonqin-dev.github.io/work/team-agent.html)**, built in Copilot Studio with tools for Smartsheet, Power BI and Snowflake. About five leaders have used it since September. By my estimate, a leadership report that took two to three days now takes about half a day.
- **[My own analyst agent](https://jaysonqin-dev.github.io/work/personal-agent.html)**, used daily: about 200 rules, built up from real corrections.
- **A document-extraction pipeline** in Power Automate that saved at least ten minutes per run, about 70 runs a quarter (my estimate). It has been paused since December, when the environment's hosted AI capacity ran out.

## What broke, and what I changed

- A write reported success but saved two picklist values as one. I had logged the correction several times, but an older line in the instructions still allowed the old format. Replacing that line fixed it.
- A search returned about a hundred hits at most, and the agent reported 7 matching records when there were more than 65. It now has to check that a result is complete before reporting a count.

[More failures and the rules they produced](https://jaysonqin-dev.github.io/work/team-agent.html#learned)

## Open source

| Repository | What it shows |
| --- | --- |
| [extraction-agent-demo](https://github.com/jaysonqin-dev/extraction-agent-demo) | Is a model swap safe, and will the step survive failures? A parity gate and cost model, plus an HTTP service with retries, circuit breaker, budget guard, fallback, idempotent jobs and dead-letter replay. 314 tests with fault injection; no live model has been run. |
| [agent-playbook](https://github.com/jaysonqin-dev/agent-playbook) | An evaluation harness that diffs two runs to show what a change fixed and what it broke, a weekly monitor, and the lessons behind them. 99 tests. |
| [agent-tool-safety](https://github.com/jaysonqin-dev/agent-tool-safety) | Safe writes for tool-using agents: risk tiers, dry-run, approval bound to the exact plan, tamper-evident audit log, undo. 138 tests. |
| [bookmark-organizer](https://github.com/jaysonqin-dev/bookmark-organizer) | Marksly: a Chrome extension that finds misfiled bookmarks with an 8 MB on-device model. [Live demo](https://jaysonqin-dev.github.io/lab/marksly-demo.html). |

All data in these repositories is synthetic.

## Try it in the browser

- [Eval lab](https://jaysonqin-dev.github.io/lab/eval-lab.html): read the diff between two agent runs, and find the case that quietly got worse.
- [Learning loop](https://jaysonqin-dev.github.io/lab/learning-loop.html): judge which corrections should become rules for an agent.

Contact details are on the [portfolio](https://jaysonqin-dev.github.io).
