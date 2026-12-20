# STATE: autonomo/forecast (try2)
Started 2026-12-10. Goal: autonomous income. Chosen bet: Metaculus FutureEval AI-bot tournaments (see ops/IDEAS.md).

## Plan
1. Human: accounts and keys (ops/HUMAN_TODO.md).
2. Bot = Metaculus template (forecasting-tools) + improvements: a strong reasoning model, an ensemble with median aggregation,
   better research (AskNews + base rates), calibration guardrails (no extremes on low information).
3. Test on bot-testing-area, then MiniBench (fast feedback every 2 weeks), then the current Fall season (mid-season join is allowed),
   then the January 2027 season ($50k).
4. Track the score of each MiniBench round in ops/metrics. Compare with the template and baseline bots.

## Status 2026-12-10
- Template cloned (upstream = Metaculus/metac-bot-template), deps install OK (uv). Blocked on keys from the human.
- Smoke test OK (2026-12-10): 10 forecasts in bot-testing-area. Real OpenRouter cost $0.012/question (haiku-5.5 x5 + perplexity/sonar research).
- Fall season (id 33121, $50k): forecasting ends 2027-01-06. Questions arrive every ~3h and stay open only ~3h
  => the bot must run every ~20 min => GitHub Actions (public repo) is needed.
- MiniBench (id 33204): the current round stopped taking forecasts on 12-02 and closes 12-18. The next round is expected after that.
- Estimated cost: ~8 q/day x $0.012 = ~$3/month. There is room for a stronger model.
- 2026-12-10: public repo github.com/spiretos/metaculus-forecast-bot. Secrets set. Weekly review enabled (REVIEW_BOT_ENABLED=true).
  The tournament workflow runs every 20 min. The Metaculus Cup schedule is off.
- 2026-12-11: GitHub scheduled triggers NEVER fire on this repo (even a */10 heartbeat test did nothing for 50 min; no GitHub incident).
  Workaround: the tournament workflow chains itself (its last step dispatches the next run via GITHUB_TOKEN). It runs in the
  environment "pace" (30-min wait timer, holds no runner) => one run about every ~33 min. Questions stay open ~3h, so that is enough.
  If the chain breaks: `gh workflow run run_bot_on_tournament.yaml -R spiretos/metaculus-forecast-bot`.
- 2026-12-11 08:00: first real tournament forecast (q 46942). About 3 questions were missed overnight.
- 2026-12-12: research switched to AskNews (single API key, secret ASKNEWS_API_KEY; the wallet has $15 of free credit, and the free-tier request was emailed).
  Smoke test: 10/10 forecasts, news found for each question.
- 2026-12-12 IMPROVEMENTS v1: (1) a time-context block (today, close and resolve dates with days left) replaces the bare date
  (fixes the "10 days vs 2 days" error); (2) a 5-model ensemble (sonnet-5.5, gpt-5.6-luna-pro, deepseek-v4.1-flash, haiku-5.5,
  gpt-5.6-luna), one model per prediction, median aggregation (library); (3) a base-rate step in the binary prompt;
  (4) a budget guard: under $3 left on OpenRouter, sonnet is swapped for haiku.
  Measured: ~$0.05/question on test questions (long numeric/MC ones). Load is ~4 season q/day + MiniBench (~60 per 2 weeks).
  Expect about $8 until the season ends on 2027-01-06. Balance after tests: ~$8.3.
- 2026-12-20 CHECK: the chain is healthy (369 ok runs since 12-12). GitHub schedules now fire too (the review ran on schedule 12-15); duplicates get cancelled by concurrency.
  Season: 34 questions forecast, 2 scored: q47041 +25.3 spot peer, q46942 -26.0. Rank 540/1134 (noise; too early).
  MiniBench round: 60/60 forecast, none scored yet. OpenRouter: $6.24 used, $3.76 left; the budget guard (<$3) is about to switch to the cheap ensemble.
  Note: bot-review on Windows needs PYTHONUTF8=1 (cp1252 crash when it writes the json).
- 2026-12-20: the human topped up OpenRouter (account total credits 20) and raised the key limit to 15 => $8.76 left for the bot, enough to 2027-01-06.
