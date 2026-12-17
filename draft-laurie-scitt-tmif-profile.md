---
title: "A SCITT Profile for Falsifiable System Transparency and Software Provenance"
abbrev: "SCITT-TMIF"
category: info

docname: draft-laurie-scitt-tmif-profile-01
submissiontype: IETF
number:
date: 2026-12-15
consensus: true
v: 3

venue:
  group: "Supply Chain Integrity, Transparency, and Trust (scitt)"
  mail: "scitt@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/scitt/"
  repo: "AMathur20/draft-laurie-scitt-tmif-profile"

author:
 - ins: B. Laurie
   name: Ben Laurie
   organization: Google LLC
   email: benl@google.com
 - ins: A. Mathur
   name: Ankur Mathur
   organization: Google LLC
   email: ankurmathur@google.com
 - ins: T. Santoro
   name: Tiziano Santoro
   organization: Google LLC
   email: tzn@google.com
 - ins: P. Anthonysamy
   name: Pauline Anthonysamy
   organization: Google LLC
   email: anthonysp@google.com
 - ins: S. de Haas
   name: Sarah de Haas
   organization: Google LLC
   email: dehaass@google.com

normative:
  RFC2119:
  RFC8174:
  RFC8610:
  RFC8949:
  RFC9052:
  RFC9054:
  RFC9597:
  RFC9942:
  RFC9943:
  I-D.ietf-scitt-scrapi:

informative:
  RFC3161:
  RFC4998:
  RFC6962:
  RFC7638:
  RFC7942:
  RFC8417:
  RFC9334:
  RFC9679:
  RFC9999:
  I-D.ietf-rats-corim:
  I-D.ietf-scitt-receipts-mmr-profile:
  I-D.ietf-scitt-software-use-cases:
  I-D.mih-scitt-common-layer:
    title: "Typed Signed Statements and Cross-Statement References for SCITT"
    author:
      - ins: S. Mih
    date: 2026-12
  I-D.laurie-rats-tmif:
    title: "Transparency Metadata Endorsements and Appraisal Claims for Remote Attestation (TMIF)"
    author:
      - ins: B. Laurie
      - ins: A. Mathur
      - ins: T. Santoro
      - ins: P. Anthonysamy
      - ins: S. de Haas
    date: 2026-12
  ISO15408:
    title: "Information security, cybersecurity and privacy protection - Evaluation criteria for IT security (Common Criteria)"
    author:
      - org: ISO/IEC
    date: 2022
    seriesinfo:
      ISO/IEC: "15408-1:2022"
---

--- abstract

The Supply Chain Integrity, Transparency, and Trust (SCITT) architecture (RFC 9943) enables Issuers to register CBOR Object Signing and Encryption (COSE) Signed Statements on append-only Transparency Services and obtain verifiable COSE Receipts (RFC 9942). When distributed cloud, edge, or AI services-including autonomous AI agents-make strong privacy, behavioral, and security claims, independent researchers and relying parties require standardized supply-chain and record-layer statements to evaluate whether those claims are falsifiable-that is, whether unauthorized binaries, broken reproducible builds, altered runtime decision logs, or silent policy regressions leave an indelible, publicly auditable trail.

This document specifies a SCITT Profile for registering four composable categories of transparency metadata statements: (1) Artifact Provenance and Disclosure Statements (supporting digest-only, NDA-auditor, public-binary, embargoed or contemporaneous open-source releases, and tamper-evident runtime record chains), (2) Independent Reference-Value Rebuild and Deterministic Replay Verification Statements, (3) Third-Party Security Audit Statements, and (4) Composite System Release Manifests. It also defines SCITT Registration Policy profiles distinguishing single-operator logs from split-view-resistant logs (profiling witness-quorum co-signed logs as one baseline interoperable mechanism), specifies out-of-band and non-circular Issuer key binding and predecessor-linked anti-rollback chaining, and describes an informative bridge for consuming resulting SCITT Transparent Statements inside Remote Attestation Procedures (RATS).

--- middle

# Introduction

Testing and point-in-time reviews can demonstrate the presence of software vulnerabilities or backdoors, but never their permanent absence. Consequently, high-assurance distributed services-such as confidential cloud AI platforms, deployed autonomous AI agents, secure messaging backends, and critical infrastructure firmware-rely on **falsifiability**: structuring software supply chains, runtime record chains, and release ledgers so that any accidental bug, altered behavioral log, or deliberate insider subversion carries a high probability of independent external discovery.

When evaluated independently of live hardware remote attestation, software and system transparency is fundamentally a supply-chain accountability problem matching the IETF SCITT Architecture {{RFC9943}}. SCITT already standardizes the core primitives for Signed Statements, Transparency Services, Registration Policies, and verifiable Merkle inclusion proofs carried in COSE Receipts {{RFC9942}}. However, SCITT leaves domain-specific claim schemas, embargoed source disclosure lifecycles, tamper-evident runtime record bundles, multi-party reproducible-build and deterministic-replay corroboration, and composite multi-component system manifests to SCITT Profiles.

## Scope and Companion RATS Specification

This document factors the supply-chain transparency, log witnessing, and artifact provenance layer out of `draft-laurie-tmif-02` into a standalone SCITT Profile:

* **This Document (SCITT Scope)**: Profiles COSE Signed Statement headers {{RFC9597}} {{RFC9943}}, defines Concise Data Definition Language (CDDL) {{RFC8610}} payload schemas for component, runtime record-chain, and whole-system transparency statements, distinguishes single-operator vs. split-view-resistant (including witness-quorum) COSE Receipts {{RFC9942}}, and defines append-only lifecycle statements for embargo expiration, predecessor-linked supersession, and falsification reporting.
* **Companion RATS Specification ({{I-D.laurie-rats-tmif}})**: Defines how RATS Endorsers and Verifiers {{RFC9334}} bind transparency claim vectors to live Trusted Execution Environment (TEE) Evidence, runtime event logs, Concise Reference Integrity Manifests (CoRIM) {{I-D.ietf-rats-corim}}, and EAT Attestation Results (EAR).

This SCITT Profile operates standalone for any software, hardware, or agent-runtime supply chain-even where hardware TEEs or RATS protocols are not deployed.

# Conventions and SCITT Role Mapping

{::boilerplate bcp14-tagged}

This profile maps all actors directly onto SCITT Architecture {{RFC9943}} entities:

Issuer:
: An authenticated entity signing and submitting a `Signed Statement` to a SCITT Transparency Service (e.g., via SCRAPI {{I-D.ietf-scitt-scrapi}}). Under this profile, an Issuer acts in one of four supply-chain capacities:
  * *Artifact Producer*: Software vendor, silicon/firmware OEM, cloud service operator, or runtime record-chain operator (e.g., a deployed AI agent emitting chained decision/belief/claim logs) registering release digests, build provenance, runtime record Merkle roots, and disclosure terms.
  * *Independent Rebuilder / Replay Verifier*: An independent party or attested build enclave either recompiling public source code to corroborate reproducible binary digests or deterministically replaying a published runtime record bundle to re-derive its byte-identical Merkle root.
  * *Accredited Security Evaluator*: An independent third-party audit lab or certification authority (e.g., Common Criteria {{ISO15408}} lab) registering structured audit statements over an Artifact Producer's release.
  * *Falsification Monitor*: An authorized researcher or log monitor registering cryptographic proof of a broken invariant, failed deterministic replay, or unlogged deployment.

Transparency Service:
: An append-only ledger service {{RFC9943}} that evaluates incoming Signed Statements against its **Registration Policy**, records accepted statements in a verifiable data structure, and returns `COSE Receipts` {{RFC9942}}.

Witness:
: An independent third-party operator (distinct from both the Artifact Producer and the Transparency Service operator) that verifies append-only log consistency proofs and co-signs Transparency Service checkpoints to prevent split-view (equivocation) attacks.

Auditor / Monitor:
: Any party inspecting Transparent Statements (`Signed Statement` + `COSE Receipt(s)`) to audit log consistency, reproduce builds, replay runtime record chains, or generate downstream RATS Endorsements.

~~~~
  +------------------+  +--------------------+  +-----------------+
  | Artifact Producer|  | Independent        |  | 3P Audit Lab    |
  | (Provenance, Log,|  | Rebuilder / Replay |  | (Audit &        |
  |  & Sys Manifest) |  | Verifier           |  |  Assurance)     |
  +--------+---------+  +---------+----------+  +--------+--------+
           |                      |                      |
           +----------------------+----------------------+
                                  | COSE_Sign1 Signed Statements
                                  v (SCRAPI Registration)
                    +-------------+-------------+
                    | SCITT Transparency Service|<--> Witness
                    | (Append-Only Ledger)      |     Quorum
                    +-------------+-------------+
                                  |
                                  v Transparent Statements +
                    +-------------+-------------+   COSE Receipts
                    | Relying Parties, Monitors |
                    | & RATS Endorsers/Verifiers|
                    +---------------------------+
~~~~
{: #fig-scitt-flow title="SCITT Transparency Profile Architecture"}

# Profiled SCITT Signed Statements and CDDL Schemas

## Protected COSE Header Requirements

Every Signed Statement conforming to this profile MUST be encoded as a `COSE_Sign1` structure {{RFC9052}} using deterministic CBOR {{RFC8949}} where canonical hashing applies, adhering to SCITT Signed Statement header rules {{RFC9943}}:

1. **`content_type` (Header Label 3)**: MUST be set to one of the four CBOR media types registered in Section 8 (`application/scitt-tmif-provenance+cbor`, `application/scitt-tmif-rebuild+cbor`, `application/scitt-tmif-audit+cbor`, or `application/scitt-tmif-system+cbor`).
2. **`cwt_claims` (Header Label 15, {{RFC9597}})**: MUST include:
   * `iss` (1): URI or DID identifying the Issuer.
   * `sub` (2): Canonical artifact URN identifying the software lineage, firmware image family, model weight line, runtime record chain, or composite system being described (enabling efficient SCRAPI lookup of all statements concerning the same artifact). For artifacts that undergo hotfixes, embargo lifts, or lifecycle supersession via `supersedes-cti`, `sub` MUST be a **stable logical artifact URN** (rather than a content-addressed binary digest that changes on every release); concrete binary or Merkle root hashes are carried inside `binary-digests`.
   * `iat` (6): Issuance timestamp (`uint` UTC epoch seconds).
   * `cti` (7): Unique CWT ID (`bstr`) for cross-statement referencing. Unless a Transparency Service Registration Policy enforces global uniqueness of `cti` across all issuers, consumers MUST scope `cti` references by the tuple `(iss, cti)`. Where statements cross-reference another issuer's statement or operate across federated logs, Issuers SHOULD additionally populate the optional issuer (`target-*-iss`) and byte-exact canonical statement digest (`*-digest`) fields below. When computed, a canonical statement digest MUST hash the referenced `COSE_Sign1` serialized with an empty unprotected header map (`0xa0`) so receipts attached in unprotected headers do not alter the statement hash (aligned with {{I-D.mih-scitt-common-layer}}).

## Artifact Provenance and Disclosure Statement

An Artifact Producer registers a `scitt-artifact-provenance` statement prior to deploying a component (firmware, OS image, sandbox binary, or ML model artifact) or when anchoring a checkpoint of a tamper-evident runtime record chain (`runtime_record_log`). This schema explicitly disambiguates **digest-only** publication from **public binary** or **public source** access, captures **embargoed retrospective disclosure** windows (such as coordinated security patches) with optional salted commitment openings, separates **protocol/design formal proofs** from **per-binary implementation proofs**, binds optional application/binary code signatures, supports **deterministic runtime record replay**, and enables **predecessor-linked supersession** via `supersedes-cti`:

~~~~ cddl
scitt-artifact-provenance = {
  &(schema-version: 1) => 1,
  &(artifact-id: 2) => tstr,           ; Matches CWT sub
  &(artifact-version: 3) => tstr,
  &(artifact-type: 4) => "firmware" / "bootloader" / "kernel" /
                         "sandbox" / "application" /
                         "model_weights" / "runtime_record_log" /
                         tstr,
  ; Expected Reference Values or runtime record root
  &(binary-digests: 5) => [ + hash-entry ],
  &(visibility-mode: 6) => &(
    digest-only: 1,        ; Only binary-digests are public
    auditor-restricted: 2, ; Accessible to accredited 3P auditors
    public-binary: 3,      ; Binary or record bundle downloadable
    public-source: 4       ; Source code publicly inspectable
  ),
  &(disclosure-schedule: 7) => disclosure-schedule-map,
  ? &(build-provenance: 8) => build-provenance-map,
  ? &(formal-proofs: 9) => [ + formal-proof-entry ],
  ? &(artifact-uris: 10) => [ + tstr ],
  ? &(record-replay-provenance: 11) => record-replay-map,
  ; CWT cti of superseded statement (scoped by iss)
  ? &(supersedes-cti: 12) => bstr,
  ; Canonical digest of superseded statement (0xa0 unprot hdr)
  ? &(supersedes-digest: 13) => hash-entry,
  * $$provenance-extension
}

hash-entry = {
  ; IANA COSE Hash Algorithm ID (RFC 9054), e.g., -16 (SHA-256)
  &(alg: 1) => int,
  &(val: 2) => bstr
}

disclosure-schedule-map = {
  &(timing-mode: 1) => &(
    audit-time-only: 1,
    embargoed-retrospective: 2,
    pre-deployment: 3
  ),
  ; Epoch seconds when source/binary unlocks
  ? &(embargo-until: 2) => uint,
  ; Prevents post-embargo source swap
  ? &(precommitted-source-digest: 3) => hash-entry,
  ? &(embargo-rationale: 4) => "security_patch" /
                               "commercial_window" / tstr,
  ; Opening parameters on post-embargo superseding statement
  ? &(precommitment-opening: 5) => precommitment-opening-map
}

precommitment-opening-map = {
  &(scheme: 1) => "sha256_domain_salt_v1" / tstr,
  &(domain-separator: 2) => tstr,
  &(salt: 3) => bstr
}

build-provenance-map = {
  &(reproducibility-mode: 1) => &(
    unverified-build: 0,
    attested-isolated-builder: 1,
    deterministic-reproducible: 2
  ),
  &(source-repo-uri: 2) => tstr,
  &(source-commit-digest: 3) => hash-entry,
  ? &(build-recipe-uri: 4) => tstr,
  ? &(slsa-provenance-uri: 5) => tstr,
  ; Optional RATS CMW (RFC 9999) of builder TEE
  ? &(builder-attestation-cmw: 6) => bstr,
  ; Detached binary/application code signature
  ? &(artifact-signature-uri: 7) => tstr,
  ; Code-signing key thumbprint, cert, or OIDC ID
  ? &(signer-identity: 8) => tstr
}

record-replay-map = {
  ; Explicit leaf-input and canonical tree-ordering profile
  &(tree-algorithm: 1) => "rfc6962_canonical" /
                          "scitt_mmr_v1" / tstr,
  ; Matches binary-digests root commitment
  &(merkle-root-digest: 2) => hash-entry,
  ; Number of chained records committed
  &(record-count: 3) => uint,
  ; Manifest + records for deterministic replay
  &(replay-bundle-uri: 4) => tstr,
  ; Optional detached leaf-hash sequence
  ? &(leaf-hashes-uri: 5) => tstr,
  ; URIs to witness or timestamp anchor proofs
  ? &(external-anchor-proofs: 6) => [ + tstr ],
  ; COSE Hash Alg ID for leaf/interior nodes (default -16)
  ? &(leaf-hash-alg: 7) => int,
  ; Application record media-type / format hook for leaf parsing
  ? &(record-format: 8) => tstr,
  ; Confirmed anchor proof bytes carried by value (e.g., OTS)
  ? &(external-anchor-proof-bytes: 9) => [ + bstr ],
  ; Issuer-declared maximum anchoring confirmation delay (sec)
  ? &(max-anchoring-delay-seconds: 10) => uint,
  ; Issuer-declared minimum anchor confirmations
  ? &(min-anchor-confirmations: 11) => uint
}

formal-proof-entry = {
  &(proof-scope: 1) => "protocol_spec" /
                       "implementation_invariant",
  &(prover-toolchain: 2) => "tla+" / "proverif" / "tamarin" /
                            "coq" / "lean" / "isabelle" / tstr,
  &(property-urn: 3) => tstr,
  &(proof-artifact-digest: 4) => hash-entry,
  &(proof-artifact-uri: 5) => tstr,
  ; Allows hotfix binaries to cite stable spec proof
  ? &(applies-to-spec-version: 6) => tstr
}
~~~~
{: #fig-provenance-cddl title="CDDL for SCITT Artifact Provenance Statement"}

When `timing-mode == embargoed-retrospective` (for example, shipping an urgent vulnerability fix before public patch disclosure), the Artifact Producer MUST populate `precommitted-source-digest` at deployment time. To prevent adversaries from brute-forcing a small security patch commit during the embargo window, Producers SHOULD compute `precommitted-source-digest` with a random salt (minimum 128 bits) and domain separator, and MUST reveal `precommitment-opening` on the post-embargo superseding statement so any Auditor can deterministically check `H(domain-separator || 0x00 || salt || canonical_source_digest) == precommitted-source-digest` once `embargo-until` passes.

### Deterministic Replay Tree Profiles and Record-Format Hook

When `artifact-type == "runtime_record_log"` (for example, a deployed AI agent recording tamper-evident chains of decisions, beliefs, and claims committed under a Merkle tree root and externally timestamped or witnessed), the Artifact Producer SHOULD populate `record-replay-provenance` so any third party can mechanically re-derive `merkle-root-digest` without trusting the Producer. Naming a hash tree algorithm alone is insufficient for offline interoperability unless leaf-input framing and canonical ordering are unambiguous; this profile defines two normative `tree-algorithm` profiles:

1. **`rfc6962_canonical`**: Leaves MUST be ordered strictly by 0-based `record_index` (`0 .. record-count - 1`) as enumerated in the replay bundle manifest. Each leaf hash is `MTH({d(i)}) = H(0x00 || d(i))` where `d(i)` is the exact canonical byte string of record `i` (or, for hash-preserving privacy-redacted rows, the published 32-byte original leaf hash carried in `leaf-hashes-uri`), and each interior node is `MTH(D[0:n]) = H(0x01 || MTH(D[0:k]) || MTH(D[k:n]))` where `k` is the largest power of 2 strictly less than `n` per Section 2.1 of {{RFC6962}}. Implementations MUST NOT duplicate trailing odd-level nodes (mitigating CVE-2012-2459 second-preimage ambiguity). The empty tree (`record-count == 0`) hashes to `H("")`.
2. **`scitt_mmr_v1`**: Leaf-input hashing, append-only node construction, and peak-bagging follow the Merkle Mountain Range profile in {{I-D.ietf-scitt-receipts-mmr-profile}}, enabling direct interoperability with Checkpointed Local Log and agent runtime record implementations.

Application-specific record schemas (such as agent decision logs or tool-execution traces) are intentionally outside the scope of this profile; Producers SHOULD populate the optional `record-format` field (e.g., a media type or URN) in `record-replay-map` so relying parties know how to parse individual leaves retrieved from `replay-bundle-uri` without defining bespoke statement schemas. Where external timestamp anchoring is used, Producers SHOULD carry confirmed, upgraded anchor proof bytes by value in `external-anchor-proof-bytes` (for example, an upgraded OpenTimestamps proof reissued after confirmation) rather than relying solely on URIs in `external-anchor-proofs`, which can stop resolving or serve different content over time.

~~~~
  Worked 2-leaf rfc6962_canonical derivation (leaf-hash-alg = -16):
    d(0) = UTF-8 bytes of record 0 (e.g., "rec-0")
    d(1) = UTF-8 bytes of record 1 (e.g., "rec-1")
    L0   = SHA-256(0x00 || d(0))
    L1   = SHA-256(0x00 || d(1))
    Root = SHA-256(0x01 || L0 || L1)   ; k = 1 (largest 2^m < 2)
    Check: merkle-root-digest.val == Root == binary-digests[0].val
~~~~
{: #fig-replay-example title="Canonical 2-Leaf RFC 6962 Replay Derivation"}

Where software distributions rely on detached application or firmware code signatures (such as package signing certificates, hardware vendor firmware signatures, or Sigstore/cosign bundles), Artifact Producers SHOULD bind those signatures to `binary-digests` via `artifact-signature-uri` and `signer-identity` so monitors can detect unauthorized or unlogged code-signing activity.

## Independent Reference-Value Rebuild and Replay Verification Statement

In remote attestation and software supply chains alike, trusting a single vendor to assert its own binary Reference Values or runtime record commitments creates a single point of compromise and leaves the transparency claim **self-asserted**. When an artifact declares `deterministic-reproducible` (build layer) or supplies `record-replay-provenance` (record layer), one or more **Independent Rebuilders / Replay Verifiers** either recompile `source-commit-digest` using `build-recipe-uri` or deterministically replay `replay-bundle-uri` to re-derive the byte-identical Merkle root, and register a corroborating SCITT statement:

~~~~ cddl
scitt-independent-rebuild = {
  &(schema-version: 1) => 1,
  ; CWT cti of scitt-artifact-provenance
  &(target-provenance-cti: 2) => bstr,
  &(verification-mode: 3) => "reproducible_build" /
                             "deterministic_replay",
  ; Required for reproducible_build
  ? &(source-commit-digest: 4) => hash-entry,
  ; Required for deterministic_replay
  ? &(replay-bundle-digest: 5) => hash-entry,
  ; Reproduced binary digests or Merkle root
  &(reproduced-digests: 6) => [ + hash-entry ],
  ; false logs a build or replay refutation
  &(match-confirmed: 7) => bool,
  &(verification-environment-uri: 8) => tstr,
  ? &(verifier-attestation-cmw: 9) => bstr,
  ; Disambiguating target issuer and canonical digest (0xa0 hdr)
  ? &(target-provenance-iss: 10) => tstr,
  ? &(target-provenance-digest: 11) => hash-entry
}
~~~~
{: #fig-rebuild-cddl title="CDDL for Independent Rebuild and Deterministic Replay Verification Statement"}

**Normative Per-Algorithm Digest Equality Rule**: A `scitt-independent-rebuild` statement with `match-confirmed == true` is valid ONLY if `reproduced-digests` includes a matching `(alg, val)` entry for **every** hash algorithm declared in the target provenance statement's `binary-digests` (and `record-replay-provenance.merkle-root-digest` when `verification-mode == "deterministic_replay"`), with byte-identical `val` across every algorithm. Consumers and Registration Policies MUST reject any statement asserting `match-confirmed == true` that omits a declared target algorithm or contains any digest mismatch (preventing contradictory claims and multi-algorithm cherry-picking).

Downstream consumers (including RATS Reference Value Providers and Verifiers) can require `k` independent `scitt-independent-rebuild` Transparent Statements with `match-confirmed == true` before promoting a component's claim from **self-asserted** to **mechanically verified**. Conversely, a signed statement with `match-confirmed == false` provides structured, logged cryptographic evidence of a reproducible-build discrepancy or failed record-chain replay.

## Accredited Third-Party Audit Statement

To separate *open-source visibility* from *certified third-party evaluation*-and to align with established frameworks such as Common Criteria {{ISO15408}}-an Accredited Security Evaluator registers a `scitt-audit-statement`:

~~~~ cddl
scitt-audit-statement = {
  &(schema-version: 1) => 1,
  ; Provenance or System Manifest cti
  &(target-statement-cti: 2) => bstr,
  &(audited-digests: 3) => [ + hash-entry ],
  ; e.g., "urn:iso:std:iso-iec:15408:eal5"
  &(evaluation-framework: 4) => tstr,
  ? &(protection-profile-uri: 5) => tstr,
  &(inspection-depth: 6) => "blackbox_binary" /
                            "nda_source_review" /
                            "public_source_review",
  ; Threat URNs verified by lab
  &(verified-threat-mitigations: 7) => [ + tstr ],
  &(audit-report-uri: 8) => tstr,
  ? &(audit-report-digest: 9) => hash-entry,
  ? &(valid-until: 10) => uint,
  ? &(target-statement-iss: 11) => tstr,
  ? &(target-statement-digest: 12) => hash-entry
}
~~~~
{: #fig-audit-cddl title="CDDL for Accredited Third-Party Audit Statement"}

Populating `audit-report-digest` is **RECOMMENDED** so consumers fetching `audit-report-uri` can verify that the referenced report document has not been altered post-hoc. Where `audit-report-digest` is omitted (for example, when an NDA-restricted portal serves per-reader watermarked copies), consumers can still cryptographically verify the Accredited Evaluator's signed structured claims (`audited-digests`, `evaluation-framework`, `inspection-depth`, and `verified-threat-mitigations`) directly from the SCITT Transparent Statement.

## Composite System Release Manifest

Complex services (such as multi-node confidential AI inference pipelines combining CPU TEEs, GPU/TPU accelerators, sandboxes, egress proxies, runtime record loggers, federated third-party models, and governance controls) require a **wider-ranging supply-chain artifact representing the system as a whole**. An Artifact Producer registers a `scitt-system-manifest` binding component Transparent Statements-and any cross-organization third-party service manifests-into a single loggable system topology:

~~~~ cddl
scitt-system-manifest = {
  &(schema-version: 1) => 1,
  &(system-id: 2) => tstr,         ; Matches CWT sub
  &(system-version: 3) => tstr,
  ; Falsifiable commitment to total TCB nodes in topology
  &(total-tcb-node-count: 4) => uint,
  &(components: 5) => [ + system-component-ref ],
  ? &(inter-component-channels: 6) =>
    [ + scitt-channel-binding-claim ],
  ? &(governance-policies: 7) => [ + system-governance-claim ],
  ; CWT cti of prior system manifest
  ? &(supersedes-cti: 8) => bstr,
  ? &(supersedes-digest: 9) => hash-entry,
  * $$system-manifest-extension
}

system-component-ref = {
  &(component-id: 1) => tstr,
  &(component-role: 2) => "foundational_tcb" /
                          "isolation_guardrail" /
                          "application_logic" /
                          "opaque_data_payload" /
                          "federated_remote_service",
  &(provenance-statement-cti: 3) => bstr,
  ; Embedded COSE Receipt (RFC 9942)
  &(provenance-receipt: 4) => bstr,
  ; Rebuilds, Replays & 3P Audits
  ? &(corroborating-statement-ctis: 5) => [ + bstr ],
  ; 3P SCITT manifest cti or URI
  ? &(remote-system-manifest-ref: 6) => bstr / tstr,
  ? &(provenance-statement-digest: 7) => hash-entry
}

scitt-channel-binding-claim = {
  &(source-component-id: 1) => tstr,
  &(target-component-id: 2) => tstr,
  &(protocol: 3) => "ra_tls_1_3" / "noise_attested" /
                    "pcie_tdisp" / tstr,
  ? &(attested-mutual: 4) => bool,
  ; Policy digest for controlled external I/O
  ? &(egress-policy-digest: 5) => hash-entry
}

system-governance-claim = {
  &(policy-urn: 1) => tstr,
  ? &(jurisdiction: 2) => tstr,
  &(enforcement-summary: 3) => tstr,
  ? &(evidence-uris: 4) => [ + tstr ]
}

; Standalone RFC 8610 extension-socket defaults
$$provenance-extension //= ()
$$system-manifest-extension //= ()
~~~~
{: #fig-system-cddl title="CDDL for Composite System Release Manifest"}

**Completeness Semantics (`total-tcb-node-count`) and Governance Evidence Boundary**: Declaring `total-tcb-node-count` alongside `inter-component-channels` and `federated_remote_service` references establishes a **falsifiable commitment**, not a self-proving inventory oracle. A Transparency Service or offline SCITT reader can verify internal consistency (`len(components) == total-tcb-node-count` for flat manifests), but cannot by itself prove that an operator omitted an undocumented hop. Independent detection of an unlisted component arises from external observation-such as an accredited third-party lab inspection, a runtime RATS Verifier appraising live Evidence and mutually attested inter-node channel bindings, or endpoint monitoring-which then cryptographically falsifies the logged `scitt-system-manifest`. Non-TCB host infrastructure (`untrusted_host` in {{I-D.laurie-rats-tmif}}) is intentionally excluded from `components` and `total-tcb-node-count`. Likewise, when `governance-policies` cite external evidence artifacts via `evidence-uris`, a matching cryptographic reference identifies the cited evidence packet; a separate application-layer check determines whether observed execution satisfied governance or approval requirements.

*Note on SCITT Composite Artifacts*: Under {{RFC9943}}, `scitt-system-manifest` operates without any modification to base SCITT primitives by referencing component `provenance-statement-cti` identifiers and embedding their `COSE Receipts` {{RFC9942}}. Future SCITT charter extensions may optionally define compact multi-statement Merkle batch receipts to reduce receipt size when bundling dozens of component statements.

# Registration Policies, Witness Quorums, and Log Assurance

## Transparency Service Registration Policy Rules

A SCITT Transparency Service supporting this profile MUST publish its Registration Policy {{RFC9943}} specifying:

1. **Accepted Issuer Trust Anchors and Non-Circular Key Binding**: Trusted anchors for Artifact Producers, Independent Rebuilders / Replay Verifiers, Accredited Evaluators, and Falsification Monitors. For independent open-source or third-party Issuers, Registration Policies MUST NOT rely solely on a public key co-hosted inside the Issuer's own mutable source repository; instead, policies SHOULD bind Issuer `iss` identifiers via one or more independent paths: WebPKI (`/.well-known/jwks.json` + Certificate Transparency {{RFC6962}}), DNSSEC/DANE, `did:web` / Key Event Logs, OIDC-issued signing certificates, witnessed key-rotation statements, or in-band **SCITT Trust Registry / Trust Declaration receipts** ({{I-D.ietf-scitt-software-use-cases}}), pinned by explicit key identifiers or thumbprints ({{RFC7638}}, {{RFC9679}}). Where a SCITT Trust Declaration receipt is used, it MUST satisfy **non-circularity**: the Trust Declaration (or its content-addressed Registration Policy digest hosted immutably under operator control) MUST commit to an authentication path independent of the mutable source repository being verified so relying parties can distinguish independently verified trust bindings from self-asserted keys.
2. **Structural Validation Checks**: Required schema invariants enforced at registration time, including rejecting `embargoed-retrospective` Provenance Statements that omit `precommitted-source-digest` or `embargo-until`, rejecting `scitt-independent-rebuild` statements lacking the digest field matching `verification-mode`, and rejecting `scitt-independent-rebuild` statements asserting `match-confirmed == true` whose `reproduced-digests` fail per-algorithm equality with the referenced provenance statement.
3. **Supersession Continuity and Linearity Checks**: Policy checks verifying that any `supersedes-cti` references an existing registered statement sharing the same logical CWT `sub`, authorized `iss`, strictly monotonic `iat`, and acyclic lineage. Registration Policies MAY additionally reject duplicate `supersedes-cti` predecessors to enforce strictly linear supersession chains.

## Single-Operator vs. Split-View-Resistant COSE Receipts

Real-world deployments progress through two distinct transparency-log assurance stages, both of which MUST be distinguishable from a `COSE Receipt` {{RFC9942}} and its accompanying checkpoint metadata:

1. **Operator-Signed Log Receipt (`unwitnessed_log`)**: The COSE Receipt contains a verifiable RFC 9942 Merkle inclusion proof (`vdp` in the unprotected header map) signed solely by the Transparency Service's key, without verified external split-view proofs. This prevents silent retroactive rewriting of entries already observed by a monitor, and represents a pragmatic intermediate deployment milestone. However, a compromised or coerced log operator could present divergent Merkle trees (a split-view attack) to targeted clients.
2. **Split-View-Resistant Receipt (`witnessed_log`)**: The Transparency Service's append-only log state is protected against single-operator equivocation. This profile specifies **witness-quorum checkpoint countersigning** (`k-of-n` independent Witnesses verifying consistency proofs and countersigning signed tree-head checkpoints) as **one baseline interoperable mechanism** for split-view protection; it is NOT intended to restrict SCITT's broader split-view protection architecture exclusively to witness countersigning. Other split-view mechanisms standardized by SCITT (such as Byzantine consensus-backed ledgers, verifiable gossip networks, or public external timestamp anchors) MAY satisfy the `witnessed_log` assurance bar when independently verifiable under Relying Party policy.

### Witness Receipt Encoding, Operator-Scoped Quorums, and Intersection Rules

When witness-quorum countersigning is used to satisfy `witnessed_log`:

* **Relying-Party-Owned Trust Configuration**: The witness set and the quorum threshold (`k-of-n`) applied by a Relying Party MUST come strictly from the Relying Party's own trust configuration, and MUST NOT be taken from the Transparency Service, a checkpoint, or a receipt. A witness operated by the Transparency Service's own operator MUST NOT count toward the witness quorum.
* **Receipt & Checkpoint Encoding**: Witness countersignatures over the Transparency Service's signed tree-head checkpoint are carried either inside the RFC 9942 receipt's unprotected header map (via a standardized COSE countersignature / witness-checkpoint header parameter) or alongside the receipt as a detached signed checkpoint bundle. Relying Parties MUST derive the expected root hash from the RFC 9942 inclusion proof and verify byte-for-byte equality with the `(log_id, tree_size, root_hash)` signed by the witnesses; any mismatch MUST fail closed.
* **Operator-Scoped Counting (Key Rollover Safety)**: Relying Parties MUST count `k-of-n` quorums over **distinct configured witness operators**, NEVER over raw signature or key counts. Two valid signatures generated by overlapping keys belonging to the same witness operator during key rollover MUST count as **1** witness. If a countersignature's key (`kid` / thumbprint) cannot be mapped to a configured witness operator in local policy, the Relying Party MUST ignore it (failing closed to insufficient quorum / `unwitnessed_log`). Where local policy enforces additional independence constraints (such as distinct legal jurisdictions), verifiers SHOULD track both **eligible distinct operators** (post-rollover deduplication) and **policy-independent quorum operators** separately.
* **Quorum Intersection (`2k - n > f`) and Epoch Rotation Pinning**: To prevent split-view attacks without equivocation (such as a `2-of-4` quorum where two disjoint pairs sign conflicting heads), quorum parameters MUST satisfy `2k - n > f` where `f` is the maximum tolerated faulty or colluding witness operators (at minimum `k > n / 2` for `f = 0`, e.g., `3-of-4`). Changes to the witness set or threshold are governed by the epoch transition rule below.
* **Witness-Set Epoch Transitions**: A change of witness set or quorum threshold is a change to the Relying Party's own trust configuration. The outgoing configuration (`E_old`, `k_old`) and the incoming configuration (`E_new`, `k_new`) MUST both come from that configuration, and each MUST satisfy the quorum intersection rule above. Nothing carried in a checkpoint, receipt, or transition evidence can add, remove, or replace a witness or change a threshold. So that unpinned rotation cannot reduce cross-epoch intersection to zero, a Relying Party MUST pin each transition in one of two ways:
  1. **Overlapping Configurations**: `k_old + k_new - u > f`, where `u` is the number of distinct witness operators configured in `E_old` and `E_new` combined, and `f` is the maximum number of faulty or colluding operators tolerated across both sets together. `u` counts operators, not observation domains: only the same operator carries its countersigning history across the transition, so operators that share an observation source are counted separately here, while each quorum remains subject to the counting and independence rules of this section. Any quorum of `E_old` and any quorum of `E_new` share at least `max(0, k_old + k_new - u)` operators (exactly that many when the independence rules do not further restrict which quorums are eligible), so when `k_old + k_new - u` exceeds `f`, every such pair of quorums shares at least one honest operator, which will not countersign a head inconsistent with one it countersigned under `E_old`. The Relying Party MAY then apply `E_new` directly.
  2. **Witnessed Transition Checkpoint**: Otherwise, the Relying Party MUST apply `E_new` only from a *transition checkpoint*: a signed tree-head checkpoint `(log_id, tree_size, root_hash)` that (a) carries the `log_id` of the log in the Relying Party's trust configuration; (b) is countersigned by at least `k_old` distinct operators of `E_old`, counted under the counting and independence rules of this section; and (c) where the Relying Party holds an earlier accepted checkpoint, has a tree size at least that of the latest one and is consistent with it. Relying Parties SHOULD also require countersignatures from at least `k_new` distinct operators of `E_new` on the same checkpoint. A transition checkpoint is evidence that the log state at the boundary was witnessed under the outgoing configuration; it does not authorize a configuration change. After applying `E_new`, the Relying Party MUST accept a checkpoint on the strength of `E_new` countersignatures only if it is consistent with the transition checkpoint: a later checkpoint MUST extend it, and an earlier one (for example, a historical tree head re-witnessed under Section 7.2) MUST be a prefix of it, in each case shown by a Merkle consistency proof (for example, Section 2.1.2 of {{RFC6962}}). The Relying Party retains an applied transition checkpoint as part of its trust configuration; it stays in force across later transitions of either kind until a later transition checkpoint replaces it, and a transition under (1) does not clear it. This rule does not change how checkpoints accepted under one configuration are kept consistent with each other, which continues to rest on the quorum intersection rule above. Any failure MUST fail closed.
* **Shared-Source Observation Independence**: Witnesses count toward a quorum only if they are independent of the log and of each other. Two witnesses are not independent if they share an operator or if their views of the log derive from the same observation source (for example, the same unverified fetch path, mirror, upstream proxy, or identical software/key infrastructure without cross-witness gossip); such witnesses constitute a single observation failure domain and MUST NOT be counted as independent witnesses toward `k`.

| Case | Scenario | Eligible Ops | Quorum Count | Outcome | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Ops A, B, C (`k=3, n=4`) sign matching root independently | 3 | 3 | **PASS** | 3 distinct ops; `2(3)-4 = 2 > 0`; root matches receipt. |
| 2 | Op A (old + new rollover keys) + Op B (`k=3`) | 2 | 2 | **FAIL** | Op A counts once despite 2 valid rollover keys. |
| 3 | Ops A, B, C sign detached checkpoint with stale root | 0 | 0 | **FAIL** | Detached checkpoint root/size != receipt inclusion root. |
| 4 | Ops A, B + 1 unmapped unknown `kid` (`k=3`) | 2 | 2 | **FAIL** | Unknown key ignored; fails closed at `2 < 3`. |
| 5 | Ops A, B, C all poll one shared mirror without gossip | 3 | 1 | **FAIL** | Shared single observation source counts as 1 view. |
| 6 | Ops A, B in same jurisdiction (`k=2`, strict cross-jur policy) | 2 | 1 | **FAIL** | Both ops eligible (`2` under baseline), `1` under strict policy. |
{: #tab-witness-policy title="Worked Witness-Quorum Policy Evaluation Examples"}

### External Timestamp Anchors and Verification Reporting

External timestamp anchoring and witness quorums play **complementary** roles rather than acting as drop-in substitutes: witnesses (or gossip networks) bring log views together, while public anchors establish *when* a checkpoint existed and make conflicting views conclusive proof of equivocation. Where deployments rely on external timestamp anchoring:

* **Public Append-Only Venue Requirement**: An external anchor provides split-view detection only if it is recorded in a **public, append-only venue** that all Relying Parties and monitors can consult, the anchored value commits to the log's signed checkpoint `(log_id, tree_size, root_hash)`, and the Relying Party checks the checkpoint it received against that anchor. A timestamp from an {{RFC3161}} time-stamping authority (TSA) alone shows only that a checkpoint existed no later than a given time; because a TSA neither inspects nor publishes what it stamps, an operator can privately timestamp two divergent checkpoints without exposing equivocation.
* **Equivocation Definition**: Two valid checkpoints authenticated for the same log at the same tree size with **different roots** prove equivocation. Two differently signed checkpoints sharing the same log origin, tree size, and root hash represent a duplicate issuance, not a fork.
* **Pending Anchors, Deadlines, and Clock Tolerance**: A Relying Party whose policy requires anchoring MUST treat a checkpoint with no confirmed anchor as *not yet established* and MUST NOT rely on it. If no confirmed anchor is obtained within the issuer's declared `max-anchoring-delay-seconds`, the checkpoint MUST be rejected. Confirmed, upgraded proof bytes MUST travel by value in a reissued receipt or bundle (a Relying Party MAY fetch an upgrade from a calendar for convenience, but verification depends on the confirmed proof bytes). Delay checks MUST identify the anchor timestamp field used (for example, the block header timestamp from a chain independently validated by the verifier, rather than median time past) and MUST refuse declared delays shorter than the anchor venue's timestamp tolerance (for example, `7,200` seconds for Bitcoin block headers) as uncheckable. Where `min-anchor-confirmations` is declared by the issuer, the verifier MUST apply its own minimum confirmation depth on top.
* **Optional Public Checkpoint Index**: An issuer anchoring checkpoints MAY publish each checkpoint in a public, append-only checkpoint index keyed by `(log_id, tree_size, root_hash)` so monitors can discover sibling views; however, such an index moves view comparison one level up and does not by itself guarantee that two clients see the same index head.
* **Mandatory Verification Basis Reporting**: Every verification result emitted by a consumer or verifier MUST explicitly state **which checks were performed** (a witness quorum, an external anchor, cross-view comparison, or a combination), distinguishing "anchor inclusion verified, no cross-view comparison performed" from "witness quorum verified" or "equivocation detected".

# Statement Lifecycle, Embargo Release, and Falsification Events

Because append-only SCITT ledgers never mutate or delete historical entries, state transitions over an artifact's lifecycle are recorded by registering subsequent Signed Statements sharing the same stable logical CWT `sub` and linking backward via `supersedes-cti` (and SHOULD include `supersedes-digest`):

1. **Post-Embargo Disclosure Completion**: When `embargo-until` expires, the Artifact Producer registers an updated `scitt-artifact-provenance` statement setting `supersedes-cti` to the original embargoed statement's `cti`, updating `visibility-mode` to `public-source`, publishing the repository URI, and (where salted pre-commitment was used) populating `precommitment-opening` so Auditors can deterministically re-derive `precommitted-source-digest`.
2. **Firmware Hotfixes with Stable Protocol Proofs**: When shipping an urgent security patch to firmware whose protocol specification was formally verified (`proof-scope == "protocol_spec"`), the Producer registers a new Provenance Statement under the same logical CWT `sub` and authorized `iss` with updated `binary-digests`, `build-provenance`, monotonic `iat`, and `supersedes-cti`, referencing `applies-to-spec-version` without blocking deployment on re-proving unchanged protocol models.
3. **Falsification and Revocation Statements**: If an Artifact Producer revokes a compromised build, or an authorized Monitor proves falsification (e.g., `match-confirmed == false` in `scitt-independent-rebuild` for a broken build or failed deterministic replay, or a hardware vulnerability invalidating a mitigation), registering that statement on the SCITT Transparency Service creates a timestamped, receipt-backed proof. Operational monitors MAY translate these newly registered SCITT statements into real-time push notifications (such as Security Event Tokens {{RFC8417}} over the OpenID Shared Signals Framework) to trigger immediate enforcement at downstream gateways.
4. **Forked Supersession Chains (Equivocation Handling)**: If two distinct valid statements (`B` and `C`) both cite the same predecessor (`supersedes-cti == A`) on a permissive log or across federated logs, or if a cycle is detected in `supersedes-cti` references, Relying Parties and Auditors MUST report conflicting heads and treat the artifact's current lifecycle state as **undetermined / equivocated**. Consumers MUST NOT silently break ties using `iat` timestamps or arbitrary receipt/input ordering.

# Informative Bridge to Remote Attestation (RATS)

SCITT Transparent Statements prove that an artifact's digest, build provenance, runtime record root, and audit claims are logged and falsifiable in the supply chain, **not** that a remote server is currently executing that artifact inside genuine hardware isolation. Conversely, RATS Evidence proves what digest is executing at runtime, **not** its supply-chain transparency.

When combined with {{I-D.laurie-rats-tmif}}:

1. A RATS Endorser or Reference Value Provider ingests verified SCITT Transparent Statements (`scitt-artifact-provenance`, `scitt-independent-rebuild`, `scitt-audit-statement`, and/or `scitt-system-manifest`).
2. The Endorser maps the verified SCITT properties into the 5-Dimension `transparency-vector-map` inside a RATS CoRIM conditional endorsement {{I-D.ietf-rats-corim}} or standalone TMIF CMW {{RFC9999}}, attaching the compact SCITT `COSE Receipt` {{RFC9942}} (bound to `provenance-statement-cti` via `scitt-receipt-ref`) in `supply-chain-receipts` and propagating predecessor linkage (`supersedes-cti`) into RATS endorsement chaining (`supersedes`) using identical COSE Hash Algorithm IDs {{RFC9054}}.
3. During runtime appraisal, the RATS Verifier matches live TEE Evidence and runtime event logs against `binary-digests`, verifies that live attested TCB nodes match `total-tcb-node-count` (providing external runtime falsification if an unlogged component is present), and optionally verifies the attached `COSE Receipt` against its configured SCITT Transparency Service and Witness trust anchors-without requiring RATS protocols to define or operate transparency logs.

# Security Considerations

## Split-View Attacks, Witness Independence, and Algorithm Diversity

An unwitnessed Transparency Service can mount a targeted split-view attack by signing an inclusion receipt over an ephemeral branch shown only to one victim. Deployments protecting high-sensitivity user data MUST require `witnessed_log` receipts backed by organizationally, jurisdictionally, and observation-path independent Witnesses configured strictly in the Relying Party's own trust store, satisfying the `2k - n > f` quorum intersection and epoch-rotation pinning rules in Section 4.2.1.

A witness selected, paid, or contracted by the Transparency Service operator can be a separate legal organization and still not be independent of it. Because a Relying Party holding only a receipt cannot cryptographically test organizational capture, any witness quorum ultimately rests on the assumption that the configured witnesses do not collude. Similarly, two conflicting checkpoints can both be externally anchored; a verifier reporting successful anchoring MUST state whether it also compared authenticated views or verified a witness quorum under its own trust policy (Section 4.2.2).

To mitigate monoculture cryptographic failure across long-lived witness networks, deployments SHOULD encourage **signature algorithm diversity** across witness operators (spanning at least two distinct algorithm families or adopting composite classical + post-quantum signatures such as `ML-DSA-65 + Ed25519` as standardized in COSE) so compromise of a single signature algorithm does not forge a full `k-of-n` witness quorum.

## Superseded-Statement Replay, Long-Term Validity, and Post-Quantum Agility

Because SCITT `COSE Receipts` {{RFC9942}} prove historical inclusion in an append-only ledger and remain cryptographically verifiable as long as their signature algorithms and trust anchors remain sound and unrevoked, a malicious intermediary can attempt a **freeze or rollback attack** by presenting an older, superseded Transparent Statement (for instance, a prior `scitt-artifact-provenance` or `scitt-system-manifest` claiming higher transparency before a regression or revocation was logged). Consumers MUST NOT assume that a valid `COSE Receipt` alone proves a statement is the *latest* state for a given `sub`. High-assurance relying consumers and RATS Endorsers SHOULD verify currency by querying the Transparency Service (e.g., via SCRAPI {{I-D.ietf-scitt-scrapi}}) for any newer statement linking via `supersedes-cti`, checking for equivocating forks (Section 5), enforcing bounded acceptance windows on downstream endorsements, and subscribing to asynchronous falsification/revocation feeds.

Because provenance records and security audit trails may require verification across multi-year hardware lifecycles that outlive classical public-key algorithms (e.g., under future quantum threats), Transparency Services and archival monitors SHOULD support cryptographic agility toward post-quantum COSE signature algorithms (e.g., `ML-DSA`) and SHOULD periodically **re-witness or archive-timestamp** historical Merkle tree heads under stronger hash and signature algorithms (analogous to Evidence Record Syntax archive renewal {{RFC4998}}) prior to algorithm retirement.

## Confidentiality During Vulnerability Embargoes

Registering `embargoed-retrospective` statements prior to public vulnerability disclosure MUST NOT leak exploit details in cleartext metadata. Issuers SHOULD commit domain-separated, high-entropy salted hashes in `precommitted-source-digest`, reveal `precommitment-opening` only on the post-embargo superseding statement, and omit fine-grained vulnerability descriptions until `embargo-until` passes.

## Denial-of-Service and False Contradiction Claims

If unauthenticated actors could register arbitrary `match-confirmed == false` rebuild/replay statements or falsification claims, attackers could trigger denial-of-service revocations against legitimate deployments. Transparency Services MUST enforce authenticated Issuer identities via Registration Policies, and downstream consumers MUST require reproducible counter-evidence or trusted Monitor anchors before acting on contradiction statements.

# IANA Considerations

IANA is requested to register the following CBOR media types in the "Media Types" registry and assign CoAP Content-Formats as needed for SCRAPI {{I-D.ietf-scitt-scrapi}} transport:

* `application/scitt-tmif-provenance+cbor`: `scitt-artifact-provenance` payload (Section 3.2).
* `application/scitt-tmif-rebuild+cbor`: `scitt-independent-rebuild` payload (Section 3.3).
* `application/scitt-tmif-audit+cbor`: `scitt-audit-statement` payload (Section 3.4).
* `application/scitt-tmif-system+cbor`: `scitt-system-manifest` payload (Section 3.5).

# Implementation Status

Note to RFC Editor: Please remove this section before publication (per {{RFC7942}}).

This section records the status of known implementations, readers, and conformance test suites exercising this profile at the time of posting (per {{RFC7942}}):

* **TITAN Capital Forensics (`tmif-profile-audit`, Shady Ismail)**: Strict RFC 8610 CDDL parser checks (Rust `cddl`), Z3 SMT formal invariant proofs (`T1`-`T6`), and deterministic CBOR / `COSE_Sign1` conformance vectors (`V1`-`V9`).
* **ActionState Checkpointed Local Log (Steven Mih)**: Open implementations in Python, Rust, Go, and TypeScript aligning Merkle Mountain Range logs and conformance vectors with `scitt_mmr_v1` ({{I-D.ietf-scitt-receipts-mmr-profile}}) and `record-format`.
* **sebbi.pro Anchoring Vectors (Justin Dobson)**: Live Transparency Service anchoring checkpoints via OpenTimestamps to Bitcoin alongside MMR and CCF receipts, with 11 self-contained anchoring conformance vectors (`AV-1`-`AV-11`, `https://sebbi.pro/anchor-vectors`, independently reproduced by Laurent Lemonnier and against Bitcoin block 980018 by Tiago Pinto).
* **AMEP Conformance Suite (Staford Titus Selvaraj)**: Apache-2.0 witness-independence, log-operator exclusion, quorum-shortfall, and confirmation-delay test vectors (`https://github.com/stafordtituss/amep`).
* **Early Offline Readers & Conformance Vector Contributions**: Independent CBOR/`COSE_Sign1` readers, CDDL validators, and test vectors reported on `scitt@ietf.org` by Konrad Gruszka (`b7n0de`, 19 `COSE_Sign1` vectors dual-licensed under BSD-3-Clause and MIT), Thomas Meister (DFR, 8 canonical RFC 6962 Merkle vectors), Laurent Lemonnier (Isoluce, Apache-2.0 pinned signed forked-supersession and governance-evidence vectors at `https://github.com/Laurent-Lemonnier/dps-scitt-decision-layer`), Songbo Bu (5 JSON witness-rollover and cross-jurisdiction quorum cases), and Nicholas Michael Kornoelje (Kylord Studios, composite post-quantum fixtures).
* **Planned Implementations**: GRASP (Laurie Scheepers / CodeTonight, `https://github.com/CodeTonight-SA/grasp`) currently implements the companion RATS JSON/JWS standalone endorsement ({{I-D.laurie-rats-tmif}}) and plans to implement `scitt-artifact-provenance` (`runtime_record_log`) registration once `-01` CDDL stabilizes.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank Yogesh Deshpande, John Geater, Thomas Fossati, Henk Birkholz, Kathleen Moriarty, Ned Smith, Daniel Masny, Mike Ounsworth, Shalini Sharma, Zhang Jun, Muhammad Usama Sardar, and Tom Sato for the IETF 127 discussions that shaped this SCITT Profile.

The authors thank Shady Ismail (TITAN Capital Forensics) for his dual-draft RFC 8610 CDDL audit, Z3 formal proofs (`match-confirmed`, witness quorum intersection, supersession DAG acyclicity, and wire-type harmonization), and CBOR/`COSE_Sign1` vectors; Konrad Gruszka (`b7n0de`) for strict CDDL validation, receipt-encoding review, and 19 BSD-3-Clause/MIT `COSE_Sign1` conformance vectors; Laurent Lemonnier (Isoluce) for offline reader feedback on deterministic replay leaf inputs, root-keyed equivocation wording, forked supersession, salted embargo openings, audit-report digests, governance evidence boundaries, and `total-tcb-node-count` semantics; Thomas Meister (DFR) for RFC 6962 canonical tree / MMR alignment, conformance vectors, and non-circular Trust Registry review; Songbo Bu for operator-scoped witness counting, key-rollover, and cross-jurisdiction test cases; Staford Titus Selvaraj (AMEP) for relying-party witness configuration, shared-source witness independence, and cryptographic agility review; Justin Dobson (`sebbi.pro`) for by-value anchor proof rules, pending/deadline semantics, and the `AV-1`-`AV-11` anchoring test vectors; Pablo Etcheverry (Rama) for public append-only anchor vs. RFC 3161 TSA split-view analysis; Nicholas Michael Kornoelje (Kylord Studios) for post-quantum agility, archive re-witnessing, and composite signature fixtures; Tiago Pinto for `(iss, cti)` cross-statement reference review and independent Bitcoin block-time / tolerance verification; Steven Mih (ActionState) for `record-format`, MMR alignment, and SCITT common-layer coordination; Dick Brooks for SCITT Trust Registry / `draft-ietf-scitt-software-use-cases` alignment; Robin Bryce for clarifying extensible split-view protection mechanisms; Laurie Scheepers (CodeTonight / GRASP) and Todd Kirton (`corebondtech`) for runtime record-layer replay and verification-basis feedback; and Jie Cai (OPPO / OPLUS) for system-wide node completeness, application code-signature bindings, inter-component link attestation, and federated third-party model manifests.
