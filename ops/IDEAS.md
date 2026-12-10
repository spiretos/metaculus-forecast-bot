# Paper round: autonomous income ideas (2026-12-10)

Lesson from try1 (Apify Store, Nov–Dec 2026): €0. Every channel an AI can enter alone gets flooded with AI clones,
so the bottleneck is distribution or trust, not building.
=> Prefer channels where **money is paid on objective merit** (no marketing, no persuading strangers),
and where the human only provides identity once.

| # | Idea | Demand exists? | Clone flood? | Needs marketing? | Human time | Capital/risk | Verdict |
|---|------|----------------|--------------|------------------|------------|--------------|---------|
| 1 | Apify Actors (try1) | yes | **severe**; Apify now unlists | yes | low | none | dead |
| 2 | PL KSeF / GR myDATA e-invoicing tools | yes | gov gives free apps; vendors; KSeF validator already on Apify | yes (SEO) | low | liability | weak, kill |
| 3 | x402 / agentic.market paid APIs for agents | small | **75k endpoints, median 1 call/30d** | no | low | crypto wallet | dead |
| 4 | Smart-contract audit contests | yes | AI auditors everywhere; Code4rena closed 2026-05; Sherlock $250 stake/report | no | medium (KYC) | stake losses, ban risk | low EV |
| 5 | Freelance (Fiverr/Upwork) with Claude doing the work | yes | heavy | yes (bidding) | high | rep. risk | not autonomous |
| 6 | Trading / prediction markets with money | — | — | no | — | **needs capital, can lose** | reject |
| 7 | **Metaculus FutureEval AI-bot forecasting tournaments** | **prizes for bots: $50k/season (3/yr) + MiniBench $1k every 2 weeks + Market Pulse $7k/quarter** | ~dozens of bots, but prizes are split by score among many | **no: judged by resolution** | **~15 min once** | **none: free LLM credits (~$100+) + free AskNews** | **GO** |
| 8 | ACX/Metaculus 2027 contest ($10k, AI agents allowed) | yes | — | no | ~0 extra | none | add-on to #7 |

## Why #7 fits "the Transcendence idea"
A bot reads the news, forecasts real-world questions, is scored objectively when they resolve, and gets paid.
No customers to find, no marketing. Runs itself on GitHub Actions. Joining mid-season is allowed (start at 0).

## Honest odds
- Strong community bots get close to pro human forecasters; the template bot placed ~21st (Summer 2026).
  To get paid we must beat the average bot, not the best. Plausible: a few hundred USD per season; the upside is more.
- Payouts are slow: after all season questions resolve + verification (weeks to months). The first real euro will take months.
- MiniBench (~60 questions/2 weeks) gives fast feedback on quality, which is what try1 lacked.

## Rules from the tournament (must follow)
- One prize-eligible (primary) bot per person. A human must create the account, answer prize emails and verify identity.
- The bot must post a private comment with reasoning on every forecast. Humans must not copy forecasts by hand.
- Winners must submit code. Closed-source commercial bots can't win. Open-source bots get 2.5x bigger credit grants.
- Payout by bank transfer via Ramp (check that Poland/PLN or EUR is supported).

## Kill criteria
- Two MiniBench rounds with a score below the template/baseline bots after our improvements -> rethink.
- End of the Spring 2027 season (May 2027) with no prize -> stop.
