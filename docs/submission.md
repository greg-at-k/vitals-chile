# Vitals Chile

**How is Chile’s economy performing across growth, inflation, fiscal health and external markets?**

## Dashboard

The [seven-indicator view](http://localhost:8501/?view=assignment) covers real GDP growth, headline inflation, the policy rate, general government balance, gross general government debt, copper and CLP/USD. The historical charts open at 2010.

To open the view locally, install `requirements.txt` and run `python -m streamlit run streamlit_app.py` from the repository root, then follow the link above. For a screenshot that matches the verification table, set `VITALS_LOCAL_DATA=1` and use the dataset from [commit c4934df](https://github.com/greg-at-k/vitals-chile/blob/c4934df/data/dashboard.json).

## Prompt

These excerpts are from my conversation with ChatGPT Codex. I began with the assignment instructions and narrowed the submission after building a broader dashboard for personal use.

> Choose one country whose economy you would like to monitor. Use ChatGPT Codex, Claude Code, or another AI coding agent to build a dashboard that helps answer your question and updates automatically as new data become available.

> I want to do it for Chile.

> Govt balance and govt debt -- I want both

> actual versus implied would be great. The Real exchange rate concept is difficult to grasp and I think showing a curve with the CLP/USD series (which will be very familiar for any chilean) is good to anchor the discussion.

I also asked for short chart explanations and agreed to the seven indicators above for the submission. The assignment specified primary sources, units, frequency, latest observation dates, and exchange-rate conventions. It asked for a scheduled refresh, a separate successful refresh timestamp, and a source check for each series.

## Verification

The [source checks](submission-verification.md) compare the saved dashboard values with official observations and show how the implied exchange rate was recalculated. The [successful GitHub Actions run](https://github.com/greg-at-k/vitals-chile/actions/runs/44161248332) ran the checks and published the dataset on **17 November 2026 at 19:42:55 UTC**. The workflow also runs weekly.
