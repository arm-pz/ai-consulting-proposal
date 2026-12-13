# ai-consulting-proposal

An agent skill for AI and automation consultants: turns discovery notes into an ROI-led proposal. It sorts every pain into make money, improve quality or save time with a client quote beside each dollar figure, prices the build as a share of the year-1 return, gives each feature a "done when" test, and drafts a one-click invoice and same-day e-sign close. Drafts only. Works with Claude Code, Cursor and similar agents.

```
npx skills add arm-pz/ai-consulting-proposal
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/ai-consulting-proposal

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). It needs `python3` (standard library only) for the ROI checker.

Check it loaded: the skill `ai-consulting-proposal` appears in your agent's skill list.

## Ask it things like

- "I just finished interviews at a freight company. Turn my notes into an ROI-based proposal for the AI automation work."
- "How should I price my AI implementation so the client sees it as a bargain?"
- "I have a call next week and no discovery done. How do I structure a paid assessment first?"
- "The client said yes. Draft the invoice email and what happens next."

## What it does

1. Checks you have the client's own words, or sets up a paid assessment first with a credit toward the build.
2. Builds a pain ledger: bucket, annual value, speaker, quote or formula, and whether the number was stated, derived or assumed.
3. Runs `scripts/roi_pack.py`: no quote means no number, assumptions stay out of the headline, price is a share of the year-1 return, build order runs fastest return first.
4. Writes the proposal with the ROI first and each feature next to the figure it backs, with a checkable "done when".
5. Drafts the close: one email with the invoice and onboarding plan, and an e-signature checklist for the same day as the verbal yes.

## What it does not do

- Run the discovery or audit itself.
- Strategy decks and market pricing: use `strategy-memo`.
- Sales pages and ads: use `sales-copy`.
- Edit a proposal you already wrote: use `wordsmith`.
- Write contract or legal terms. Use your own contract or a lawyer.
- Send the email, the invoice or the contract. You do.

## Credit

The method comes from Corey Ganim ([@coreyganim](https://x.com/coreyganim)), who laid out how his team closed a large AI consulting deal: [the post](https://x.com/coreyganim/status/2128936375198310503). This skill restates it in its own words and adds a checker. His figures ($5K assessment, 30% of year-1 return, 7-day credit, three 60-minute workshops) are defaults you should change for your client.

## Nearby skills

Other proposal skills ([onewave-ai/client-proposal-generator](https://www.skills.sh/onewave-ai/claude-skills/client-proposal-generator), [consulting-proposal](https://www.skills.sh/mohitagw15856/pm-claude-skills/consulting-proposal)) write general proposals. This one is for AI and automation work priced off a return, and it refuses a dollar figure with no client quote behind it. No other GitHub repo, skills.sh listing or ClawHub skill used the exact slug `ai-consulting-proposal` when this was checked on 5 Dec 2026.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | The method, ground rules and pre-ship checklist |
| `references/proposal-outline.md` | Ledger format, proposal section order, paid assessment, close email |
| `references/example-ledger.json` | An illustrative ledger that passes the checker |
| `references/trigger-cases.md` | Should-trigger and should-not-trigger cases |
| `scripts/roi_pack.py` | `check` and `summary` for a ledger |
| `scripts/test_roi_pack.py` | Self-check: `python3 -I scripts/test_roi_pack.py` |
| `evals/evals.json` | Eight eval prompts |

## Test results (0.1.0)

- Script self-check: 28 tests pass (`python3 -I scripts/test_roi_pack.py`).
- `check_skill.py`: 0 fail, 1 warn (PyYAML not installed; 674 description characters, 85 body lines).
- Trigger cases: 11 reviewed by hand from the description, 0 executed in a live agent session.

## Licence

MIT-0. See `LICENSE`.

Part of [Skillsmith](https://skillsmith.tech).
