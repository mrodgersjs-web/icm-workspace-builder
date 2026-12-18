---
name: icm-workspace-builder-rig
description: "Scaffold structured multi-stage AI workspaces from a workflow description, with manifest-based handoffs between stages and the five-layer context architecture. Use when asked to 'build a multi-stage workspace', 'add a stage to this workspace', 'where does this file belong', 'should this be one stage or two', or 'turn this workflow into folders'. RIG layer over znoevil/icm-workspace-builder."
---

# ICM Workspace Builder (RIG layer over znoevil/icm-workspace-builder)

Turns workflow descriptions into numbered-folder workspaces where each stage has one job,
loads only the context it needs, and passes work forward through **manifest-based
handoffs**. No framework, no orchestration runtime — just folders, markdown and a context
hierarchy.

Upstream's skill and references are untouched. Only `rig/` is RIG-owned.

- Fork: `https://github.com/mrodgersjs-web/icm-workspace-builder` (fork of `znoevil/icm-workspace-builder`, MIT)
- Upstream pinned: `87687bd`
- Upstream references: `mwp-conventions.md`, `mwp-patterns.md`, `templates.md`

## The five layers

| Layer | Path | Question | Budget |
|-------|------|----------|--------|
| 0 | `CLAUDE.md` | "Where am I?" | ~800 tokens |
| 1 | `CONTEXT.md` | "Where do I go?" | ~300 tokens |
| 2 | `stages/0N/CONTEXT.md` | "What do I do?" | 200-500 tokens |
| 3 | `references/`, `_config/` | "What rules apply?" | 500-2k, stable |
| 4 | `stages/0N/output/` | "What am I working with?" | varies, per run |

Layers 0-2 are structural routing and do not change between runs. Layer 3 is reference
material set at setup. Layer 4 is the working product of each run.

Typically 2,000-8,000 tokens loaded instead of the entire workspace.

## How stages pass work forward

Stages form a **one-way pipeline**. Each stage reads the previous stage's `manifest.md`
to discover exact filenames, does its job, writes output, and updates pipeline state.

```
                    manifest.md              manifest.md
 01-ingest  ──────>  02-draft  ──────────>  03-review
 reads _config/      reads 01/              reads 02/
 writes output/      writes output/         writes output/
```

The manifest is what makes the handoff explicit. A stage does not guess what the
previous stage produced; it reads the file list.

## When to reach for it

- A repeatable workflow needs to become a workspace: research, content production,
  reporting, analysis.
- A stage is being added to an existing workspace.
- A structural question: "where does this file belong", "should this be one stage or
  two".

## When not to

- The workflow is a single step. Use a saved skill.
- The work has no durable handoff between stages. There is nothing to pass forward.

## RIG gates (binding)

- **Gate-D.** Writing a workspace on disk is internal and needs no gate. Publishing,
  deploying, sending or spending stays `DRAFT_ONLY_AWAITING_MIKE` with
  `send_executed=false`. Source: `~/.aside/u/0/doctrine/outward-actions.md`.
- **Jev before done.** Run the hosted `rig-s1gate` check on the artifact before calling
  work finished. A classifier that cannot be reached means DEFERRED, never
  self-certified. Source: `~/.aside/u/0/doctrine/jev-and-verification.md`.
- **No secrets in the workspace.** Keychain names only; never print or store raw keys.
  Source: `~/.aside/u/0/doctrine/models-and-secrets.md`.
- **Proof-or-it-didn't-happen.** A done-claim is bound to the read-back of the actual
  files, taken through a different path than the one that wrote them. Source:
  `~/.aside/u/0/AGENTS.md`, "Done is proven by output/path/read-back".

## RIG traps

- **The manifest is the handoff.** A stage that reads "the previous output" instead of
  the manifest will drift the moment a stage produces two files.
- **Stages are one-way.** No stage reaches backwards. If stage 3 needs stage 1's input,
  that is a design bug, not a missing reference.
- **Layer 4 is per run.** Do not put durable rules in `output/`; they are wiped by the
  next run. Durable rules live in Layer 3.
- **This is not the momentrix kit.** This skill *builds* a workspace. To install ICM
  onto a live repo without breaking it, use `/icm-retrofit` instead. To check an
  existing workspace, use `/icm-sync`.
- **The same names mean different things across ICM tools.** Every estate skill that
  builds a workspace says which one it is. Read that line before running.

## Files

| Path | What it is |
|------|------------|
| `SKILL.md` | Upstream's skill. Read it first |
| `references/mwp-conventions.md` | The naming and structure conventions |
| `references/mwp-patterns.md` | The workspace patterns |
| `references/templates.md` | The file templates |
| `rig/SKILL.md` | This layer |

## Terms

- **ICM** — Interpretable Context Methodology. Folder structure as agent architecture.
- **MWP** — Model Workspace Protocol, the upstream research line this follows.
- **Stage** — one numbered step with its own `CONTEXT.md` contract.
- **Manifest** — the `manifest.md` a stage writes listing the exact files it produced.
- **One-way pipeline** — stages pass forward only.
- **Layer 4** — the per-run working output.

## Limits

- The skill builds workspaces. It does not run the work the workspace describes.
- Templates are starting points; adapt them to the domain rather than shipping one
  wholesale.
- Context budgets are guidance, not enforced limits.
- This layer documents and installs the skill. It does not host it; the fork is the
  source of truth for file contents.

## Sources

- `SKILL.md` — the upstream description and the five-layer architecture table
- `README.md` — the manifest-based handoff diagram and the layer table
- `references/` — the conventions, patterns and templates
- `LICENSE` — MIT
- RIG gates | `~/.aside/u/0/doctrine/outward-actions.md`;
  `~/.aside/u/0/doctrine/jev-and-verification.md`;
  `~/.aside/u/0/doctrine/models-and-secrets.md`; `~/.aside/u/0/AGENTS.md`
- Fork provenance | <https://github.com/mrodgersjs-web/icm-workspace-builder> at
  `87687bd`; upstream <https://github.com/znoevil/icm-workspace-builder> at `87687bd`;
  both MIT
