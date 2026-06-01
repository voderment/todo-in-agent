# Contributing

Issues and pull requests are welcome.

## Guidelines

- Keep the skill focused on turning deferred agent discussions into prompt-backed todos.
- Prefer concise workflow guidance over broad project-management advice.
- Do not add external dependencies unless they are clearly necessary.
- Keep `todo-in-agent/SKILL.md` self-contained and easy for an agent to load.
- Run the Codex skill validator after changing the skill:

```bash
python3 /Users/changxin/.codex/skills/.system/skill-creator/scripts/quick_validate.py todo-in-agent
```

If your environment stores Codex system skills elsewhere, run the equivalent `quick_validate.py` script for your installation.
