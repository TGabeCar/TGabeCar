### The Automator

Hey, I'm Gabe.

My whole job runs on agents I built. There are 22 of them on a schedule right now. One reads my email and chats at 7am and sorts everything, a few more work through tasks all day, another one writes my end of day report. Most days I just answer yes or no on things.

Took a lot of breaking stuff to get here. Every time an agent screwed something up I wrote a rule so it wouldn't happen again. There are 26 of those files now, plus hooks that stop it from touching keys or sending anything without me saying so.

I code AI-first. Claude writes most of it, I tell it what to build and catch it when it's wrong (it's wrong a lot).

Most of the good stuff is private because it's plugged into real work. 1,300+ commits in the last month, if that tells you anything. Here's what's public:

- [claude-code-guardrails](https://github.com/TGabeCar/claude-code-guardrails) - the safety hooks from my own setup, cleaned up so anyone can use them
- [evalkit](https://github.com/TGabeCar/evalkit) - tests for prompts, fails your CI if a prompt gets worse
- [mcp-sqlite-explorer](https://github.com/TGabeCar/mcp-sqlite-explorer) - lets Claude query a database without being able to write to it
- [tokenscope](https://github.com/TGabeCar/tokenscope) - shows where your Claude Code tokens (and money) went
- [AIArena](https://github.com/TGabeCar/AIArena) - ChatGPT vs Claude vs Gemini vs Grok vs Perplexity, blind
- [CandidateRanker](https://github.com/TGabeCar/CandidateRanker) - ranks resumes with AI
- [OpenClaw-SandBox](https://github.com/TGabeCar/OpenClaw-SandBox) - a self-hosted coding agent I keep on a short leash
- [MCPServerPlanningBuddy](https://github.com/TGabeCar/MCPServerPlanningBuddy) - Claude Code as a planning partner before I build anything big

Python, TypeScript, C#, PowerShell, React, FastAPI, .NET, Azure, Docker, Ollama, MCP, Claude Code.

If I have to do something twice, I'm automating it.
