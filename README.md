# skill-architect

A Claude Code plugin shipping a single meta-skill that walks Claude through the full lifecycle of building skills:

1. **Design** — capture intent, scope, output format
2. **Draft** — write the `SKILL.md`
3. **Test** — run Claude-with-the-skill on realistic prompts
4. **Evaluate** — qualitative review + quantitative assertions
5. **Improve** — iterate from feedback and benchmark deltas
6. **Optimize** — tune the description for triggering accuracy
7. **Package** — wrap one or more skills into a plugin (`.claude-plugin/plugin.json` + `marketplace.json`)
8. **Publish** — push to GitHub and install with `/plugin marketplace add owner/repo`

The skill itself (`skills/skill-architect/SKILL.md`) is the artifact — everything Claude needs is in that one file. No bundled scripts, no Python deps.

## Install

In a Claude Code session:

```
/plugin marketplace add <owner>/<repo>
/plugin install skill-architect
```

After install, Claude will auto-trigger the skill on prompts like *"create a skill for X"*, *"let's improve this skill"*, *"benchmark this skill"*, *"wrap my skills into a plugin"*.

## What's inside

```
skill-architect/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   └── skill-architect/
│       └── SKILL.md
├── README.md
└── LICENSE
```

## Notes on the eval tooling

The `SKILL.md` describes a benchmark/eval workflow (grading subagents, an HTML viewer, an aggregation step). Anthropic's reference implementation of the original skill creator includes companion scripts (`scripts/aggregate_benchmark.py`, `eval-viewer/generate_review.py`) and subagent definitions (`agents/grader.md`, `agents/analyzer.md`, `agents/comparator.md`, `references/schemas.md`). They are **not bundled in this plugin** — the SKILL.md describes the conceptual flow and Claude can either:

- Implement grading/aggregation/viewer inline using whatever tools are available, or
- Pull Anthropic's reference scripts and drop them into a fork of this plugin under `skills/skill-architect/scripts/`, `agents/`, etc.

The single-file form here is intentional: it's enough to get someone shipping their first plugin without depending on Python tooling they may not have.

## Credit

The body of `SKILL.md` is derived from Anthropic's published *skill-creator* skill, with Meteoryd-specific guidance removed and a new **Part 6 — Building a plugin to ship your skills** added covering plugin architecture, manifests, slash commands, subagents, hooks, and publishing.

## License

MIT. See [LICENSE](./LICENSE).
