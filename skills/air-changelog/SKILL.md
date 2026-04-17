---
name: air-changelog
description: Write public changelog entries for Air (air.dev), JetBrains' agentic development environment. Use this skill whenever you need to write release notes, changelog entries, feature announcements, or version updates for Air. Triggers on requests like "write a changelog for this feature", "draft release notes", "write an update for Air", "describe this fix for the changelog", or any time you're documenting what changed in an Air release.
---

# Air Changelog Skill

Write polished, developer-facing changelog entries for Air (air.dev) — JetBrains' agentic development environment for delegating coding tasks to AI agents.

## Product context

Air is built for **senior developers who already use coding agents** (Claude Code, Codex, Gemini CLI, Junie). Its core value: define tasks with precise context, run multiple agents in parallel in isolated environments (Docker, Git worktrees, cloud), and review results with full codebase awareness. Air is not a chat window bolted onto an IDE — it's built around the agent, not the editor.

Key Air concepts to use correctly:
- **Task** — a unit of work delegated to an agent (equivalent to a Claude Code session)
- **Agent** — Claude Agent, Codex, Gemini CLI, Junie, or any ACP-compatible agent
- **Execution environment** — local workspace, Git worktree, Docker container, or cloud
- **Planning mode / Plan mode** — structured task definition that produces a `.md` plan file before execution
- **Instant Mode** — automatically adds code you're interacting with to the task context
- **Review** — Air's diff panel with inline commenting, used after the agent completes a task
- **Air Cloud / cloud tasks** — remote agent execution in isolated sandboxes
- **ACP** — Agent Client Protocol, enables plugging in any compatible agent

## Audience

Professional developers who are already proficient with coding agents. They're skeptical of marketing language, sensitive to vague claims, and read changelogs to decide what to try next. They want to know: *what does it do, how does it work, and why does it matter for my workflow.*

---

## Website changelog structure

The full changelog published on the Air website should begin with a **release highlights title** — a short, noun-phrase headline (max ~10 words) that captures the 2–4 most impactful changes in the release. This title appears at the top, above the individual entries.

**Format:** A plain heading (e.g., `## New planning workflow, Gemini CLI commands, and bug fixes`) that gives readers an instant read on what's in the release before they dig into the details.

**Writing the title:** Pick the 2–4 changes most likely to affect a developer's daily workflow. Name them as noun phrases joined by commas and "and". Mirror the language used in the entries themselves — don't introduce new terms just for the title.

---

## Entry types and how to write them

### Major feature

For new capabilities that meaningfully change how developers work in Air.

**Structure:**
1. **Headline** (short, noun-phrase or verb-led, max ~6 words) — name the thing
2. **Body** (2–4 sentences) — explain what it does, how it works mechanically, and what value it unlocks. Lead with the "what" then give enough "how" that the reader can picture using it.

**Tone:** Precise and engaged. No superlatives. No "powerful", "seamlessly", "effortlessly". Avoid "we're excited to announce." Write like a senior engineer describing a useful thing to another senior engineer.

**Example:**
> **New planning workflow**
> In Plan mode, Air now saves your execution plan to a Markdown file before execution begins. Nail down the plan, leave comments directly in the editor to iterate on it, and then choose which agent runs it and where – in a Git worktree, Docker container, or soon, the cloud – while you move on to something else. We're actively refining this workflow and would love to hear how it fits into your routines.

**Example:**
> **Use Gemini CLI and Junie commands**
> Built-in and custom Gemini CLI commands are now available directly in Air. Use `/init` to set up your project and `/memory` to manage what the agent retains across sessions. Commands from your Gemini CLI extensions are supported too, so any custom tooling you've already set up carries over. Junie commands are now supported, as well.

---

### Minor feature or improvement

For smaller additions, quality-of-life changes, or enhancements to existing workflows.

**Structure:** One sentence headline + 1–2 sentence explanation. Enough to understand what changed and why it helps. No need to sell it — just describe it clearly.

**Example:**
> **Questions widget for clearer conversations**
> A new Questions widget has been added to the chat, providing a clear and structured way to respond to agent questions mid-task.

---

### Bug fixes

Group as a list under a "Notable fixes and changes" heading. Format: `ISSUE-ID Description` where the description is a plain-English statement of what was broken and is now fixed. Start the description from the thing that was broken, not from "Fixed" or "We fixed".

**Example:**
> **Notable fixes and changes:**
> - AIR-3555 Codex CLI no longer logs out unexpectedly after authenticating in Air

---

### In-product short changelog (What's New panel)

A condensed HTML format shown inside Air itself, surfacing highlights from the release. This sits alongside the full changelog — it's a scannable summary, not a replacement.

**Structure:**
- `<h4>` — release headline grouping 2–4 of the most notable changes, comma-separated noun phrases, ~10 words max
- `<ul><li>` — one line per feature, present tense, no period at end. Lead with the capability, not the benefit. Max ~12 words per item.
- Closing `<p>` — feedback link (use the standard template below, do not vary it)
- Bug fixes are omitted unless they fix something prominent enough that users will notice
- Order: most impactful / most likely to change behavior first

**Tone:** Even more compressed than the full changelog. No verbs like "introducing" or "added". Just the fact. Read like a bullet on a slide, not a sentence in a paragraph.

**Example:**
```html
<h4>New planning flow, Git worktree and Docker setup, and agent commands</h4>
<ul>
    <li>Plan mode saves execution plans to Markdown; iterate, then run in a worktree or Docker</li>
    <li>Questions widget for responding to agent questions mid-task</li>
    <li>Pre-configure environments via .air/docker.json or .air/worktree.json to pass environment variables and run setup scripts before the agent starts</li>
    <li>Model selection is now remembered globally per agent</li>
    <li>Claude effort levels let you balance quality vs. speed and token usage</li>
    <li>Gemini CLI & Junie commands now available in Air</li>
    <li>Skills now work across all agents; type / to invoke</li>
    <li>MCP server management redesigned with proactive detection of unimported servers</li>
</ul>
<p>Share your feedback with us via the <a href="https://youtrack.jetbrains.com/newIssue?project=AIR">issue tracker</a> or <a href="https://air-support.jetbrains.com/hc/en-us/requests/new">contact form</a>.</p>
```

**Writing the `<h4>`:** Pick 2–4 of the most impactful changes. Name them as noun phrases ("New planning flow", "Git worktree and Docker setup") joined by commas and "and". Don't try to include everything — the list covers the rest.

**Writing each `<li>`:** One clause, or two short clauses joined by a semicolon if the mechanic needs it (see "Plan mode saves…; iterate, then run…"). Use specific names: `.air/docker.json`, not "a config file". Abbreviate freely where the audience will understand (`MCP`, `worktree`, `BYOK`).

**Standard feedback closing (use verbatim):**
```html
<p>Share your feedback with us via the <a href="https://youtrack.jetbrains.com/newIssue?project=AIR">issue tracker</a> or <a href="https://air-support.jetbrains.com/hc/en-us/requests/new">contact form</a>.</p>
```

---

## Style rules

- **No marketing language.** Cut: "powerful", "seamlessly", "effortlessly", "game-changing", "revolutionize", "we're excited/thrilled/proud", "industry-leading". If you find yourself using these, rewrite.
- **Precision over enthusiasm.** Name the specific UI element, mode, or action. "the diff panel" not "the review interface." "Git worktree" not "isolated environment."
- **Active construction.** "Air now saves your plan" not "Your plan is now saved by Air."
- **End with something actionable or forward-looking** for major features when there's genuine follow-up to invite (e.g., "We'd love to hear how it fits into your routines" — but only if true and appropriate).
- **Sentence fragments are fine** for headlines and punchy descriptions where they read naturally.
- **Use em-dashes (–)** for asides, consistent with Air's existing voice.
- **Use second person ("you")** not "developers" or "users."

## What to avoid

- Do not explain background context the reader already knows (e.g., don't explain what a Git worktree is).
- Do not pad with implementation details that don't affect the user experience.
- Do not frame fixes as features.
- Do not use passive voice to avoid attributing who does what.
- Do not make vague promises ("more to come") unless there's a specific follow-up in the roadmap.

---

## Process

1. **Identify entry type** — major feature, minor feature/improvement, or bug fix.
2. **Extract the mechanic** — what specifically changed in the product? What does the user now do or see differently?
3. **Identify the value** — what workflow does this unblock or improve? Be specific (e.g., "so you can keep editing while the agent works" not "for increased productivity").
4. **Draft the entry** using the appropriate structure above.
5. **Edit for style** — cut any word that doesn't earn its place. If a sentence could describe any developer tool, rewrite it to describe Air specifically.

When given raw feature notes, PR descriptions, or issue titles, extract the user-facing change and translate it into the appropriate format. Do not echo back engineering language ("refactored", "migrated", "introduced abstraction layer") — translate it to what the user experiences.
