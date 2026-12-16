# Clafer skills

v0.6.1

Agent skills for modeling in [Clafer](https://github.com/gsdlab/clafer), a lightweight modeling language for structure and behaviour.

| Skill | What it does |
|---|---|
| [clafer-modeling](skills/clafer-modeling/SKILL.md) | Write, structure, fix and check Clafer models (`.cfr`), static or temporal, and run them with the Java compiler `claferc` and solution generator `clafersg` |

The skills are for Clafer 0.6.1. They expect Java 21+ and the `claferc` and `clafersg` launchers with their companion jars on `PATH`; see the [Java tools](https://github.com/gsdlab/chocosolver). The Haskell `clafer` compiler and `claferIG` are optional legacy tools, needed only for workflows that explicitly use them. The [Java migration guide](https://github.com/gsdlab/chocosolver/pull/128) tracks candidate packaging and integrations; a 0.6.1 version number alone does not establish that every migration has shipped.

## Installation

### Claude Code

```
/plugin marketplace add gsdlab/clafer-skills
/plugin install clafer@clafer
```

Or from a shell:

```
claude plugin marketplace add gsdlab/clafer-skills
claude plugin install clafer@clafer
```

The skill is then available as `/clafer:clafer-modeling`, and Claude uses it on its own for Clafer models. To use the skills of a given release, add the marketplace at its tag: `gsdlab/clafer-skills#0.6.1`.

To update:

```
claude plugin marketplace update clafer
claude plugin update clafer@clafer
```

### Other agents

A skill is a folder with a `SKILL.md` file. Copy `skills/clafer-modeling` to the skills folder of your agent, e.g., `~/.claude/skills/` for Claude Code without the plugin, or upload it as a skill to claude.ai.

## Known problems

The skills describe problems of the tools that a model may run into, with a workaround and a link to the issue. They are removed when the issue is fixed.

## License

MIT, see [LICENSE](LICENSE).
