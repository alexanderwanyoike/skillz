---
name: hldd-to-cards
description: Turns a high-level design doc (HLDD) into cards on the project's planning board (such as Story, Bug or Tech Debt), each one small enough for a single pull request reviewed in one sitting, ordered so every card can start once the cards it needs are done. Use when the user asks to break an HLDD, design doc or feature into cards, tickets or tasks, or types /hldd-to-cards.
license: MIT
compatibility: Needs a tool that can read the HLDD and write to the planning board, such as a Notion connector.
---

# hldd-to-cards

Read one HLDD and the PRD it belongs to, agree a list of cards with the user, then create them on the board.

## Inputs

- The HLDD, as a link or a page name. Fetch it in full.
- Its feature and PRD. Follow the HLDD's links. The PRD's acceptance criteria (for example a "Done when" list) are what the cards must deliver together. If there is no PRD, check coverage against the HLDD and tell the user.
- Where the cards go. Look in the project's agent docs first (`CLAUDE.md`, `AGENTS.md`, `docs/agents/`). If nothing says, ask the user once. Fetch the board's schema before you write, and use its real property names, card types and statuses.
- The cards already there. Query the board for cards linked to this feature, so you never create one twice.
- The code. Read the files each card will touch, and the project's glossary and decision records, so card titles use the project's own words and respect its decisions.

## What a good card is

- **One pull request.** Small enough to review in one sitting. If it needs "and" in the title, it is probably two cards.
- **Ends in something you can check.** A test that passes, a screen that shows the new thing, a command that now works. Not "add the class"; "the settings page shows the saved theme".
- **Prep work is its own card.** A rename or refactor the design needs first is done before the cards that rely on it.
- **Open questions go first.** If the HLDD leaves a question open, make a small card that answers it, first, and say what waits on its answer.
- **Covers the work.** Every part of the HLDD that asks for work is covered by at least one card. Background, alternatives and out-of-scope items get no card. Nothing goes beyond the HLDD except the prep work it needs.
- **The right type.** A story for new behaviour, tech debt for prep work, a bug only when the design fixes something broken. Use the board's own names for these.

## Workflow

1. Read everything in Inputs.
2. Draft the cards. For each, give the title, the type, the cards it needs first, and one line on what it delivers. Mark cards that already exist on the board.
3. Check coverage. List each acceptance criterion with the card numbers that deliver it. Flag any criterion with no card, and any card that delivers none.
4. Show the user the numbered list and the coverage list. Ask whether the size feels right, the order is right, and anything should be split or merged. Change it until they say yes. Create nothing before that.
5. Create the new cards in order, cards with no prerequisites first, so later cards can link to real ones. Set the type, the feature relation if the board has one, and the first status in the board's workflow (for example To do). Leave PR and other link fields empty. If the board has a dependency property, set it too; otherwise the links in "Needs first" are the only record.
6. Report back with a link to every card, in order, and name any card that failed to create.

Never edit the HLDD or PRD. If you find a gap or a contradiction in them, tell the user and let them decide.

## Card body

```md
## Why
One or two sentences, and a link to the HLDD section this comes from.

## What to build
What the person or the system can do once this lands. Behaviour, not a file list.

## Done when
- [ ] Something you can check
- [ ] Something you can check

## How to test
The test that proves it (the one to write first, if the project works
test-first), and what to check by hand.

## Needs first
Links to the cards that must be done before this one, or "Nothing, can start now".
```

## Writing

- Plain, short sentences. One idea each. No jargon the project's glossary does not use.
- Name things the way the HLDD and the glossary name them.
- No file paths in "What to build"; they go stale. They may appear in "How to test".
