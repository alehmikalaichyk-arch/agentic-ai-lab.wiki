# agentic-ai-lab — quick access

Everything you need during a walkthrough, one click away. The
[README](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/blob/main/README.md) explains
*why* the pipeline is shaped this way; this page is just the shortcuts.

---

## Storybook

### **▶ [Open the published Storybook](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/)**

Rebuilt on every push to `main` by
[`storybook-pages.yml`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/blob/main/.github/workflows/storybook-pages.yml).

**Foundations** — the token layers, rendered

| | |
|---|---|
| [Semantic colours](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/?path=/story/foundations-semantic-colours--all-semantic-tokens) | roles: `fg.*`, `surface.*`, `outline.*` |
| [Primitives](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/?path=/story/foundations-primitives--all-primitives) | the raw palette underneath them |
| [Accent colours](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/?path=/story/foundations-accent-colours--all-accents) | the accent families |
| [Scales](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/?path=/story/foundations-scales--all-scales) | type, radius, shadow, spacing |
| [Charts](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/?path=/story/foundations-charts--all-chart-tokens) | chart tokens |

**Prototypes** — no spec, no gates, disposable

| | |
|---|---|
| [HorizontalStepper (draft)](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/?path=/story/prototypes-horizontalstepper-draft--positions) | the stage #4.5 visual draft — what the owner looked at *before* the spec was frozen |
| [Status board](https://alehmikalaichyk-arch.github.io/agentic-ai-lab/?path=/story/prototypes-status-board--with-dot) | a whole-screen prototype |

> **The published Storybook only ever shows `main`.**
> A component or draft living on a branch is **not** there until its pull request merges — and
> `ci.yml` publishes no per-PR preview. To look at branch work, run Storybook locally.

### Locally

```bash
npm install
npm run build:tokens     # generated/ is not committed — nothing renders without this
npm run storybook        # http://localhost:6006
```

If port 6006 is taken on your machine, pick another explicitly — `npm run storybook` hard-codes
6006 and will otherwise drift to a random port:

```bash
npx storybook dev -p 7006 --no-open
```

---

## Repository shortcuts

| | |
|---|---|
| [Pull requests](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/pulls?q=is%3Apr) | **read them in pairs** — PR-1 (the document) then PR-2 (the code) |
| [Merged PRs, newest first](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc) | the demonstration itself |
| [Actions](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/actions) | every gate run |
| [Publish Storybook runs](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/actions/workflows/storybook-pages.yml) | why the link above is or isn't current |
| [PR gates runs](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/actions/workflows/pr-gates.yml) | the three structural gates |
| [Commits on `main`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/commits/main) | spec merge dates vs implementation dates |

### Where things live

| Path | What it is |
|---|---|
| [`docs/component-requirements/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/docs/component-requirements) | stage #0 — the owner's ask, normalised and audited |
| [`docs/component-specs/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/docs/component-specs) | the frozen specs — merged **before** their code existed |
| [`src/components/ui/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/src/components/ui) | component source, tests, stories |
| [`component-prototypes/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/component-prototypes) | stage #4.5 visual drafts — deleted in PR-2 |
| [`prototypes/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/prototypes) | whole-screen prototypes — [and why they are ungated](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/blob/main/prototypes/README.md) |
| [`tokens/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/tokens) | DTCG sources: primitive → semantic → component |
| [`ds-kit.config.yml`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/blob/main/ds-kit.config.yml) | the only file binding the kit to this repo |
| [`.claude/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/.claude) | the pipeline in effect: 10 skills, 5 agents, the write-time guard |
| [`ds-pipeline-kit/`](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/tree/main/ds-pipeline-kit) | the same pipeline, portable to another repository |

---

## The pipeline in one screen

```
#0  requirements brief         ─┐
                                │  its own PR, before PR-1
#1  context                    ─┘
#2  governance
#3  token scan
#4  spec  ──►  visual draft      the owner LOOKS before anything is frozen
        │
   ╔════╧═══════════════════════════════════════════════╗
   ║  PR-1 — the decision document, alone.              ║
   ║  A HUMAN reviews and merges. No code exists yet.   ║
   ╚════╤═══════════════════════════════════════════════╝
        │
#5  implementation + tests
#6  stories
#7  accessibility
#8  quality gate                 in a DIFFERENT session than #5
        │
   ╔════╧═══════════════════════════════════════════════╗
   ║  PR-2 — implementation. The draft is deleted here. ║
   ╚════════════════════════════════════════════════════╝
```

**Why it holds:** `require-document-on-base` reads the *base branch*. A spec added in the same
pull request as its implementation does not satisfy it — which is what makes PR-1 a checkpoint
rather than a convention.

### The gates

| Check | Fails when |
|---|---|
| `enforce-spec-pr-separation` | a PR-1 document and component source appear in one PR |
| `enforce-one-component-per-pr` | more than one component is touched |
| `require-document-on-base` | no spec or retrofit addendum for that component exists at the base commit |
| `review-approved` | *reported, not required here* — GitHub forbids self-approval, and this repo has one contributor |

Two caveats stated plainly, because a demo that hides them is a sales pitch: branch protection
runs with `enforce_admins` **off**, so an administrator's push to `main` succeeds; and
`review-approved` starts blocking only the day a second reviewer exists. The three structural
gates plus CI are required and genuinely block.

### Who does the work

| Agent | Runs | Cannot |
|---|---|---|
| `ds-pipeline-orchestrator` | sequences the stages, holds the HARD STOP | **Write, Edit** — so it cannot author both sides of the boundary |
| `frontend-engineer` | stages #1–#7 | decide a spec is frozen; open or merge a PR |
| `quality-reviewer` | stage #8 | **Write, Edit** — a gate that can fix what it finds is not a gate |

The absent tools are the mechanism. An instruction not to fix things is a preference; a missing
tool is a guarantee.

---

## Before demonstrating anything

**[docs/verify-pipeline-loaded.md](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/blob/main/docs/verify-pipeline-loaded.md)**
— run this in a fresh clone and a fresh session first.

A session with no skills loaded behaves exactly like one that never needed them, right up until
the moment the process depends on one. Checking costs a minute; finding out mid-walkthrough
costs the walkthrough.

## Commands

| Command | What it does |
|---|---|
| `npm run build:tokens` | Style Dictionary → `generated/{tokens.css,tokens.ts,tailwind-theme.css}` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint over `src/`, `prototypes/`, `component-prototypes/` |
| `npm test` | Vitest — both projects, jsdom **and** real Chromium |
| `npm run build-storybook` | static Storybook into `storybook-static/` |

## Taking it elsewhere

[QUICKSTART.md](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/blob/main/ds-pipeline-kit/QUICKSTART.md)
gets Level 1 running in about ten minutes;
[INSTALL.md](https://github.com/alehmikalaichyk-arch/agentic-ai-lab/blob/main/ds-pipeline-kit/INSTALL.md)
covers the levels that actually enforce anything. Each level states what it enforces **and what
it does not** — the gap between those two is where processes quietly fail.
