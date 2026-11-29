# skillz

Agent skills in the open [Agent Skills](https://agentskills.io) format. Each skill is a folder with a `SKILL.md`, so it works in Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot and any other agent that reads that format.

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI, which detects your agents and installs into each one:

```bash
npx skills add alexanderwanyoike/skillz
```

Add `--skill explain` for a single skill, or `-g` to install for your user instead of the current project.

To install by hand, copy a folder from `skills/` into your agent's skills directory, for example `.claude/skills/` for Claude Code or `.agents/skills/` for Codex.

## Skills

| Skill | What it does |
|---|---|
| [explain](skills/explain) | Turns a pull request, branch, commit or area of code into a single HTML explainer page: a one-minute summary, an analogy, before and after diagrams, how the mechanism works, a code walkthrough with permalinks, trade-offs and further reading. |
| [hldd-to-cards](skills/hldd-to-cards) | Turns a high-level design doc into cards on your planning board, one pull request each, in the order they can be built. |

### explain

Ask your agent something like "explain PR 398", "walk me through this branch" or `/explain`.

- The page comes from a fixed template, so every explainer has the same layout and works in light and dark mode on desktop and phone.
- Diagrams are mermaid, rendered at natural size and coloured from the page theme, so labels never shrink to fit the column.
- `scripts/check-diagrams.mjs` renders the page in headless Chrome and fails on diagrams that are too wide, broken, low-contrast or that make the page scroll sideways. It has no npm dependencies.
- Agents with a page-publishing tool, such as claude.ai Artifacts, publish the page. Any other agent hands you the HTML file and opens it in your browser.

Requirements: git, the `gh` CLI for pull requests, and Node 18+ with Chrome, Chromium or Edge for the diagram check.

### hldd-to-cards

Ask your agent something like "break the checkout HLDD into cards" or `/hldd-to-cards <link>`.

- Reads the HLDD, its PRD and the code the cards will touch.
- Each card is one pull request, ends in something you can check, and lists the cards it needs first. Prep work and open questions become their own cards, done first.
- Checks that every acceptance criterion in the PRD is covered, shows you the list, and creates the cards only after you agree.
- Finds the board in the project's agent docs (`CLAUDE.md`, `AGENTS.md`, `docs/agents/`) or asks.

Requirements: a tool that can read the HLDD and write to the board, such as a Notion connector.

## License

[MIT](LICENSE)
