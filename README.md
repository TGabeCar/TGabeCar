### Gabe // The Automator

I don't do jobs. I build the thing that does the job, then go find the next one.

My actual workday runs on an AI back office I wired together myself: agents that read the inbox at 7am, sort the work, build what they can, write the reports, and leave me a short stack of yes/no decisions. When something breaks, I don't fix it twice. I fix it, then write the rule so no agent ever makes that mistake again.

AI-first, not AI-only. The models write a lot of the code. I decide what gets built, what's allowed to touch production, and when a model is confidently wrong.

**The machine, by the numbers** (it's private, so here's the scoreboard instead)

| | |
|---|---|
| Scheduled agents on the clock | **22** (morning sweep, hourly work rounds, end-of-day report, nightly cleanup) |
| Rules the agents obey | **26** rule files, loaded on start, nearly every one written after a real mistake |
| Slash commands and skills | **25**, each one a job I got tired of explaining |
| Operator board | **73** scripts, **23** test suites. Cards, decisions, a ready queue, live status |
| Guard hooks | every tool call checked: secrets blocked, live writes wait for my yes, sends are mine |
| Commits | **1,300+** in the last month across the private repos, mostly at hours I should've been asleep |

**How it works**

- **Opus plans, Sonnet builds.** A senior model breaks the work down, cheaper models grind it out, then a fresh agent checks the result before anything is called done
- **Gates, not vibes.** Money, mail, and production move one step at a time, dry-run first, and only on my word
- **Everything leaves a trail.** Every loaded instruction, every card closed, every call an agent made on its own
- **Correct it once, it's a rule.** The system gets smarter every time it annoys me

**Stuff I've shipped in public**

| Project | What it is |
|---|---|
| [claude-code-guardrails](https://github.com/TGabeCar/claude-code-guardrails) | The guard hooks from my own setup, cleaned up for anyone. Blocks secrets, gates live tools, catches PII |
| [evalkit](https://github.com/TGabeCar/evalkit) | Unit tests for prompts. YAML suites, LLM-as-judge, and a CI gate that fails the build when quality drops |
| [mcp-sqlite-explorer](https://github.com/TGabeCar/mcp-sqlite-explorer) | Let Claude interrogate a database it physically can't write to. Four layers of read-only |
| [tokenscope](https://github.com/TGabeCar/tokenscope) | Where did all the tokens go? Terminal dashboard for Claude Code spend |
| [AIArena](https://github.com/TGabeCar/AIArena) | Blind cage match: ChatGPT vs Claude vs Gemini vs Grok vs Perplexity |
| [CandidateRanker](https://github.com/TGabeCar/CandidateRanker) | AI resume ranking with dual leaderboards (React + FastAPI) |
| [OpenClaw-SandBox](https://github.com/TGabeCar/OpenClaw-SandBox) | A self-hosted coding agent on a short leash |
| [MCPServerPlanningBuddy](https://github.com/TGabeCar/MCPServerPlanningBuddy) | Claude Code as a senior-architect planning partner |

**Things I can make a computer do:** Python · TypeScript · C# · PowerShell · FastAPI · React · .NET · Azure · Docker · Ollama · LiteLLM · Claude Code · MCP · whatever drops next week

**On the bench:** a local-first agent router, a client intake app built week by week through test gates, and a couple of things I can't talk about yet.

Automate everything. Then automate the automating.
