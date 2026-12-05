# Knowledge Islands Techne Harness

The Techne Harness is the runnable personal-controller and execution-fabric implementation repository for the Knowledge Islands ecosystem. The independently released `tools-techne` repository owns the `techne` operator interface.

## Authority

Arcadia owns the architecture, roles, invariants and decision criteria. This repository owns harness applications, packaging, deployment resources, runtime payloads, provider adapters and operational guidance. Do not duplicate or silently redefine canonical architecture here. The [implementation ownership decision (ADR-KI-PRINCIPAL-006)](https://github.com/knowledgeislands/ki-principal/blob/main/Admin/Governance/Decisions/ADR-KI-PRINCIPAL-006-techne-implementation-ownership.md) defines this boundary.

## Dependencies

Use the Bun version pinned in `package.json`, from the repository root. Run dependency installation only at the root. Package manifests may declare tasks and dependencies, but package-local lockfiles and package-local `node_modules` directories are prohibited.

## Secrets and operational state

Never place credentials, kubeconfigs, raw Telegram updates, numeric operator identifiers or provider session material in Git, chat, command arguments, SSM Run Command parameters or retained test evidence. Interactive bootstrap may stream values directly into an authorised runtime secret store after its encryption-at-rest gate passes.

## Change management

Use the local roadmap under `docs/roadmap/` for prospective repository work. Preserve source provenance when moving implementation from another island. Push finished, verified work to `main` under `ki-git`'s [estate push rule](https://github.com/knowledgeislands/ki-agent-backpack/blob/main/skills/repository/ki-git/references/standard-git.md#431-the-estate-push-rule). Do not publish, release or mutate live infrastructure without explicit authority.

## Cross-repository choreography

- Knowledge Islands Principal, the KI Agent Backpack, `tools-ki`, KI Specifications, the KI Website, the Techne Harness, and `tools-techne` hand work and rollouts to one another as a line in the receiving work's `messages.md`, or State of play's where no work owns it, never as a record in one another's Stream, roadmap, or triage, as Kris set under HANDOFF-AS-MESSAGE on 2026-10-20: "Handoffs are not roadmap items ... A rollout that needs people to make those changes sooner rather than later must go as a message". The receiving repository owns its priority, plan, and execution, and only it captures a record, for work genuinely deferred that it owns.
- State the need, and link only what may be linked, as `ki-work-roadmap` sets for work another repository must deliver.
- Prefer independently executable, non-blocking work. Mark an item as blocking only when it is a genuine prerequisite; otherwise let the receiving repository schedule it in its own horizon.
- A handoff transfers no ownership: ADR-KI-PRINCIPAL-006 still decides what this repository owns.

## Remote-environment focus

Techné carries no programme hold. Local implementation, architecture work, testing and branch integration serve the two hosts in focus: the agent host `vega` and the owned Mac Studio `sol`. Keep the harness building and current with its declared KI engineering and repository standards. Managing remote environments, including remote-agent or infrastructure rollout and changes to running services, is limited to those two hosts within the focus's operating bounds, and the binding owner runs every live operation. Do not treat a Ready record or task approval as authority for remote-environment operations. Every other remote environment, including the controller and its services, is kept as an idea and left as it stands until the principal takes it up. Arcadia owns the focus, its operating bounds and how an idea is taken up in [Techne Programme Focus](https://github.com/knowledgeislands/ki-principal/blob/main/Admin/Governance/Policies/Techne%20Programme%20Focus.md).
