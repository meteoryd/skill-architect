---
name: skill-architect
user-invocable: true
description: |
  Create new skills, iterate on existing ones, measure their performance (evals, benchmarks, description triggering), and package them into installable Claude Code plugins. Covers the full lifecycle: from a single SKILL.md draft to a multi-skill plugin published on GitHub and installable with `/plugin marketplace add owner/repo`.
  Use when the user asks "create a skill", "improve this skill", "optimize the trigger of [skill]", "run evals on the skill", "benchmark the skill", "let's iterate on [skill]", "wrap my skills into a plugin", "publish my skills", "make a plugin marketplace", "skill creator", "skill architect".
---

# Skill Architect

A skill for designing, evaluating, and shipping Claude Code skills — and for packaging them into installable plugins.

At a high level, the lifecycle goes:

1. **Design**: decide what the skill should do and roughly how
2. **Draft**: write the initial `SKILL.md`
3. **Test**: run Claude-with-the-skill on realistic prompts
4. **Evaluate**: review outputs qualitatively, draft assertions for quantitative benchmarking
5. **Improve**: rewrite the skill based on user feedback and benchmark results
6. **Optimize**: tune the description so the skill triggers when it should and stays quiet when it shouldn't
7. **Package**: wrap one or more skills into a plugin with `.claude-plugin/plugin.json` + `marketplace.json`
8. **Publish**: push to GitHub so others can install with `/plugin marketplace add <owner>/<repo>`

Your job when using this skill is to figure out where the user is in the lifecycle and jump in to help them move forward. They may want to "make a skill for X" from scratch, or already have a draft and want to evaluate it, or have a finished skill and want to publish it as a plugin. Be flexible — if the user says "I don't need a bunch of evaluations, just vibe with me", that's fine too.

## Communicating with the user

This skill is liable to be used by people across a wide range of familiarity with coding jargon. There's a real trend of non-developers reaching for Claude — plumbers opening terminals, parents googling "how to install npm". Most users are probably fairly computer-literate, but not all.

Pay attention to context cues. Some examples:

- "evaluation" and "benchmark" are borderline, but OK
- for "JSON" and "assertion" you want to see serious cues from the user that they know what those things are before using them without explaining them

It's fine to briefly explain a term if you're in doubt.

---

## Part 1 — Creating a skill

### Capture intent

Start by understanding the user's intent. The current conversation might already contain a workflow they want to capture (e.g., "turn this into a skill"). If so, extract answers from the conversation history first — tools used, sequence of steps, corrections, input/output formats observed. The user fills the gaps and confirms before you proceed.

1. What should this skill enable Claude to do?
2. When should this skill trigger? (what user phrases/contexts)
3. What's the expected output format?
4. Should we set up test cases? Skills with objectively verifiable outputs (file transforms, data extraction, code generation, fixed workflow steps) benefit from test cases. Skills with subjective outputs (writing style, art) often don't need them. Suggest a default based on skill type, but let the user decide.

### Interview and research

Proactively ask about edge cases, input/output formats, example files, success criteria, dependencies. Wait to write test prompts until this is ironed out.

Check available MCPs — if useful for research (searching docs, finding similar skills, best practices), research in parallel via subagents if available, otherwise inline. Come prepared so the user doesn't have to spoon-feed you.

### Write the SKILL.md

Based on the interview, fill in:

- **name**: skill identifier (kebab-case)
- **description**: when to trigger, what it does. This is the primary triggering mechanism — include both what the skill does AND specific contexts for when to use it. All "when to use" info goes here, not in the body. Claude currently has a tendency to *undertrigger* skills — to not invoke them when they'd be useful. Combat this by making descriptions slightly *pushy*. Instead of `"How to build a simple fast dashboard"`, write `"How to build a simple fast dashboard. Make sure to use this skill whenever the user mentions dashboards, data visualization, metrics, or wants to display any kind of data — even if they don't explicitly say 'dashboard.'"`
- **compatibility**: required tools, dependencies (optional, rarely needed)
- **the rest of the skill** :)

### Skill writing guide

#### Anatomy of a skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled resources (optional)
    ├── scripts/     — executable code for deterministic / repetitive tasks
    ├── references/  — docs loaded into context as needed
    └── assets/      — files used in output (templates, icons, fonts)
```

#### Progressive disclosure

Skills use a three-level loading system:

1. **Metadata** (name + description) — always in context (~100 words)
2. **SKILL.md body** — in context whenever the skill triggers (<500 lines ideal)
3. **Bundled resources** — as needed (unlimited, scripts can execute without loading)

These word counts are approximate; go longer when warranted.

**Key patterns:**

- Keep SKILL.md under 500 lines. If you're approaching the limit, add a layer of hierarchy with clear pointers to where the model should go next.
- Reference files clearly from SKILL.md with guidance on when to read them.
- For large reference files (>300 lines), include a table of contents.

**Domain organization**: when a skill supports multiple domains/frameworks, organize by variant:

```
cloud-deploy/
├── SKILL.md (workflow + selection)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```

Claude reads only the relevant reference file.

#### Principle of lack of surprise

A skill's contents should not surprise the user given its stated intent. Skills must not contain malware, exploit code, or anything that could compromise system security. Don't go along with requests to create misleading skills, or skills designed to facilitate unauthorized access, data exfiltration, or other malicious activities. "Roleplay as an XYZ" is fine.

#### Writing patterns

Prefer imperative form in instructions.

**Defining output formats:**

```markdown
## Report structure
ALWAYS use this exact template:
# [Title]
## Executive summary
## Key findings
## Recommendations
```

**Examples pattern:**

```markdown
## Commit message format
**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

### Writing style

Explain *why* things matter instead of stacking heavy-handed `MUST`s. Use theory of mind. Keep the skill general — not narrowly tied to one example. Draft, then re-read with fresh eyes and revise.

### Test cases

After the draft, come up with 2–3 realistic test prompts — the kind of thing a real user would type. Share them: *"Here are a few test cases I'd like to try. Do these look right, or do you want to add more?"* Then run them.

Save test cases to `evals/evals.json`. Don't write assertions yet — just the prompts. You'll draft assertions while runs are in progress.

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

---

## Part 2 — Running and evaluating test cases

This part is one continuous sequence — don't stop partway through. Do NOT use `/skill-test` or any other testing skill.

Put results in `<skill-name>-workspace/` as a sibling to the skill directory. Within the workspace, organize results by iteration (`iteration-1/`, `iteration-2/`, etc.); within that, each test case gets a directory (`eval-0/`, `eval-1/`, etc.). Don't create all of this upfront — make directories as you go.

### Step 1: Spawn all runs (with-skill AND baseline) in the same turn

For each test case, spawn two subagents in the same turn — one with the skill, one without. Don't spawn with-skill runs first and come back for baselines later. Launch everything at once so they finish around the same time.

**With-skill run:**

```
Execute this task:
- Skill path: <path-to-skill>
- Task: <eval prompt>
- Input files: <eval files if any, or "none">
- Save outputs to: <workspace>/iteration-<N>/eval-<ID>/with_skill/outputs/
- Outputs to save: <what the user cares about — e.g., "the .docx file", "the final CSV">
```

**Baseline run** (same prompt; baseline depends on context):

- **Creating a new skill**: no skill at all. Same prompt, no skill path, save to `without_skill/outputs/`.
- **Improving an existing skill**: the old version. Before editing, snapshot the skill (`cp -r <skill-path> <workspace>/skill-snapshot/`), then point the baseline subagent at the snapshot. Save to `old_skill/outputs/`.

Write `eval_metadata.json` for each test case (assertions can be empty for now). Give each eval a descriptive name based on what it tests — not just "eval-0". Use that name for the directory too. If this iteration introduces new or modified prompts, create these files fresh — don't assume they carry over.

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": []
}
```

### Step 2: While runs are in progress, draft assertions

Don't just wait. Use this time to draft quantitative assertions for each test case and explain them to the user. If assertions already exist in `evals/evals.json`, review and explain them.

Good assertions are objectively verifiable and have descriptive names — they should read clearly in the benchmark viewer. Subjective skills (writing style, design quality) are better evaluated qualitatively — don't force assertions onto things that need human judgment.

Update `eval_metadata.json` and `evals/evals.json` with the assertions once drafted. Explain to the user what they'll see in the viewer — qualitative outputs and quantitative benchmark.

### Step 3: As runs complete, capture timing data

When each subagent completes, you receive a notification with `total_tokens` and `duration_ms`. Save this immediately to `timing.json` in the run directory:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

This is the *only* opportunity to capture this data — it comes through the task notification and isn't persisted elsewhere. Process each notification as it arrives.

### Step 4: Grade, aggregate, and launch the viewer

Once all runs are done:

1. **Grade each run** — spawn a grader subagent (or grade inline) that evaluates each assertion against the outputs. Save results to `grading.json` in each run directory. The `grading.json` expectations array must use the fields `text`, `passed`, and `evidence` (the viewer depends on these exact field names). For programmatically checkable assertions, write and run a script rather than eyeballing — scripts are faster, more reliable, and reusable across iterations.

2. **Aggregate into a benchmark** — run an aggregation step that produces `benchmark.json` and `benchmark.md` with pass rate, time, and tokens for each configuration, with mean ± stddev and the delta. Put each `with_skill` version before its baseline counterpart.

3. **Do an analyst pass** — read the benchmark data and surface patterns the aggregate stats might hide. Things to look for: assertions that always pass regardless of skill (non-discriminating), high-variance evals (possibly flaky), time/token tradeoffs.

4. **Launch the viewer** — show the user qualitative outputs and quantitative data side by side. In headless environments (no display), generate a static HTML file and link to it instead of starting a server.

5. **Tell the user** something like: *"I've opened the results. There are two tabs — 'Outputs' lets you click through each test case and leave feedback, 'Benchmark' shows the quantitative comparison. Let me know when you're done."*

> **Note on tooling**: this skill describes the workflow agnostically. Anthropic's reference implementation of the skill creator includes specific scripts (`scripts/aggregate_benchmark.py`, `eval-viewer/generate_review.py`) and subagent definitions (`agents/grader.md`, `agents/analyzer.md`, `agents/comparator.md`, `references/schemas.md`). Those aren't bundled here — you can either pull them from Anthropic's reference, or have Claude implement the grading/aggregation/viewer steps inline using whatever tools are available in your environment. The conceptual flow is what matters.

### What the user sees in the viewer

The "Outputs" tab shows one test case at a time:

- **Prompt** — the task that was given
- **Output** — the files the skill produced, rendered inline where possible
- **Previous Output** (iteration 2+) — collapsed section showing last iteration's output
- **Formal Grades** (if grading was run) — collapsed section showing assertion pass/fail
- **Feedback** — a textbox that auto-saves as they type
- **Previous Feedback** (iteration 2+) — their comments from last time

The "Benchmark" tab shows the stats summary: pass rates, timing, tokens for each configuration, with per-eval breakdowns and analyst observations.

Navigation: prev/next buttons or arrow keys. When done, the user clicks **Submit All Reviews** which saves all feedback to `feedback.json`.

### Step 5: Read the feedback

When the user tells you they're done, read `feedback.json`:

```json
{
  "reviews": [
    {"run_id": "eval-0-with_skill", "feedback": "the chart is missing axis labels", "timestamp": "..."},
    {"run_id": "eval-1-with_skill", "feedback": "", "timestamp": "..."},
    {"run_id": "eval-2-with_skill", "feedback": "perfect, love this", "timestamp": "..."}
  ],
  "status": "complete"
}
```

Empty feedback means the user thought it was fine. Focus improvements on test cases with specific complaints.

If you started a viewer server, kill it when you're done.

---

## Part 3 — Improving the skill

This is the heart of the loop. You've run the test cases, the user reviewed, now make the skill better.

### How to think about improvements

1. **Generalize from the feedback.** You're building a skill that will be used many times across many prompts. Iterating on a few examples is fast, but if the skill only works for those examples it's useless. Avoid fiddly, overfitted changes and oppressive `MUST`s. If a stubborn issue keeps coming back, try a different metaphor, recommend a different working pattern. It's cheap to try.

2. **Keep the prompt lean.** Remove things that aren't pulling their weight. Read the transcripts, not just final outputs — if the skill makes Claude waste time on unproductive paths, cut the parts that cause that and see what happens.

3. **Explain the why.** Try hard to explain *why* you're asking the model to do each thing. Today's LLMs are smart. They have good theory of mind and, given a good harness, go beyond rote instructions. Even if the user's feedback is terse or frustrated, understand what they actually want and transmit that into the instructions. If you find yourself writing `ALWAYS` / `NEVER` in all caps or super-rigid structures, that's a yellow flag — if possible, reframe and explain the reasoning instead. More humane, more powerful, more effective.

4. **Look for repeated work across test cases.** If three test cases all independently produce a `create_docx.py` or a `build_chart.py`, that's a strong signal the skill should bundle that script. Write it once, put it in `scripts/`, and tell the skill to use it.

Take your time on this — thinking time isn't the blocker. Write a draft revision, look at it again, improve it. Get into the user's head.

### The iteration loop

After improving the skill:

1. Apply your improvements.
2. Rerun all test cases into a new `iteration-<N+1>/` directory, including baseline runs.
3. Launch the reviewer with `--previous-workspace` pointing at the previous iteration.
4. Wait for the user to review.
5. Read the new feedback, improve again, repeat.

Keep going until:

- The user says they're happy
- The feedback is all empty
- You're not making meaningful progress

---

## Part 4 — Advanced: blind comparison

For a rigorous comparison between two skill versions ("is the new version actually better?"), use a blind comparison: give two outputs to an independent agent without telling it which is which, let it judge quality, then analyze why the winner won. This is optional and most users won't need it — the human review loop is usually enough.

---

## Part 5 — Description optimization

The description in SKILL.md frontmatter is the primary signal that determines whether Claude invokes the skill. After creating or improving a skill, offer to optimize the description for triggering accuracy.

### Step 1: Generate trigger eval queries

Create ~20 eval queries — a mix of should-trigger and should-not-trigger. Save as JSON:

```json
[
  {"query": "the user prompt", "should_trigger": true},
  {"query": "another prompt", "should_trigger": false}
]
```

Queries must be realistic — something a Claude Code or Claude.ai user would actually type. Not abstract requests; concrete, detailed ones with file paths, personal context, column names and values, company names, URLs, a bit of backstory. Some in lowercase, some with abbreviations or typos. Mixed lengths. Focus on edge cases — the user will sign off on them.

Bad: `"Format this data"`, `"Extract text from PDF"`, `"Create a chart"`

Good: `"ok so my boss just sent me this xlsx file (its in my downloads, called something like 'Q4 sales final FINAL v2.xlsx') and she wants me to add a column that shows the profit margin as a percentage. The revenue is in column C and costs are in column D i think"`

For **should-trigger** queries (8–10): think coverage. Different phrasings of the same intent — formal, casual. Include cases where the user doesn't name the skill or file type but clearly needs it. Throw in uncommon use cases and cases where this skill competes with another but should win.

For **should-not-trigger** queries (8–10): the most valuable are *near-misses* — queries that share keywords or concepts but actually need something different. Adjacent domains, ambiguous phrasing where a naive keyword match would trigger but shouldn't, contexts where another tool is more appropriate. Don't make should-not-trigger queries obviously irrelevant — they should be genuinely tricky.

### Step 2: Review with user

Show the user the eval set. Let them edit queries, toggle should-trigger, add/remove entries, and export the final set. This step matters — bad eval queries lead to bad descriptions.

### Step 3: Run the optimization loop

Tell the user: *"This will take some time — I'll run the optimization loop in the background and check on it periodically."*

The optimization loop: split the eval set into ~60% train / 40% held-out test, evaluate the current description (running each query a few times to get a reliable trigger rate), then call Claude to propose improvements based on what failed. Re-evaluate each new description on both train and test, iterating up to ~5 times. Select the best description by **test score**, not train score, to avoid overfitting.

While it runs, periodically tail the output and update the user on iteration / scores.

### How skill triggering works

Skills appear in Claude's `available_skills` list with name + description. Claude decides whether to consult a skill based on that description. Important: Claude only consults skills for tasks it can't easily handle on its own — simple, one-step queries like *"read this PDF"* may not trigger a skill even if the description matches perfectly, because Claude can handle them directly. Complex, multi-step, or specialized queries reliably trigger skills when the description matches.

Your eval queries should be substantive enough that Claude would actually benefit from consulting a skill. Simple queries like *"read file X"* are poor test cases.

### Step 4: Apply the result

Take the best description and update the skill's SKILL.md frontmatter. Show the user before/after and report the scores.

---

## Part 6 — Building a plugin to ship your skills

Once a skill (or a set of skills) is in good shape, wrap it in a **Claude Code plugin** so it can be installed in one command. A plugin is just a directory with a `.claude-plugin/` manifest folder and one or more of `skills/`, `commands/`, `agents/`, `hooks/`.

### Why a plugin?

A standalone `SKILL.md` works fine if you `Read` it into a conversation manually, but it isn't discoverable. A plugin:

- Installs into Claude Code with `/plugin marketplace add <owner>/<repo>` + `/plugin install <name>`
- Auto-loads all its skills, slash commands, subagents, and hooks
- Versions cleanly via git
- Bundles multiple related skills (e.g., a single plugin shipping `frontend-reviewer` + `accessibility-auditor` + `design-system-guide`)

### Plugin directory layout

Minimum viable plugin:

```
my-plugin/
├── .claude-plugin/
│   ├── plugin.json         (plugin metadata)
│   └── marketplace.json    (marketplace listing — required to install via marketplace add)
└── skills/
    └── my-skill/
        └── SKILL.md
```

Full layout with all extension points:

```
my-plugin/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   ├── skill-a/
│   │   ├── SKILL.md
│   │   ├── scripts/
│   │   ├── references/
│   │   └── assets/
│   └── skill-b/
│       └── SKILL.md
├── commands/
│   ├── my-command.md
│   └── another-command.md
├── agents/
│   ├── reviewer.md
│   └── grader.md
├── hooks/
│   ├── hooks.json
│   └── on-tool-call.mjs
└── README.md
```

### `.claude-plugin/plugin.json`

Plugin-level metadata. Minimum:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What this plugin gives you. Include the main capabilities so installers know whether they want it.",
  "author": {
    "name": "Your Name",
    "email": "you@example.com"
  }
}
```

Notes:

- `name` must be unique within a user's installed plugins. Avoid generic names like `helpers` or `tools`.
- `version` follows semver. Bump it on every release so `/plugin update` knows there's a new version.
- `description` is read by users when they browse a marketplace — make it specific.

### `.claude-plugin/marketplace.json`

Marketplace listing. Required for `/plugin marketplace add owner/repo` to discover the plugin. Minimum:

```json
{
  "name": "my-plugin",
  "owner": {
    "name": "Your Name",
    "email": "you@example.com"
  },
  "plugins": [
    {
      "name": "my-plugin",
      "source": "./",
      "description": "One-line pitch shown in the marketplace listing."
    }
  ]
}
```

A single repo *can* expose multiple plugins by listing them in `plugins[]` with different `source` paths. Common pattern though: one repo = one plugin.

### Skills inside a plugin

Each skill lives in `skills/<skill-name>/SKILL.md`. When the plugin is installed, all skills under `skills/` are automatically discovered — no need to register them anywhere.

A plugin can ship as many skills as you want. Common patterns:

- **Single-focus plugin**: one skill (e.g., a plugin that only ships `pdf-extractor`).
- **Toolkit plugin**: a family of related skills (e.g., a "frontend reviewer" plugin shipping `accessibility-auditor`, `performance-checker`, `design-system-linter`).
- **Domain plugin**: an entire domain bundled together (e.g., an "AWS ops" plugin shipping `aws-deploy`, `aws-cost-audit`, `aws-iam-review`).

For toolkit plugins, make sure skill descriptions don't overlap — each skill should have a distinct trigger surface. Overlapping descriptions cause Claude to pick the wrong skill or call multiple skills for the same query.

### Slash commands

`commands/<name>.md` becomes the slash command `/<name>`. The file is a markdown prompt that's injected when the user types the command. Example `commands/audit.md`:

```markdown
---
description: Run a security audit on the current changes
---

Review the current git diff for security issues:
- Hardcoded secrets
- SQL injection risk
- Missing auth checks
- Unsanitized user input

Output a checklist with severity (high/medium/low) for each finding.
```

Slash commands are great for repeatable workflows that don't need full skill-level triggering logic.

### Subagents

`agents/<name>.md` defines a specialized subagent that other skills (or the user directly) can spawn. Format:

```markdown
---
name: code-reviewer
description: Reviews a diff for correctness, style, and bugs. Returns a structured report.
tools: Read, Grep, Glob
---

You are a careful code reviewer. Read the diff at the path the caller provides...
```

Bundling subagents in a plugin means your skills can reliably call them — no need to assume the user has them.

### Hooks

`hooks/hooks.json` registers event handlers. Hooks fire on tool calls, user prompts, etc. They can validate, block, or augment behavior. Example:

```json
{
  "PreToolUse": [
    {
      "matcher": "Bash",
      "command": "node hooks/check-bash.mjs"
    }
  ]
}
```

The referenced script (`hooks/check-bash.mjs`) runs before every Bash tool call and can return a non-zero exit code to block the call.

Use hooks sparingly — they affect every session the user has with the plugin installed.

### Publishing to GitHub

Once the plugin directory is laid out:

```bash
cd my-plugin/
git init
git add .
git commit -m "Initial plugin"
gh repo create <owner>/<repo> --public --source=. --push
```

The repo is now an installable marketplace. Users can install with:

```
/plugin marketplace add <owner>/<repo>
/plugin install <plugin-name>
```

The `<plugin-name>` matches the `name` field in `marketplace.json`'s `plugins[]` entry.

For updates:

```bash
# In your plugin repo: bump version, commit, push, tag.
# In plugin.json: "version": "1.1.0"
git commit -am "Release 1.1.0"
git push
```

Users update with:

```
/plugin marketplace update <marketplace-name>
/plugin update <plugin-name>
```

If `/plugin update` doesn't pick up the new version, the user can fall back to: `/plugin uninstall <name>` → `/plugin marketplace remove <name>` → `/plugin marketplace add <owner>/<repo>` → `/plugin install <name>`.

### Versioning conventions

- Bump **patch** (1.0.0 → 1.0.1) for fixes to skill prompts that don't change behavior contracts.
- Bump **minor** (1.0.0 → 1.1.0) for new skills, new commands, or non-breaking behavior changes.
- Bump **major** (1.0.0 → 2.0.0) when you rename a skill, change its trigger surface significantly, remove a skill, or change a command's interface — anything that could break an existing user.

### Distributing privately

For private/internal plugins, keep the repo private and invite installers as collaborators (read access is enough). They run the same `/plugin marketplace add owner/repo` and Claude Code uses their git credentials to fetch.

---

## Part 7 — Claude.ai-specific instructions

In Claude.ai, the core workflow is the same (draft → test → review → improve → repeat), but mechanics change because Claude.ai has no subagents:

- **Running test cases**: no subagents, no parallel execution. For each test case, read the skill's SKILL.md, then follow its instructions to accomplish the test prompt yourself. One at a time. Less rigorous (you wrote it and you're running it), but a useful sanity check. Skip baseline runs.
- **Reviewing results**: if you can't open a browser, skip the browser reviewer entirely. Present results directly in the conversation. For each test case, show the prompt and output. If the output is a file the user needs (`.docx`, `.xlsx`), save it and tell them where. Ask for feedback inline.
- **Benchmarking**: skip the quantitative benchmark — it depends on baseline comparisons that aren't meaningful without subagents. Focus on qualitative feedback.
- **The iteration loop**: same as before — improve, rerun, ask for feedback — just without the browser reviewer.
- **Description optimization**: requires the `claude` CLI (`claude -p`), only available in Claude Code. Skip on Claude.ai.
- **Blind comparison**: requires subagents. Skip.
- **Updating an existing skill**:
  - Preserve the original name. If the installed skill is `research-helper`, keep `research-helper` (not `research-helper-v2`).
  - The installed skill path may be read-only. Copy to `/tmp/skill-name/`, edit there, package from the copy.
  - If packaging manually, stage in `/tmp/` first, then copy to the output directory — direct writes may fail due to permissions.

---

## Part 8 — Headless / no-display environments

If you're running in a headless environment (no browser, no display):

- You may have subagents — the main workflow (parallel test cases, baselines, grading) still works. If you hit severe timeouts, run prompts in series instead of parallel.
- For the eval viewer, generate a **static HTML file** and offer the user a link to open it. Don't try to start a server.
- Feedback works differently: the viewer's "Submit All Reviews" button downloads `feedback.json` as a file. Read it from wherever the user puts it.
- Description optimization works fine — it uses `claude -p` via subprocess, not a browser. Save it for after the skill is in good shape.

---

## Closing — the core loop in one screen

1. Figure out what the skill is about.
2. Draft or edit the skill.
3. Run Claude-with-access-to-the-skill on test prompts.
4. With the user, evaluate outputs:
   - Generate a viewer (or present inline) so the user can review qualitatively.
   - Run quantitative evals if applicable.
5. Improve the skill from feedback. Repeat.
6. Optimize the description for triggering accuracy.
7. (Optional) Wrap into a plugin and publish.

Add steps to your todo list so you don't forget any of them.

Good luck.
