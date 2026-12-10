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
