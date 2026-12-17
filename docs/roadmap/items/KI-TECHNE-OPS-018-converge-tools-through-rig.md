---
ki-id: KI-TECHNE-OPS-018
ki-area: OPS
title: Converge tools through Rig
ki-purpose: debt
ki-project: agent-host
ki-component: operations
ki-kind: deliver
ki-status: cancelled
ki-resolution: returned
ki-size: l
ki-assignee: owner
ki-blocks: []
ki-blocked-by: []
ki-baseline-ref: null
ki-created-at: 2026-10-08T07:32:00Z
ki-updated-at: 2026-12-03T08:20:00Z
---

# Converge Tools Through Rig

## Goal

The agent host's shared tools - Bun, Node, Codex and `ki` - are installed by `rig apply --profile agent-host` from the recipe's one declaration, rather than by `converge.sh`'s own install steps.

## Context

[ADR-KI-PRINCIPAL-003](https://github.com/knowledgeislands/ki-principal/blob/main/Admin/Governance/Decisions/ADR-KI-PRINCIPAL-003-the-agent-host-workstation-model.md) in `ki-principal` records the agent-host workstation model; Kris Brown approved it on 2026-10-08. Its decision 2 stages Rig: stage 1 (TECHNE-TOOLS-OPS-014) declares the `agent-host` profile and observes drift through `rig status`; the pilot installs personal tools through Rig; this record is stage 3.

This record is gated. It starts only when both conditions hold:

1. Rig can install `ki`'s signed release, through the provider this record now carries (merged from KI-TECHNE-OPS-016 on 2026-10-12).
2. Stage 1's `rig status` has reported clean on the host through at least one pin bump.

`converge.sh` keeps bootstrapping Rig and mise at pinned versions, because Rig does not bootstrap the managers it drives. Claude Code stays installed by the stack's boot script and observed against its declared minimum.

## Boundary

- In scope: a small custom provider under `rig-provider-v1`, beside the recipe's own `rig.toml` (never in an owner's payload), that installs an exact `ki` version through `ki`'s own signed installer into the user's home without root and reports the installed version for `rig status`; the provider must keep `ki`'s signature check over its signed archives and checksum manifest, never falling back to a SHA-256-only download or mise's GitHub-release backend; replacing `converge.sh`'s Bun, Node, Codex and `ki` installs with `rig apply --profile agent-host`; generating or checking the global mise manifest from the same declaration so one file stays authoritative; offline tests; the operator guide.
- Out of scope: a release-archive install kind in `tools-rig`, taken up only if a second archive-shipped tool needs Rig; any change to `ki`'s installer or release signing; Rig and mise bootstrap; Claude Code's install; Git settings, startup files, the repository set, `ki bootstrap`, the registry and projections, and Claude settings, which are not tool installs and stay in `converge.sh`; any live remote action.
- Merged from KI-TECHNE-OPS-025 on 2026-10-14: the role-profile move to a `roles/` folder, with the Goal and Boundary carried into Discussion below.
- Merged from KI-TECHNE-OPS-026 on 2026-10-14: the tailnet-only listener firewall declaration, with the Goal and Boundary carried into Discussion below.

## Review

### Delivered

Only the independently approved role extraction is delivered for review, against immutable baseline `4ead291c9061854764643f4ef969eac79f8f3d8f`. The parent remains `draft / now` while this partial is reviewed; its broader goal is not Ready, delivered or accepted. `baseline_ref` remains null for the unstarted full parent. No normal outcome batch, acceptance, pruning, push or live operation was used.

The two files have a single source under `roles/agent-host/` and retain their original bytes and Git modes. SHA-256 for `rig.toml` (100644): `f0274b52b3ec553463660bfa31d2d095fa729ae6e745ea9e293d76379baa9430`. SHA-256 for `rig-pins.sh` (100755): `1539178380cac6addf8432593caa28e93a7f3f3bc95acc7f40955e6cd35b5891`.

### Change Summary

Recipe metadata, setup validation and flat staging, workstation status, checkout convergence and offline fixtures use the role source. Convergence resolves recipe instructions separately, preserving recipe ownership and staged payload basenames. The operator guide identifies the shared role. The profile name and observe-only provider contract are unchanged. All tracked changes stay within the frozen Files touched list.

### Verification

The final draft-parent audit also required an unchecked remaining-parent Step; that real planning obligation is retained above rather than changing the parent lifecycle.

- `ki repo audit --skill ki-work --repo <primary>` passed adapter selection.
- `ki repo audit --skill ki-work-roadmap --repo <worktree>` passed before implementation after adding the missing parent size and correcting the planned record's required heading/task-list shape. Initial planning validation failures stopped code edits until resolved.
- The first `bash tooling/checks/agent-host-workspace.sh` attempt failed new instruction assertions because the fixture omitted the existing blank separator after the generated header. Correcting the running checker also invalidated that attempt's shell read; no result from that attempt is claimed as passing.
- The corrected `bash tooling/checks/agent-host-workspace.sh` passed once in full, with temporary homes, local origins, stubs and system fixtures. Staged setup preserves role/profile bytes, payload basenames and modes; checkout convergence restores deliberately stale installed files and provider mode while retaining recipe instructions. Existing provider verdicts, status and owner-payload fixtures remain covered.
- Exact SHA-256 and filesystem-mode predicates matched the immutable baseline; current executable/guide references contain no obsolete recipe pin/provider path. Compulsory commit hooks remain enforced on the phase commit, without bypass.

### Outstanding concerns

No unresolved extraction concern. The rest of this record remains undelivered: the Rig installation switch, minimum versions, firewall/package declarations, signed-release or clone/pin policy, and host rollout. No real host behaviour was observed; any live operation remains the binding owner's work under the Programme Focus. No new record or principal package/queue change is made.

### Post-change review

The extraction is independently useful: recipes and checkout invocations share one unchanged role without consuming another recipe's files. Regression coverage exercises both invocation modes, unchanged staging and exact instruction rendering. This phase is available for owner review only; the full parent still needs planning and cannot honestly enter whole-record Awaiting review or Done.

### Mini recap

The approved role source is extracted and its current consumers are rewired, with offline verification. The operator guide carries the lasting path; this record preserves partial authority, evidence and the remaining scope. No further knowledge route or replacement record is needed. Delivery is local only on sol.local; the supervisor receives the exact repository and branch handoff.

## Cancelled

Cancelled 3 December 2026 by Kris (OPS-018 a, REGROUP-BATCH, through Loreward) as returned to ideas. Its remainder is gated on Rig installing `ki`'s signed release, so it goes back to the idea of the agent host vega, under the agent-host Project, in the estate Harbour: cairn's ki-cairn-harbour, `knowledge/maturation/ideas/knowledge-islands/ki-techne-harness/agent-host-vega.md`.

The role extraction delivered under this record stays delivered: the agent-host profile and its pins provider live in `roles/agent-host/`. What returns is the rest: installing the agent host's shared tools, Bun, Node, Codex and `ki`, through `rig apply --profile agent-host` from the one declaration instead of `converge.sh`'s own install steps, by Rig's signed-release install kind or by cloning `tools-rig` and `tools-ki` at pinned commits; minimum versions, Claude Code's install as a self-updating minimum tool, and one authoritative global mise manifest; the tailnet-only listener firewall and its `nftables` package; and, once that work is ready, tools-ki retiring `ki estate converge` (ESTATE-CONVERGE-RETIRE).

Outstanding: the Harbour idea does not yet carry this remainder. Returns to ideas are written into the estate Harbour by cairn.harbour's keeper, so carrying the paragraph above, with the gates, the pilot's lessons and the two merged Goals and Boundaries in Discussion below, into the idea is that keeper's, before this record is pruned.

## Discussion

This record stays in triage until both gate conditions hold; the lessons of the pilot and of stage 1 are written into it before it is adopted.

Lessons from the workstation pilot, TECHNE-TOOLS-OPS-015, on 2026-10-09: `rig apply` counts a tool it only re-verifies as completed, so its `completed=` summary cannot tell a change from none. `converge.sh` reads `rig status --profile <profile> --format json` before the apply and reports a change only when a tool was not already present; the shared tools should follow the same pattern. Run Rig with `RIG_PROGRESS=never` and stdin closed, as the pilot does, so its output stays parseable over SSH.

Merged from KI-TECHNE-OPS-016 on 2026-10-12: [ADR-KI-PRINCIPAL-003](https://github.com/knowledgeislands/ki-principal/blob/main/Admin/Governance/Decisions/ADR-KI-PRINCIPAL-003-the-agent-host-workstation-model.md) decision 3 chooses the custom provider that wraps `ki`'s signed installer. Rig's built-in `direct-download` `executable` kind covers a single binary checked by SHA-256 but not `ki`'s signed `tar.gz` archives, and the payload validator refuses a custom provider in an owner's fragment, so the provider ships with the recipe and needs no `tools-rig` release.

### Adoption

On 12 October 2026 Kris approved the triage review's proposal as written (state-of-play run, 'TRIAGE-APPROVE (all 13 proposals)'): adopted as `deliver / Hold`. Its existing gates are the hold condition: Rig must install a signed `ki` release, and `rig status` must stay clean through a pin bump. vega has been deleted and is not yet rebuilt, so the second gate cannot clear now. Remote work stays within the Techne Programme Hold. Adoption grants no implementation, acceptance or remote authority.

### Boundary audit handoff

Handed over by `ki-principal` on 2026-10-13. On 2026-10-11 Kris Brown accepted the decisions of the [Rig and Techne boundary audit](https://github.com/knowledgeislands/ki-principal/blob/main/Streams/Projects/agent-host/design/rig-techne-boundary-audit.md) ([Hosts, Roles and Layers](https://github.com/knowledgeislands/ki-principal/blob/main/Pillars/Engineering%20Practice/Architecture/Hosts%2C%20Roles%20and%20Layers.md) summarises them). Decision 5 replaces this record's harness signed-release provider with a built-in signed-release install kind in `tools-rig`, and ADR-KI-PRINCIPAL-003 decision 3 is amended to match. The audit also moves Claude Code's install from the boot script into this record's scope, as a self-updating `minimum` tool. The Boundary above still describes the harness provider; reshaping it is this repository's to do when the record is next planned. Gate 1 then reads "Rig's signed-release install kind installs `ki`", which `tools-rig` delivers. Nothing here changes the record's status, horizon or hold.

### Merged from KI-TECHNE-OPS-025 on 2026-10-14

Kris approved merging KI-TECHNE-OPS-025 into this record on 14 October 2026, in the state-of-play thread's triage burn-down, because it matters only to this record's role-profile reshape when vega is rebuilt. Its Goal and Boundary, carried as written:

**Goal.** The agentic-rig role profile, today the Rig `agent-host` profile in `recipes/agent-host/rig.toml`, lives in a recipe-independent `roles/` folder in this repository. The `agent-host` recipe refers to it rather than owning it, so a second recipe, and an owned host such as `sol`, can include the same role without copying it or reaching into another recipe's folder.

**Boundary.**

- In: moving the profile and its observe-only pins provider to `roles/`, the profile's name (whether it becomes `agentic-rig` is this repository's choice), updating every reference named below, offline checks and the operator guide.
- Out: any remote action or host rebuild; the version-policy minimums for workstations, which follow once `sol` includes the role; Rig's signed-release install kind and any Rig change for sharing a role across sources, which `tools-rig` delivers.

**References to update, from its Context.** Today the path `recipes/agent-host/rig.toml` is named by `recipe.toml` (`pins`), `recipes/agent-host/rig-pins.sh`, `operations/aws/agent-host/setup.sh`, `status.sh` and `host/converge.sh`, `tooling/checks/agent-host-workspace.sh` and the operator guide. `tools-techne` does not read the pin path, so the move needs nothing there.

**Dependencies at merge.** Not blocked. It is the sequencing prerequisite for KI-TECHNE-OPS-024's pin-bump tool, which waits for the profile's lasting path. `tools-rig` is separately asked for a way for one agentic-rig role to serve both `sol` and `vega`; this move does not wait for that.

### Merged from KI-TECHNE-OPS-026 on 2026-10-14

Kris approved merging KI-TECHNE-OPS-026 into this record on 14 October 2026, in the state-of-play thread's triage burn-down, because it matters only to this record's role-profile reshape when vega is rebuilt. Its Goal and Boundary, carried as written:

**Goal.** The `agent-host` recipe declares Rig's tailnet-only firewall for the listeners its agents start, so a development server, preview or tool port on the host is reachable only from loopback and the tailnet. The AWS stack keeps opening no public inbound port. Kris's Macs and the agent host then share one firewall model.

**Boundary.**

- In: a `linux-nftables` firewall declaration in the recipe's Rig profile for its agents' listener ports; adding `nftables` to the host's package install; moving the Rig pin to a release that contains the provider; an offline check that the stack keeps no public ingress rule; the operator guide's rollback (`sudo systemctl disable --now LOCATOR.service` and `sudo nft delete table inet rig_NAME`).
- Out: any `rig apply`, host rebuild or AWS change. Applying the firewall to the running host waits for the Techne Programme Hold to allow remote-environment management. Rig's provider itself, its review and release belong to `tools-rig`.

**Dependencies at merge.** Not blocking anything. It depends on a Rig release containing KI-TOOL-RIG-CORE-051, after that record is reviewed and accepted, and on the Techne Programme Hold for any change to the running host. KI-TECHNE-OPS-025 may move the profile to `roles/` first; the declaration then belongs wherever the role profile lives.

### Techne Programme Focus

On 20 October 2026 the [Techne Programme Focus](https://github.com/knowledgeislands/ki-principal/blob/main/Admin/Governance/Policies/Techne%20Programme%20Focus.md) in `ki-principal` replaced the Techne Programme Hold. Building, rebuilding and setting up `vega`, and changes to its running host, now fall within the focus's agent-host scope and stay the binding owner's live operations; the references to the Techne Programme Hold above are historical and read against the focus's operating bounds. The same day the agent-host work's resume run re-validated this hold: neither gate is met, because Rig cannot yet install a signed `ki` release and stage 1's `rig status` has not been shown clean through a pin bump on the rebuilt `vega`. The hold stands unchanged.

### Release dependency dropped

On 27 October 2026 the roadmap sweep dropped this record's release dependency and moved it to the `future` horizon, Later, under Kris's steer that releases are deprioritised. It no longer waits for a Rig release containing KI-TOOL-RIG-CORE-051 or for a signed `ki` release: vega's `converge.sh` can clone `tools-rig` and `tools-ki` at pinned commits instead of installing releases. Whether `rig status` has been shown clean through a pin bump on the rebuilt vega is a planning consideration when the record is next taken up, no longer a hold.

Once this record is Ready, tools-ki captures retiring `ki estate converge`, whose command surface stays with ki.summit's [Tools veneer (12) at store `81a40096c`](https://github.com/krisb/ki-cairn-store/blob/81a40096c20b7c9823206f171ffc73d5395a67c1/work/ki/ki.summit/12-tools-veneer.change.md#5-steps) (ESTATE-CONVERGE-RETIRE, moved here from ki.tools' Held when ki.tools was regrouped for delivery on 3 December 2026).
