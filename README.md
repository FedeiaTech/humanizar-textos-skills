# skills

Personal agent skills. Each folder holds one skill (`SKILL.md` at its root).

| Skill | What it does |
|-------|--------------|
| `humanizar-textos` | Writes or edits Spanish text so it does not sound AI-generated. Includes a mode for editing the owner's drafts and a detector mode. |

## Upload to claude.ai

Zip the skill folder (the folder itself must be at the root of the ZIP), then go to Customize > Skills > "+" > Create skill > Upload a skill.
The folder name must match the `name` field in `SKILL.md`.

## Notes

- `humanizar-textos` extends the pattern list with ideas from [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) (MIT). The text is rewritten in Spanish, not copied.
- The repo is private because the skill mentions the owner's business.
