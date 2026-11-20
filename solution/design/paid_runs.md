# Paid runs: how each version was tested

Team PHP Security. Every Skill version below was played end to end by the competition agent (JiuwenSwarm 0.2.4b3, DeepSeek) on the local dev runner, one run at a time. A version had to complete its runs and beat the current best on the mean before it could replace it. Versions that failed early were dropped without spending more. Runs were also stopped early by our own watchdog when tokens or cost were heading over our limits; those runs have no score and are marked "stopped".

Scores are the runner's `quantitative_score` (0 to 100). Tokens per month = total model tokens ÷ months played (the token-efficiency measure).

## By version

| Version | What changed | Runs (score) | Mean of completed runs | Tokens per month | Decision |
| --- | --- | --- | --- | --- | --- |
| **v4.1** | Procedural Skills: modes, review calendar, hidden-risk ledger, one-point Energy actions first | 72.29, 60.90, 56.59, 71.84 | **65.41** (4 of 4 completed) | 1.42M to 1.56M | **Round 1 submission; final submission** |
| v4.2 | Wording fixes: explicit deadline quarter, mode slot in the note, no early turn end, one more risk cue | 47.43, 66.62; two more stopped | 57.03 | 1.30M to 1.64M | Dropped |
| v4.3 | v4.2 plus a reply-length cap | 55.12 | 55.12 | 1.43M | Dropped: the cap had no effect |
| v4.4 | No recovery mode on a weak grade | 22.25 (ended at month 24) | none | 0.90M | Dropped: a risk build-up ended the run |
| v4.7 | v4.4 plus a risk safety net | 17.73 (ended at month 23) | none | 0.85M | Dropped |
| scripts-v5 | Quarter plans from a planner script the agent calls | 20.40 (ended at month 24) | none | 0.90M | Dropped: the agent ran the script correctly, but story choices before the first review cost the promotion |
| v5.2 | Boundary cue and a pre-review window | 64.92 | 64.92 | 1.49M | Replaced by v5.4 |
| v5.4 | First review dated from the start, numeric pre-review window | 65.66, 76.88, 72.96; one stopped by an over-strict watchdog rule | **71.83** (3 completed) | 0.94M to 1.56M | Round 2 submission |
| v6.2 | Skill learning at the level limit, risk duty, trend fields in the note | 59.48; three stopped on token or cost projections | 59.48 | 1.41M | Dropped: promoted at the first review in 1 of 4 runs |
| v7.3 | Compact Skills built around one focus stat per quarter | 63.02 | 63.02 | 1.25M | Not adopted |
| v7.4 | v7.3 plus a Network cue | 26.51 (ended at month 8) | none | 0.49M | Dropped: one money-costing story choice at very low Wealth |
| v4.1 + quarterly variant | A team member's evolved quarterly plan on v4.1 | 55.78 | 55.78 | 1.53M | Not adopted: weak risk control |
| v5.4 + quarterly variant | The same evolved quarterly plan on v5.4 | 70.81, 58.60 | 64.71 | 1.00M to 1.32M | Not adopted: below v5.4 |
| v8 | v5.4 plus a money filter, an Output guard before the first review and end-of-game spending | 60.80; one stopped | 60.80 | 1.15M | Not adopted: below v5.4 |
| v5.4-lean | v5.4 with stricter output rules only: no handbook call, a few lines of thinking, notes under 300 characters | 21.65 (ended at month 24), 60.10 | 60.10 | 0.83M (24 months), 1.51M | Not adopted: thinking per action was not shorter (about 560 and 700 tokens), and neither run was promoted at the first review |
| v5.4 + one late-game rule (four candidates) | One rule each, all after the first promotion: Skill learning only while Skill is far ahead of Network and Output; keep the key project in a deadline quarter with weak risk evidence; mark the deadline quarter explicitly; clean up risk in the last two quarters | 72.68 and 66.04; 16.98 (ended at month 24); 65.10; 64.87 | 69.36; none; 65.10; 64.87 | 0.83M to 1.59M | Not adopted: none beat v5.4's mean, and the second failed in the first year, before its rule could apply |

## Official results

| Version | Released at | Automated version score (three official runs) |
| --- | --- | --- |
| v4.1 | First interim release | **71.72** |
| v5.4 | Second interim release | 57.92 |

Both are the organisers' automated scores (live play 80%, document design quality 10%, token efficiency 10%). v5.4 had the better local mean but scored about 14 points lower officially; v4.1 scored above its own local mean. Across every local and official run, v4.1 has the higher mean. That is why the final submission returns to the v4.1 Skills with every rule unchanged. The only Skill edit is a longer front-matter description in three Skills, naming what each already does (the story-option filters, the near-limit responses, the 48-month plan), and these documents are brought up to date.

## What the runs taught us

- **The first review decides the run.** Career level and wealth carry half of the ending score, and wealth comes almost entirely from salary, which rises with level. Runs promoted at the first review finished between about 65 and 77; runs first promoted a year later finished between about 47 and 63, and runs never promoted were dismissed in the second year. In every run that missed the first promotion, two or more story choices before the first review had cost Output; v4.1 already filters out options that cost Network or Output until the first promotion.
- **Risk control follows serious incidents, not the last quarters.** In our completed runs, those with a serious incident ended with a risk-control score of about half or less, and those without one ended at or near full marks, whatever they did in the last two quarters. Clearing risk at the very end did not change this, so the Skills prevent incidents throughout (the risk ledger, the risk-cue filter and laying low on current evidence) rather than cleaning up at the end.
- **Same Skills, wide spread.** v5.4 scored between 65.66 and 76.88 locally and much lower officially, with no change, and v4.1 between 56.59 and 72.29. A single run moves by about six points either way, more than any one rule we tested, so we judge a version on the mean of several runs, never on one, and prefer the version with the most consistent record.
- **Most token cost is the history the agent resends.** Input is over 99% of tokens. Tokens per month track how long the agent thinks before each action: about 600 output tokens per action gave about 1.45M per month, and about 200 gave about 1.0M with the same Skills. Our token rules therefore target thinking and reply length, not the number of game calls, which the game protocol fixes (one `observe` and one `take_action` per decision).
- **Output rules do not shorten the model's thinking.** v5.4 already asks for one line of reasoning. Stricter wording in v5.4-lean left thinking per action unchanged.
- **A rule-based bot is a weak stand-in for the model on story choices.** Our test bot plays thousands of games quickly, and on quarter-end rules it matched our policies closely. On story choices, though, it cannot read risk cues the way the model does: with v5.4's rules it completed far fewer games than our earlier bot policy (16% against 57%). So we did not take new rules from a bot search into the Skills.
- **Small, tested changes beat rewrites.** The two largest rewrites (v6.2, v7.x) used fewer tokens but lost levels, and both scored below the version they were meant to replace.
