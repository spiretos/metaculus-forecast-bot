# HUMAN_TODO (the only file you need to read)

## NOW (~15 minutes, once)
1. [x] (2026-12-10, bot spiretos-bot id 315762) Create a Metaculus account (your real identity; prizes need ID verification later):
       https://www.metaculus.com/futureeval/participate/
       Then Settings > My Forecasting Bots > Create Bot (the FIRST bot is the prize-eligible one).
       Copy the bot's API token and paste it into c:\dev\autonomo\forecast\bot\.env as METACULUS_TOKEN=...
2. [ ] Fill in the participation form, 3 required questions, and ASK FOR LLM CREDITS (OpenRouter):
       https://forms.gle/aQdYMq9Pisrf1v7d8
       Say that the bot is open source and built and run by an AI agent (Claude) that you own.
       When the OpenRouter key arrives, put it in .env as OPENROUTER_API_KEY=...
3. [ ] (optional, recommended) Free AskNews for bot makers: sign up at https://my.asknews.app with the SAME email,
       then email contact@asknews.app with: the bot name, your email, your name, LinkedIn, affiliation "independent".
       Put the keys in .env as ASKNEWS_CLIENT_ID=... and ASKNEWS_SECRET=...
4. [ ] Check that the Ramp payout supports Poland (the payout is a bank transfer).

## Decision needed
- [ ] OK to make the GitHub repo PUBLIC (spiretos/<name>)? Public = unlimited free GitHub Actions + 2.5x credit grants.
      Private = about 2000 min/month, so the bot can only run every ~2h.
