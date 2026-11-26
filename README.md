# AI Safety SDLC Skill

A Claude skill that runs the AI safety checklist on an AI feature or agent at any phase of the
development life cycle and produces the document that phase needs.

| Phase | What the skill produces |
|---|---|
| 1 Define | Intake safety card: risk tier, owner, AI vs. human decisions, pass/fail thresholds |
| 2 Data | Data map: every input marked trusted or untrusted |
| 3 Design | "Safety" section for the design doc: permissions table + threat model |
| 4 Build | Code-review safety notes by file and line |
| 5 Evaluate | Eval plan with real test cases and a CI gate |
| 6 Launch | Go/no-go table: thresholds vs. measured results |
| 7 Monitor | Metrics spec with alert levels |
| 8 Incident | Post-mortem entry + the new regression test case |

Every run ends with **Ready / Ready with gaps / Blocked**, gaps ranked by severity, and what the
next phase will need.

## Install

**Claude apps (claude.ai, desktop, mobile):** download `ai-safety-sdlc.zip` from this repo, then
upload it under Settings → Capabilities → Skills.

**Claude Code:**
```
git clone https://github.com/swetha-8219/AI-Safety-skill-for-SDLC
cp -r AI-Safety-skill-for-SDLC/ai-safety-sdlc ~/.claude/skills/
```

## Try it
- "Run AI safety on this design doc"
- "We want to use an agent to auto-pay vendor invoices. Do the intake."
- "Is this agent ready to launch? Here are the eval results."
- "Customer got a wrong tax figure. Do the incident review."

## Related
Pairs with [AI Safety Seatbelt](https://github.com/swetha-8219/ai-safety-seatbelt), which provides
the injection tripwire, grounding checks, approval gate and evals the checklist calls for.

Contributions welcome: open an issue or PR with checklist items, phase templates, or examples.

## License

MIT. See [LICENSE](LICENSE).
