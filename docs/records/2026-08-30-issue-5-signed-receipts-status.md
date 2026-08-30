# Status/Decision Record — 2026-08-30 — Issue #5: signed receipts for workspace / agent handoff artifacts?

| | |
|---|---|
| **Record** | `docs/records/2026-08-30-issue-5-signed-receipts-status.md` |
| **Date** | 2026-08-30 |
| **Issue** | [OpenCoven/coven-reach#5](https://github.com/OpenCoven/coven-reach/issues/5) — "Question: signed receipts for workspace / agent handoff artifacts?", opened 2026-07-21 by @cullenmeyers |
| **Base reviewed** | `07f5c9d5e4863c1a9a187a070e413d51110ad610` (2026-07-06, current `main` tip) |
| **Author** | Timothy Wayne Gregg (@CompleteDotTech) |
| **Status** | Question answered (documentation record); no code change proposed |
| **Proposer context** | [BoundaryAttest](https://github.com/cullenmeyers/BoundaryAttest) — portable signed attestations for consequential agent actions crossing trust boundaries (TypeScript, MIT, created 2026-05-25, last pushed 2026-08-29) |

> **Location note:** this repo had no status/decision-record location as of the base commit (no `docs/` tree; only top-level `README`, `CONTRIBUTING`, `AGENTS.md`, `CLAUDE.md`, `SECURITY.md`, `PROVENANCE.md`). This file establishes `docs/records/<date>-<slug>.md` as that location — the equivalent of coven-cave's `docs/superpowers/plans/<date>-<slug>.md`.

---

## 1. The question (from issue #5)

BoundaryAttest produces portable signed receipts whose only claim is: *a specific signer signed a specific claim, and the signed claim has not been altered*. The issue asks whether that kind of receipt fits any coven-reach / OpenCoven workflow around workspace artifact handoffs or selected security-check outputs — **or whether normal MCP responses and local/OpenCoven logs are enough for the current scope**.

## 2. What exists on `main` today (evidence, base `07f5c9d`, 2026-07-06)

All links are permalinks to the reviewed base commit.

| Fact | Evidence |
|---|---|
| Hashing primitives exist and are user-invocable: `reach_read` `checksum` operation over any allowed path, algorithms `sha256` (default), `sha512`, `md5` | [`src/tools/read.rs` L218–L253](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/src/tools/read.rs#L218-L253); deps `sha2 = "0.10"`, `md-5 = "0.10"`, `hex = "0.4"` in [`Cargo.toml`](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/Cargo.toml); tested in [`tests/integration.rs` L30–L41](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/tests/integration.rs#L30-L41) |
| `reach_secret_check` already emits a structured, value-free result that could serve as receipt claim payload: `{ok, clean, totalFindings, filesScanned, results: [{path, findings: [{pattern, line, col, length}], clean}]}` — matched secret values are never serialized | [`src/tools/secret_check.rs` L83–L91 and L105–L112](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/src/tools/secret_check.rs#L83-L112); invariant restated in [`AGENTS.md`](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/AGENTS.md) and [`README.md` L177](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/README.md#L177) |
| `reach_write` operations return `{ok, results}` / `{ok, path}`-style confirmations with **no pre/post hashes** in responses | [`src/tools/write.rs` L34, L88, L107, L155, L180](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/src/tools/write.rs#L34) |
| **No signing, receipt, attestation, signature, HMAC, or keypair code exists anywhere** — `grep -rniE "sign\|receipt\|attest\|signature\|hmac\|ed25519\|keypair" src/ tests/` returns 0 hits at the base commit | [`src/` tree at `07f5c9d`](https://github.com/OpenCoven/coven-reach/tree/07f5c9d5e4863c1a9a187a070e413d51110ad610/src) |
| No signer identity exists to sign with: tool input schemas carry no agent/session/task/caller identity fields (only paths, sources, operation options); `reach_familiar` is read-only workspace introspection and does not identify the *caller* | [`src/main.rs` L78–L156 (tool schemas)](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/src/main.rs#L78-L156); [`src/tools/familiar.rs` L59–L82](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/src/tools/familiar.rs#L59-L82) |
| Security posture is path-boundary-based, not identity-based: `COVEN_REACH_ALLOWED_PATHS` canonicalization + symlink resolution, read-only mode | [`src/security.rs`](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/src/security.rs); [`README.md` "Security"](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/README.md#L181-L187); [`SECURITY.md` architectural properties](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/SECURITY.md) — property 3 ("agent identity integrity — a familiar's identity must not be forgeable") is the property a signer-identity design would have to uphold |
| Ecosystem overlap to account for: OpenCoven's OpenTrust substrate is documented as "maintains provenance of agent actions"; the Familiar Identity Model is the ecosystem's identity primitive | [`PROVENANCE.md` §4–§5](https://github.com/OpenCoven/coven-reach/blob/07f5c9d5e4863c1a9a187a070e413d51110ad610/PROVENANCE.md) |
| Upstream CI: no `.github/` workflows in the tree; GitHub API shows `total_count = 0` check-runs on the base SHA (queried 2026-08-30); only a dynamic Copilot PR-reviewer integration is registered | [`/commits/07f5c9d.../check-runs`](https://api.github.com/repos/OpenCoven/coven-reach/commits/07f5c9d5e4863c1a9a187a070e413d51110ad610/check-runs) → 0 |
| Issue #5 state at record time: open, 0 comments, no labels, no linked PRs, no cross-references in the event timeline (queried 2026-08-30, i.e. unanswered for 40 days) | [`/issues/5`](https://api.github.com/repos/OpenCoven/coven-reach/issues/5); `/issues/5/comments` → []; `/issues/5/timeline` → no cross-references |
| No plan, RFC, or design doc mentioning receipts/attestation exists in the repo (only doc files are the six top-level `.md` files listed above) | file tree at `07f5c9d` |

## 3. Verdict

**The issue is a question, not a tracked feature request; it defines no acceptance criteria. Measured against its own test, the answer is: for coven-reach's current scope, normal MCP responses and workspace/OpenCoven state are sufficient — portable signed receipts are complementary, not redundant, but they solve a problem coven-reach does not currently have in-tree, and none of the receipt machinery exists on `main`.**

Facts supporting the verdict:

1. **Not already satisfied on `main`.** There is no signing, receipt, or attestation capability (§2), and the question itself had no reply before this record. Nothing is planned or in progress: no linked PRs, no design docs, issue untouched since 2026-07-21.
2. **Current scope is covered without receipts.** Every coven-reach operation returns its result directly over the MCP stdio session to the local client; there is no place in the current architecture where an artifact leaves the local runtime under a claim that a downstream party must verify without trusting that runtime. MCP responses and OpenCoven logs suffice *because they are consumed in the same trust domain that produced them*.
3. **The receipt claim is real but narrow, and complementary where handoffs cross trust boundaries.** When a workspace artifact, generated report, or secret-check result is handed to another agent, a reviewer, or CI, today's handoff carries no tamper-evidence of its own: the receiving party must fully trust the producing runtime's logs and workspace state. A receipt binding `{artifact path, sha256 pre/post hash, secret-check result digest, status, timestamp, signer}` fixes exactly that gap — and nothing more, exactly as the issue states (it does not prove correctness, completeness, wisdom, or safety).
4. **coven-reach already emits the ingredients a receipt would bind**, which makes integration cheap if wanted: `checksum` for pre/post artifact hashes (§2 row 1), the structured value-free `reach_secret_check` result for the security-check digest (§2 row 2). A receipt over a secret-check result must bind the *result hash*, never secret values — consistent with the repo's existing never-serialize-values invariant.
5. **Signing identity does not belong in coven-reach today.** coven-reach has no key material, no caller identity in its tool schemas, and its security model is path-boundary-based (§2 rows 4–6). `SECURITY.md` property 3 ("a familiar's identity must not be forgeable") means signer keys, if introduced, must be bound to familiar identity at the ecosystem layer (coven daemon / OpenTrust per `PROVENANCE.md`), or supplied by the caller as claim data — not minted inside coven-reach.
6. **Ecosystem overlap must be respected:** OpenTrust already claims provenance of agent actions (`PROVENANCE.md` §5). Receipts add *portable verifiability across trust boundaries* on top of that provenance; any design should position them as an export-time companion to, not a replacement for, OpenTrust provenance.

## 4. Answer to the BoundaryAttest question (for the issue thread)

> For coven-reach's **current scope**: yes — MCP responses plus local/OpenCoven logs and workspace state are enough, because results are consumed in the same trust domain that produced them, and no artifact today leaves that domain under a claim a downstream party must verify.
>
> Where receipts **do** fit: the handoff case you name. coven-reach already emits the exact ingredients a receipt would bind — `reach_read checksum` (sha256/sha512/md5) for pre/post artifact hashes, and `reach_secret_check`'s structured, values-never-serialized result (`{clean, totalFindings, filesScanned, findings: [{pattern, line, col, length}]}`) whose digest is safe to sign. Today those outputs carry no tamper-evidence once they leave the producing runtime; a BoundaryAttest-style receipt binding the artifact path, sha256, secret-check result digest, status, timestamp, and signer would give a downstream agent/reviewer/CI job a narrow, verifiable claim without trusting the original runtime — while proving nothing about correctness, completeness, or safety, as you note.
>
> Two design constraints if this is ever pursued here: (1) keep receipts **out of the MCP response hot path** — receipts belong at export/handoff time, on the path of an artifact crossing a boundary, so the tool surface stays small and the secret-check values-never-leave invariant is untouched; (2) **signer identity is an ecosystem-layer concern** — coven-reach holds no key material and its tool API carries no caller identity, and `SECURITY.md` requires familiar identity to be unforgeable, so signer keys belong at the coven/OpenTrust layer (or as caller-supplied claim data), not minted in coven-reach. That also positions receipts as a portable export alongside OpenTrust's existing provenance-of-agent-actions substrate rather than a duplicate of it.

## 5. What remains

| Item | Owner |
|---|---|
| Maintainer reply on issue #5 (this record supplies the substance; the thread needs a maintainer's word) | @BunsDev / maintainers |
| Decision: pursue handoff receipts or keep out of scope | maintainers |
| If pursued: claim schema (path, pre/post sha256, secret-check digest, status, timestamp, signer ID), export point, and integration shape (response field vs. separate tool vs. external export via BoundaryAttest) | maintainers + proposer |
| If pursued: signer identity / key binding at the coven / OpenTrust layer | OpenCoven ecosystem |
| Tests + docs for any adopted receipt path | contributors |

None of the above exists or is in progress as of 2026-08-30.

## 6. Critical path

1. Maintainer verdict on issue #5 (this record is the input).
2. If in scope: agree claim schema and the export point (artifact handoff / secret-check result export).
3. Resolve signer identity: ecosystem-layer key binding per `SECURITY.md` property 3, or caller-supplied signer claim.
4. Choose integration: external export (BoundaryAttest) vs. in-repo signing capability.
5. Implement behind the existing invariants (no secret values, paths always checked, no unsafe code), with tests (`--test-threads=1`).

Steps 2–5 are contingent on step 1; there is no committed work on this today.

---

## Evidence dates

- Repository base reviewed: commit `07f5c9d5e4863c1a9a187a070e413d51110ad610`, dated 2026-07-06.
- Issue #5 fetched via GitHub REST API on 2026-08-30 (state open; created 2026-07-21T18:16:21Z; 0 comments; no timeline cross-references).
- Upstream check-runs on base SHA queried 2026-08-30: `total_count = 0`.
- BoundaryAttest repo metadata fetched via GitHub REST API 2026-08-30 (created 2026-05-25; pushed 2026-08-29; MIT; TypeScript).

*Signed-off per repo DCO v1.1 convention (see `CONTRIBUTING.md`).*
