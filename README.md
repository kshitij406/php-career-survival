# php-career-survival

Team **PHP Security** (Kshitij Jha, Rutvi Patel) for the Huawei TechArena UK 2026 Career Survival Agent track.

A single JiuwenSwarm `0.2.4b3` agent (single-agent mode, `deepseek-v4-flash`) plays a 48-month career simulation through five MCP tools. Four Markdown Skills guide it; there are no scripts.

- Final submission: Skills v4.1.
- Official automated version score: 71.72 at the first interim release (live play 80%, Skill document quality 10%, token efficiency 10%).

## What's here

| Path | Contents |
| --- | --- |
| `solution/` | The submission: `manifest.json`, four Skills, and design docs |
| `solution/design/decision_report.md` | Decision approach, information used, risks, generalisation, token efficiency |
| `solution/design/skills_design.md` | What each Skill does and how the outputs combine |
| `solution/design/paid_runs.md` | Every version we played on the competition stack, with scores and lessons |
| `results/run_queue.jsonl` | One line per paid run: score, grades, promotions, tokens per month, cost |
| `tools/` | Run analyser, metrics, paid-run queue and watchdog, game logger, dev-text scanner |
| `tools/bot/` | Rule-based test bot that plays the dev game through the official MCP server (no model) |
| `tools/bot/results/` | Bot experiment summaries behind the quarter-end rules |
| `.claude/` | Claude Code subagent used as a free stand-in player, plus the hook that limits it to the game tools and the Skills folder |

## The approach in brief

Each turn the agent:

1. observes;
2. sorts the state into a mode (recover, balanced, push);
3. decides with the Skill for that decision type;
4. records a fixed 40-word note that carries the state forward.

The main lessons from our paid runs:

- **The first review decides the run.** Runs promoted at month 6 finished at about 65–77; later starters finished at about 47–63.
- **Risk control follows serious incidents,** so the Skills prevent incidents throughout rather than cleaning up at the end.
- **Run-to-run spread is about six points,** which is more than any single rule we tested.

See `solution/design/paid_runs.md` for the data.

## Notes on this public copy

- This is a cleaned snapshot, not the development repository. Development logs, the organisers' documentation and all game logs are left out.
- The bot's keyword lists and the game logger's remark phrases are emptied here because they quoted short phrases from the development dataset. The bot and logger still run, but story-option heuristics and remark parsing are inert.
- The tools expect the official participation repository under `vendor/techarena-career-sim` (not included). `.mcp.json` uses paths relative to the repo root.
- `solution/presentation.mp4` (the video) is not included.

## Licence

MIT, see `LICENSE`.
