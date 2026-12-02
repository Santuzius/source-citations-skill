# persistent-source-notes

An agent skill for sources in anything that lasts: links on facts, figures and prices in Markdown, Word, HTML and spreadsheets, placed only on wording the linked page states, and full references in code comments, docstrings and notebooks, with the short citation form in running text.

Written for Claude Code; the `SKILL.md` format is also read by other agents.

## Installation

Clone the repository into the skills folder of your agent, under the skill's name:

```sh
git clone https://github.com/Santuzius/persistent-source-notes-skill.git ~/.claude/skills/persistent-source-notes
```

For a single project, use `<project>/.claude/skills/persistent-source-notes` instead. Start a new session and check that `persistent-source-notes` appears in `/skills`.

## Always on

The rules apply to any written answer, so loading them on demand is not enough. In Claude Code, import the file into your user-level `CLAUDE.md` with a line of its own: `@~/.claude/skills/persistent-source-notes/SKILL.md`. Other agents: add the file to their always-on instructions.

## License

MIT, see [LICENSE](LICENSE).
