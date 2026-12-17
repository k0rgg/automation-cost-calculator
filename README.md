# Automation Cost Calculator

Estimate how one workflow uses **Zapier tasks**, **Make credits** and **n8n executions**, then compare the totals with the plan limits and fees you enter.

- **Live:** https://k0rgg.github.io/automation-cost-calculator/ (English) · [한국어](https://k0rgg.github.io/automation-cost-calculator/ko.html)
- **Access:** Free. Runs in your browser, no account or sign-up. Inputs are not sent anywhere.
- **Maker:** Vox Light

## What it counts

| Input | Zapier | Make | n8n |
|---|---|---|---|
| Workflow starts | — | 1 trigger run each | 1 execution each |
| Empty polls (no new data) | not billed | 1 trigger check each | not billed |
| Downstream steps | 1 task each | 1 operation each | included in the execution |

Example: polling every 15 minutes for 30 days gives 120 runs and 2,760 empty polls. With one downstream step per run, the result is **120 Zapier tasks, 3,000 Make credits and 120 n8n executions**.

## Limits

- Uses standard, non-AI operations. Special task rates, AI tokens, runtime charges and overage pricing are not included.
- Plan limits and fees are whatever you type in. The page does not fetch current prices.
- Metering rules were checked on 2026-12-12 against the official [Zapier](https://help.zapier.com/hc/en-us/articles/8496196837261-How-is-task-usage-measured-in-Zapier), [Make](https://help.make.com/operations) and [n8n](https://docs.n8n.io/build/understand-workflows/understand-executions.md) documentation.

## Files

- `index.html` — English page
- `ko.html` — Korean page
- `automation-cost-model.js` — usage and plan comparison logic
- `automation-cost-app.js` — form handling
- `automation-cost.css` — styles

A separate multi-workflow planner and private plan reviews are paid offerings linked from the page. The calculator itself is free and complete on its own.
