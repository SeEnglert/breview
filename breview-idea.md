# breview — AI-assisted, focused code review

> **Status:** Concept / Draft
> **License (proposed):** Apache 2.0
> **Date:** 2026-12-11

---

## 1. Summary

**breview** is an open source tool that makes code review faster and more focused. It uses AI to analyze a pull request, splits it into individual changes, and sorts each change into a category such as *formatting*, *refactoring*, *new business logic* or *security-relevant*. Reviewers decide in their configuration which categories they want to review, so they can spend their attention where it matters.

breview never hides code. The full diff is always one click away, and every change can be reviewed in detail at any time. AI helps decide what to look at first, not what gets skipped.

breview also explains code on demand: with one click, reviewers get an AI-generated explanation of a diff for a **single line**, a **range of consecutive lines**, a **method/function**, or a **whole class**.

breview is **lightweight** and runs **locally** on the reviewer's machine, with no server and no database. Comments and viewed-file marks are kept as local drafts and sent to the **pull request on GitHub** together when the reviewer submits the review. Apart from these drafts, which live in memory only, breview keeps no state.

---

## 2. Problem

Code review is one of the most valuable practices in software development, but it is often slow and inconsistent:

- **Noise hides signal.** A pull request with 1,200 changed lines might contain only 80 lines of real logic changes. The rest is renames, formatting, generated code, lock files, moved code or test fixtures.
- **Reviewer fatigue.** Large diffs lead to "LGTM" approvals. Studies and common experience show that review quality drops sharply after a few hundred lines.
- **Missing context.** Reviewers often don't know the part of the codebase being changed. Understanding *what* a change does and *why* takes time.
- **Same effort for every change.** Today's review tools show a one-line typo fix and a change to authentication logic the same way.

---

## 3. Goals and non-goals

### Goals

1. **Cut review noise** by sorting changes into meaningful categories.
2. **Let reviewers choose their focus** through flexible, shareable configuration.
3. **Always allow a full review.** Nothing is ever hidden permanently.
4. **Explain code on demand** at line, line-range, function and class level with one click.
5. **Be transparent** about what the AI decided, how confident it is, and why.
6. **Be open and provider-agnostic.** Support several LLM providers, including fully local models.
7. **Stay lightweight.** Run locally with no server and no database. The pull request on GitHub is where review state lives; only unsubmitted drafts are held, in memory only.

### Non-goals

- breview does **not** replace human reviewers or approve pull requests on its own.
- breview is **not** a linter or static analysis tool. It can show findings from such tools, but it doesn't try to replace them.
- breview does **not** auto-fix code.
- breview does **not** keep its own review state (no local history, coverage tracking or caches).

---

## 4. Core concepts

### 4.1 Change units

A pull request is split into **change units**, the smallest pieces of a diff that make sense to categorize and review. A change unit is usually:

- a diff hunk, or
- a group of hunks that belong to the same symbol (method, function, class), or
- a related change across files (e.g. a rename of a symbol and all its call sites).

breview uses syntax-aware parsing (e.g. [tree-sitter](https://tree-sitter.github.io/)) to map hunks to code symbols, so units follow the code's structure instead of raw line numbers.

### 4.2 Categories

Each change unit gets one primary category and, optionally, tags. The default category set:

| Category | Examples | Default risk |
|---|---|---|
| `formatting` | Whitespace, line breaks, import ordering | very low |
| `rename` | Renamed variables, methods, classes, files | low |
| `move` | Code moved without changes | low |
| `generated` | Lock files, generated clients, snapshots, build output | low |
| `dependency` | Version bumps in `package.json`, `pom.xml`, `*.csproj` … | medium |
| `documentation` | Comments, README, docs | low |
| `test` | New or changed tests | medium |
| `refactoring` | Structural change that should not change behavior | medium |
| `configuration` | CI pipelines, app settings, feature flags, infra-as-code | medium–high |
| `logic` | New or changed business logic / behavior | high |
| `api-contract` | Public API, interface, DTO or schema changes | high |
| `data-migration` | Database migrations, data model changes | high |
| `security` | Auth, crypto, input validation, secrets, permissions | very high |
| `performance` | Hot paths, queries, caching, concurrency | high |

Teams can add their own categories (e.g. `billing`, `gdpr`) with a short description that the AI uses during classification.

### 4.3 Classification pipeline: deterministic first, AI second

To be cheap, fast and reliable, breview classifies in two stages:

1. **Deterministic pre-classification** (no AI):
   - Whitespace-only and formatting-only changes, checked by comparing ASTs.
   - Pure moves and renames (git rename detection, AST equality after normalizing identifiers).
   - Generated files and lock files by path patterns and file headers.
   - Files matched by user-defined path rules.
2. **AI classification** for everything else:
   - The LLM gets the change unit, the surrounding code, the PR title/description, and related symbols.
   - It returns a category, optional tags, a **risk score**, a **confidence score**, and a short **reason**.

Deterministic results are marked as *verified*. AI results are marked as *AI-classified*, with their confidence shown.

Classification runs each time a pull request is opened in breview, and the results are kept in memory for that session only (see [Ideas for later](#14-ideas-for-later)).

### 4.4 Safety rules against misclassification

Since AI classification can be wrong, breview applies safety rules:

- **Low confidence → shown by default.** Units below a configurable confidence threshold always appear in the focused view, whatever their category.
- **"Claimed refactoring" check.** If a unit is classified as `refactoring` or `rename` but the AST comparison finds behavioral differences, it gets promoted to `logic`.
- **Sensitive paths override.** Path rules (e.g. `**/auth/**`) can force a category or force review.
- **Visible reasoning.** The UI shows the reason and the model behind every AI classification.

---

## 5. Configuration: choose what to review

Reviewers control their focus with a layered configuration:

1. **Repository config** (`.breview.yml` in the repo) holds team defaults.
2. **User config** (`~/.config/breview/config.yml`) holds personal preferences.
3. **Per-review overrides** in the UI, e.g. "show me tests too, just this time".

### 5.1 Example `.breview.yml`

```yaml
version: 1

llm:
  provider: anthropic          # anthropic | openai | azure-openai | ollama | custom
  model: claude-sonnet-5-5
  # For local / on-prem use:
  # provider: ollama
  # model: qwen-coder

review:
  # Categories shown in the focused view
  include:
    - logic
    - api-contract
    - security
    - data-migration
    - configuration
    - performance
  # Categories collapsed (still accessible with one click)
  collapse:
    - formatting
    - rename
    - move
    - generated
    - documentation
  # Always show units where the AI is unsure
  min_confidence: 0.75
  # Always show units at or above this risk, whatever their category
  always_show_risk_at_least: high

paths:
  - match: "src/**/auth/**"
    force_category: security
  - match: "**/*.generated.cs"
    force_category: generated
  - match: "db/migrations/**"
    force_category: data-migration

custom_categories:
  - name: billing
    description: "Anything that affects pricing, invoices or payment flows."
    risk: very-high

profiles:
  # Named presets to switch quickly in the UI or CLI
  quick:
    include: [logic, security, api-contract]
  thorough:
    include: all
  tests-only:
    include: [test]
```

### 5.2 Review profiles

Profiles let a reviewer switch focus in one step, e.g.:

- **quick**: only high-risk categories
- **thorough**: everything, sorted by risk
- **domain expert**: only changes in certain paths or custom categories
- **test reviewer**: only tests and the logic they cover

### 5.3 Full review is always possible

The focused view is a **filter, not a gate**:

- Collapsed categories appear as summarized groups (e.g. *"42 formatting changes in 9 files"*) and expand with one click.
- A **"Show full diff"** toggle switches to the classic, complete diff view at any time.

---

## 6. One-click AI explanations

A key feature is explaining code **at the level the reviewer needs**, without writing a prompt.

### 6.1 Explanation scopes

| Scope | How to trigger | What gets explained |
|---|---|---|
| **Single line** | Click the ✨ icon in the line gutter | What changed in this line and why it matters |
| **Line range** | Select consecutive lines (click + shift-click, or drag), then click ✨ | What this block does before and after the change |
| **Hunk** | ✨ in the hunk header | Summary of the hunk |
| **Method / function** | ✨ next to the symbol name (found via AST) | Behavior change of the whole function |
| **Class** | ✨ next to the class declaration | How the class's responsibilities, state and API changed |
| **File** | ✨ in the file header | Summary of all changes in the file |
| **Pull request** | "Explain PR" button | Overall summary, grouped by category |

### 6.2 What an explanation contains

Each explanation has the same structure so it's quick to scan:

1. **What changed.** A plain-language description of the diff.
2. **Behavioral impact.** How runtime behavior is different (inputs, outputs, side effects, errors).
3. **Likely intent.** Why the change was probably made, based on the PR description, commit messages and linked issues.
4. **Things to check.** Possible risks, edge cases, missing tests, or code paths affected elsewhere.
5. **References.** Links to related symbols, call sites and tests that the explanation relied on.

### 6.3 Context the AI receives

For useful explanations, breview builds a context package around the selection:

- the selected lines in their **old and new versions**
- the enclosing function/class
- definitions of symbols used in the selection (types, called methods)
- call sites of changed symbols (when the scope is function/class)
- PR title, description, commit messages, linked issue text
- the unit's category and risk score

### 6.4 Interaction details

- **Follow-up questions.** Every explanation opens a small chat thread for follow-ups ("What happens if `user` is null here?").
- **Detail levels.** Toggle between *brief* (1–2 sentences) and *detailed*.
- **Explanations stay in breview.** They are only shown to the reviewer and are never posted to the PR.

---

## 7. Working with the pull request

breview reads the pull request from GitHub and writes the review back to it. The only thing it holds locally is the reviewer's **drafts** (comments and viewed files), until the reviewer submits them.

### 7.1 Everything stays local until submitted

- Comments on a line or a range of lines are **local drafts**. Nothing reaches GitHub while the reviewer is writing.
- Marking a file as viewed is also a local draft.
- Drafts can be edited, deleted or unmarked at any time before submitting.
- **Submitting** sends all drafts to GitHub together: the comments as one review, with the state the reviewer chooses (*approve*, *request changes* or *comment*), and the viewed marks as GitHub's "Viewed" checkboxes.
- Drafts are held **in memory only**; breview writes no local files. If the reviewer closes breview with unsubmitted drafts, breview warns them first. A crash loses unsubmitted drafts.

| Action in breview | When it reaches GitHub |
|---|---|
| Write a comment on a line or a range of lines | On submit, as an inline review comment |
| Suggest a change (later) | On submit, as a review comment with a `suggestion` block |
| Reply to a thread (later) | On submit, as a reply in the existing thread |
| Submit: approve / request changes / comment | Immediately, with all drafts |
| Mark a file as viewed | On submit, as GitHub's own "Viewed" checkbox |

### 7.2 AI-suggested comments (later)

- When the reviewer asks for it, the AI checks the PR and adds **draft comments** to the local list, marked as *AI suggestion*.
- The reviewer goes through each suggestion: **accept** it (and edit it if needed) or **dismiss** it.
- Accepted suggestions become normal drafts and are submitted together with the reviewer's own comments. Dismissed ones are removed.

AI output never reaches GitHub on its own. Explanations and classifications are never posted, and an AI-suggested comment is only submitted after the reviewer has accepted it.

### 7.3 Details

- **Opening a PR loads its current state** from GitHub: existing threads, viewed files and earlier reviews.
- **Authentication** reuses the GitHub CLI login (`gh auth token`) or a personal access token with pull request write access.

---

## 8. User experience

### 8.1 Example workflow

1. A developer opens a PR with 37 changed files and +1,450 / −980 lines.
2. The reviewer runs `breview review 123` (or passes the PR URL) on their machine. breview fetches the PR, classifies the changes and opens the review UI in the browser.
3. The reviewer sees:
   ```
   Focused view (profile: default)                          14 units
   ──────────────────────────────────────────────────────────────────────
   ▼ security (2)        ▲ very high
   ▼ logic (7)           ▲ high
   ▼ api-contract (1)    ▲ high
   ▼ data-migration (1)  ▲ high
   ▼ configuration (3)   ● medium
   ──────────────────────────────────────────────────────────────────────
   ▶ collapsed: formatting (61) · rename (18) · generated (4) · test (12)
   [ Show full diff ]
   ```
4. The reviewer goes through the 14 focused units, clicks ✨ on an unfamiliar method to get an explanation, and asks one follow-up question. They write two inline comments, which stay as local drafts, and mark the files they've finished as viewed.
5. They expand `test (12)` briefly to check that the logic change is tested.
6. They click *Request changes*. breview submits the review with both comments and the viewed files to GitHub in one go.

### 8.2 Interfaces

| Interface | Purpose |
|---|---|
| **Web UI** (served on `127.0.0.1`) | Main review interface: focused view, explanations, comments, review submission |
| **CLI** | Starts reviews, prints categorized change units, scripting |

---

## 9. Architecture (proposed)

```
┌───────────────────────────────────────────────────────────────┐
│                         Clients                               │
│                Web UI (localhost)  ·  CLI                     │
└──────────────────────────────┬────────────────────────────────┘
                               │ local HTTP (127.0.0.1)
┌──────────────────────────────▼────────────────────────────────┐
│                        breview core                           │
│                                                               │
│  ┌──────────────┐  ┌───────────────┐  ┌────────────────────┐  │
│  │ VCS adapters │  │ Diff & AST    │  │ Classification     │  │
│  │ GitHub,      │→ │ engine        │→ │ pipeline           │  │
│  │ GitLab,      │  │ (tree-sitter, │  │ deterministic → AI │  │
│  │ Bitbucket,   │  │  change units)│  │                    │  │
│  │ Gitea, local │  └───────────────┘  └─────────┬──────────┘  │
│  └──────────────┘                               │             │
│  ┌──────────────┐  ┌───────────────┐  ┌─────────▼──────────┐  │
│  │ Config       │  │ Context       │  │ Explanation        │  │
│  │ resolver     │  │ builder       │→ │ service            │  │
│  └──────────────┘  └───────────────┘  └─────────┬──────────┘  │
│                                                 │             │
│  ┌──────────────────────────────────────────────▼──────────┐  │
│  │ LLM provider abstraction                                │  │
│  │ Anthropic · OpenAI · Azure · Ollama / local · custom    │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  No database: drafts are held in memory until the review is   │
│  submitted to the pull request on GitHub.                     │
└───────────────────────────────────────────────────────────────┘
```

### Key design decisions

- **Provider-agnostic LLM layer.** A plugin interface for model providers; prompts are versioned and stored in the repo.
- **Language support via tree-sitter.** Start with C#, add more languages (e.g. TypeScript/JavaScript, Python, Java, Go) later, and fall back to line-based handling for others.
- **Plugin system** for custom categories, deterministic classifiers and VCS adapters.
- **Lightweight and local.** A single CLI that starts a local web interface. No server, no container, no database.
- **GitHub is the source of truth.** breview keeps no review state apart from unsubmitted drafts (comments and viewed files) in memory, which are sent to the pull request when the reviewer submits the review (see section 7).

---

## 10. Privacy and security

Source code is sensitive, so:

- **Local models are first-class.** Everything works with Ollama or other local/on-prem LLM endpoints, and no code needs to leave the company network.
- **No telemetry by default.** Any telemetry is opt-in.
- **Secret redaction.** Detected secrets (API keys, tokens, connection strings) are masked before content is sent to an LLM.
- **Path exclusions.** Configurable paths that are never sent to an LLM.
- **Minimal permissions.** breview needs read access to the repository and write access to pull requests (for comments and reviews), nothing more.
- **Nothing stored.** Apart from its config files, breview writes nothing to disk. Code only leaves the machine through the GitHub API and the configured LLM.

---

## 11. MVP scope

The MVP covers **one complete review workflow on GitHub**: open a pull request, see its changes sorted by category, get explanations for unfamiliar code, comment, and submit the review.

### 11.1 Key decisions

| Topic | Decision |
|---|---|
| Platform | GitHub only |
| AI providers | **Anthropic** (cloud) and **Ollama** (local models) |
| Languages for symbol mapping | **C#**; other languages fall back to line-based handling |
| Runtime | Local CLI plus a web UI served on `127.0.0.1`; no server, no database |

### 11.2 Features in the MVP

**Opening a pull request**
- `breview review <PR number or URL>` starts a review and opens the browser.
- Load the PR from GitHub: diff, title, description, commits.
- Load existing review threads, viewed files and earlier reviews.
- GitHub login via `gh auth token` or a personal access token.

**Change units and classification**
- Split the diff into change units (per hunk).
- Map hunks to methods and classes via tree-sitter (C# only).
- Rule-based classification: whitespace and formatting-only changes, generated and lock files by path.
- AI classification with category, risk, confidence and reason.
- Show the reason and confidence in the UI.
- Safety rules: units with low confidence are always shown; path rules can force a category.

**Configuration**
- Repository config `.breview.yml`: include/collapse, path rules, AI provider.
- User config `~/.config/breview/config.yml`.
- Override in the UI for the current review ("show tests too, just this time").

**Review UI**
- Local web UI with a unified diff view and syntax highlighting.
- Focused view grouped by category; collapsed groups expand with one click.
- "Show full diff" toggle.

**AI explanations**
- ✨ for a single line and for a range of consecutive lines.
- ✨ for a method/function and for a class.
- Fixed structure: what changed, behavioral impact, likely intent, things to check.
- Context: the selection (old and new), the enclosing method/class and the PR metadata.
- Explanations are only shown in breview, never posted.

**Writing to GitHub**
- Draft comments on a line or a range of lines, kept locally until submitted.
- Mark files as viewed, kept as a local draft until submit.
- Submit the review with all drafts: approve, request changes or comment.

**Privacy**
- Path exclusions: configured paths are never sent to the AI.

### 11.3 Not in the MVP

Planned for later phases (see section 12):

- Reviewing local branches without a PR; GitLab, Bitbucket and Gitea.
- Rule-based detection of moved and renamed code.
- AST check that "refactoring" changes don't change behavior.
- Custom categories, profiles, JSON Schema for the config.
- Split (side-by-side) diff view.
- Explanations for hunks, files and whole PRs; follow-up questions; brief/detailed toggle.
- Suggested changes and replying to or resolving threads.
- AI-suggested comments.
- Extended context (definitions and call sites, which need a local clone).
- More AI providers and using the reviewer's own coding agent instead of an API.
- Secret masking before content is sent to the AI.

---

## 12. Roadmap

### Phase 0 – Proof of concept
- CLI that loads a GitHub PR and prints its categorized change units.
- Rule-based classifiers for formatting and generated files.
- AI classification via Anthropic.

### Phase 1 – MVP
- Everything in section 11.

### Phase 2 – Fuller review
- Suggested changes; replying to and resolving threads.
- Explanations for hunks, files and whole PRs; follow-up questions; brief/detailed toggle.
- Split diff view.
- Detection of moved and renamed code; AST check for "refactoring" changes.
- Custom categories, profiles and a JSON Schema for the config.
- Extended context: definitions and call sites from a local clone.
- More languages for symbol mapping (e.g. TypeScript/JavaScript, Python, Java, Go).
- Secret masking.
- More AI providers (OpenAI, Azure, custom); using the reviewer's own coding agent.

### Phase 3 – More platforms and ecosystem
- Reviewing local branches without a PR.
- GitLab, Bitbucket, Gitea adapters.
- Browser extension overlay for GitHub/GitLab.
- VS Code and JetBrains extensions.
- Import findings from linters/SAST tools and attach them to change units.
- Suggested review order across units (dependency-aware).
- AI-suggested comments: the AI checks the PR and adds local draft comments that the reviewer accepts, edits or dismisses (see 7.2).

---

## 13. Success metrics

- **Time to first meaningful review comment** goes down.
- **Share of diff lines that need focused review** (target: < 30% for typical PRs).
- **Classification accuracy**, measured against a set of labeled example PRs.
- **Explanation usefulness**, measured in user testing and community feedback.
- **Escaped defects** do not increase compared to the team's baseline (classification must not reduce safety).

---

## 14. Ideas for later

### Keeping classification results

Classification currently runs every time a PR is opened. A small local cache (e.g. one JSON file per commit SHA in `~/.cache/breview/`) would avoid repeated AI calls and keep categories stable between sessions. It's left out for now so that breview keeps no local state.

### Saving drafts

Drafts (comments and viewed files) are held in memory only, so closing breview or a crash loses them. Saving them to a local file until they're submitted would prevent that. It's left out for now for the same reason: no local state.

---

## 15. Open questions

1. How should AI and deterministic results be weighed when they disagree, beyond the safety rules in 4.4?
2. How can classification quality be benchmarked in an open, reproducible way? (A public dataset of labeled PRs?)
3. What is the right default set of categories, and should it differ per language or framework?
4. How should very large PRs (> 10,000 lines) be handled within LLM context and cost limits?
5. Governance: foundation-backed project or community-maintained with a core team?

---

## 16. Contributing (planned)

Once the project starts, contributions are welcome in these areas:

- language support (tree-sitter queries for symbol mapping)
- deterministic classifiers
- LLM provider adapters
- VCS adapters
- prompt improvements with reproducible evaluations
- UI/UX for the review interface
