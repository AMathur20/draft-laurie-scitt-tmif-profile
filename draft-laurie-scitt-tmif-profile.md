---
title: "A SCITT Profile for Falsifiable System Transparency and Software Provenance"
abbrev: "SCITT-TMIF"
category: info

docname: draft-laurie-scitt-tmif-profile-00
submissiontype: IETF
number:
date: 2026-11-30
consensus: true
v: 3

# Add this block to override and silence the automatic Git-tracker scanner:
venue:
  group: "Supply Chain Integrity, Transparency, and Trust (scitt)"
  mail: "scitt@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/scitt/"
  repo: false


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
  RFC9052:
  RFC9597:
  RFC9942:
  RFC9943:
  I-D.ietf-scitt-scrapi:

informative:
  RFC6962:
  RFC7638:
  RFC8417:
  RFC9334:
  RFC9679:
  RFC9999:
  I-D.ietf-rats-corim:
  I-D.laurie-rats-tmif:
    title: "Transparency Metadata Endorsements and Appraisal Claims for Remote Attestation (TMIF)"
    author:
      - ins: B. Laurie
      - ins: A. Mathur
      - ins: T. Santoro
      - ins: P. Anthonysamy
      - ins: S. de Haas
    date: 2026-11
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

This document specifies a SCITT Profile for registering four composable categories of transparency metadata statements: (1) Artifact Provenance and Disclosure Statements (supporting digest-only, NDA-auditor, public-binary, embargoed or contemporaneous open-source releases, and tamper-evident runtime record chains), (2) Independent Reference-Value Rebuild and Deterministic Replay Verification Statements, (3) Third-Party Security Audit Statements, and (4) Composite System Release Manifests. It also defines SCITT Registration Policy profiles distinguishing single-operator logs from witness-quorum co-signed logs, specifies out-of-band Issuer key binding and predecessor-linked anti-rollback chaining, and describes an informative bridge for consuming resulting SCITT Transparent Statements inside Remote Attestation Procedures (RATS).

--- note_About_This_Document

This note is to be removed before publishing as an RFC.

Status information for this document may be found at <https://datatracker.ietf.org/doc/draft-laurie-scitt-tmif-profile/>.

Discussion of this document takes place on the Supply Chain Integrity, Transparency, and Trust (SCITT) Working Group mailing list (`mailto:scitt@ietf.org`), which is archived at <https://mailarchive.ietf.org/arch/browse/scitt/>.

Source for this draft and an issue tracker can be found at <https://github.com/sarahdeh/draft-TMIF>.

--- middle

# Introduction

Testing and point-in-time reviews can demonstrate the presence of software vulnerabilities or backdoors, but never their permanent absence. Consequently, high-assurance distributed services-such as confidential cloud AI platforms, deployed autonomous AI agents, secure messaging backends, and critical infrastructure firmware-rely on **falsifiability**: structuring software supply chains, runtime record chains, and release ledgers so that any accidental bug, altered behavioral log, or deliberate insider subversion carries a high probability of independent external discovery.

When evaluated independently of live hardware remote attestation, software and system transparency is fundamentally a supply-chain accountability problem matching the IETF SCITT Architecture {{RFC9943}}. SCITT already standardizes the core primitives for Signed Statements, Transparency Services, Registration Policies, and verifiable Merkle inclusion proofs carried in COSE Receipts {{RFC9942}}. However, SCITT leaves domain-specific claim schemas, embargoed source disclosure lifecycles, tamper-evident runtime record bundles, multi-party reproducible-build and deterministic-replay corroboration, and composite multi-component system manifests to SCITT Profiles.

## Scope and Companion RATS Specification

This document factors the supply-chain transparency, log witnessing, and artifact provenance layer out of `draft-laurie-tmif-02` into a standalone SCITT Profile:

* **This Document (SCITT Scope)**: Profiles COSE Signed Statement headers {{RFC9597}} {{RFC9943}}, defines Concise Data Definition Language (CDDL) {{RFC8610}} payload schemas for component, runtime record-chain, and whole-system transparency statements, distinguishes single-operator vs. witness-quorum COSE Receipts {{RFC9942}}, and defines append-only lifecycle statements for embargo expiration, predecessor-linked supersession, and falsification reporting.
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

Every Signed Statement conforming to this profile MUST be encoded as a `COSE_Sign1` structure {{RFC9052}} adhering to SCITT Signed Statement header rules {{RFC9943}}:

1. **`content_type` (Header Label 3)**: MUST be set to one of the four CBOR media types registered in Section 8 (`application/scitt-tmif-provenance+cbor`, `application/scitt-tmif-rebuild+cbor`, `application/scitt-tmif-audit+cbor`, or `application/scitt-tmif-system+cbor`).
2. **`cwt_claims` (Header Label 15, {{RFC9597}})**: MUST include:
   * `iss` (1): URI or DID identifying the Issuer.
   * `sub` (2): Canonical artifact URN or content-addressed digest URI identifying the software binary, firmware image, model weight, runtime record chain, or composite system release being described (enabling efficient SCRAPI lookup of all statements concerning the same artifact).
   * `iat` (6): Issuance timestamp.
   * `cti` (7): Globally unique CWT ID for cross-statement referencing (e.g., Audit, Rebuild/Replay, or Supersession statements referencing an earlier Provenance statement).

## Artifact Provenance and Disclosure Statement

An Artifact Producer registers a `scitt-artifact-provenance` statement prior to deploying a component (firmware, OS image, sandbox binary, or ML model artifact) or when anchoring a checkpoint of a tamper-evident runtime record chain (`runtime_record_log`). This schema explicitly disambiguates **digest-only** publication from **public binary** or **public source** access, captures **embargoed retrospective disclosure** windows (such as coordinated security patches), separates **protocol/design formal proofs** from **per-binary implementation proofs**, binds optional application/binary code signatures, supports **deterministic runtime record replay**, and enables **predecessor-linked supersession** via `supersedes-cti`:

~~~~ cddl
scitt-artifact-provenance = {
  &(schema-version: 1): 1,
  &(artifact-id: 2): tstr,           ; Matches CWT sub
  &(artifact-version: 3): tstr,
  &(artifact-type: 4): "firmware" / "bootloader" / "kernel" /
                       "sandbox" / "application" /
                       "model_weights" / "runtime_record_log" /
                       tstr,
  ; Expected Reference Values or runtime record root
  &(binary-digests: 5): [ + hash-entry ],
  &(visibility-mode: 6): &(
    digest-only: 1,        ; Only binary-digests are public
    auditor-restricted: 2, ; Accessible to accredited 3P auditors
    public-binary: 3,      ; Binary or record bundle downloadable
    public-source: 4       ; Source code publicly inspectable
  ),
  &(disclosure-schedule: 7): disclosure-schedule-map,
  ? &(build-provenance: 8): build-provenance-map,
  ? &(formal-proofs: 9): [ + formal-proof-entry ],
  ? &(artifact-uris: 10): [ + tstr ],
  ? &(record-replay-provenance: 11): record-replay-map,
  ; CWT cti of superseded statement
  ? &(supersedes-cti: 12): bstr,
  * $$provenance-extension
}

hash-entry = {
  ; COSE Hash Algorithm ID (e.g., -16 for SHA-256)
  &(alg: 1): int / tstr,
  &(val: 2): bstr
}

disclosure-schedule-map = {
  &(timing-mode: 1): &(
    audit-time-only: 1,
    embargoed-retrospective: 2,
    pre-deployment: 3
  ),
  ; Epoch seconds when source/binary unlocks
  ? &(embargo-until: 2): uint,
  ; Prevents post-embargo source swap
  ? &(precommitted-source-digest: 3): hash-entry,
  ? &(embargo-rationale: 4): "security_patch" /
                             "commercial_window" / tstr
}

build-provenance-map = {
  &(reproducibility-mode: 1): &(
    unverified-build: 0,
    attested-isolated-builder: 1,
    deterministic-reproducible: 2
  ),
  &(source-repo-uri: 2): tstr,
  &(source-commit-digest: 3): hash-entry,
  ? &(build-recipe-uri: 4): tstr,
  ? &(slsa-provenance-uri: 5): tstr,
  ; Optional RATS CMW (RFC 9999) of builder TEE
  ? &(builder-attestation-cmw: 6): bstr,
  ; Detached binary/application code signature
  ? &(artifact-signature-uri: 7): tstr,
  ; Code-signing key thumbprint, cert, or OIDC ID
  ? &(signer-identity: 8): tstr
}

record-replay-map = {
  &(tree-algorithm: 1): "rfc6962" / "scitt_merkle" / tstr,
  ; Matches binary-digests root commitment
  &(merkle-root-digest: 2): hash-entry,
  ; Number of chained records committed
  &(record-count: 3): uint,
  ; Manifest + records for deterministic replay
  &(replay-bundle-uri: 4): tstr,
  ; Optional detached leaf-hash sequence
  ? &(leaf-hashes-uri: 5): tstr,
  ; URIs to witness or timestamp anchor proofs
  ? &(external-anchor-proofs: 6): [ + tstr ]
}

formal-proof-entry = {
  &(proof-scope: 1): "protocol_spec" /
                     "implementation_invariant",
  &(prover-toolchain: 2): "tla+" / "proverif" / "tamarin" /
                          "coq" / "lean" / "isabelle" / tstr,
  &(property-urn: 3): tstr,
  &(proof-artifact-digest: 4): hash-entry,
  &(proof-artifact-uri: 5): tstr,
  ; Allows hotfix binaries to cite stable spec proof
  ? &(applies-to-spec-version: 6): tstr
}
~~~~
{: #fig-provenance-cddl title="CDDL for SCITT Artifact Provenance Statement"}

When `timing-mode == embargoed-retrospective` (for example, shipping an urgent vulnerability fix before public patch disclosure), the Artifact Producer MUST populate `precommitted-source-digest` at deployment time. Once `embargo-until` passes and the source tree is published, any Auditor can verify that the disclosed source matches the pre-committed hash logged prior to deployment.

When `artifact-type == "runtime_record_log"` (for example, a deployed AI agent recording tamper-evident chains of decisions, beliefs, and claims committed under an {{RFC6962}} Merkle tree root and externally timestamped or witnessed), the Artifact Producer SHOULD populate `record-replay-provenance` with the manifest, leaf hashes, and anchor-proof URIs so any third party can mechanically re-derive `merkle-root-digest` without trusting the Producer.

Where software distributions rely on detached application or firmware code signatures (such as package signing certificates, hardware vendor firmware signatures, or Sigstore/cosign bundles), Artifact Producers SHOULD bind those signatures to `binary-digests` via `artifact-signature-uri` and `signer-identity` so monitors can detect unauthorized or unlogged code-signing activity.

## Independent Reference-Value Rebuild and Replay Verification Statement

In remote attestation and software supply chains alike, trusting a single vendor to assert its own binary Reference Values or runtime record commitments creates a single point of compromise and leaves the transparency claim **self-asserted**. When an artifact declares `deterministic-reproducible` (build layer) or supplies `record-replay-provenance` (record layer), one or more **Independent Rebuilders / Replay Verifiers** either recompile `source-commit-digest` using `build-recipe-uri` or deterministically replay `replay-bundle-uri` to re-derive the byte-identical Merkle root, and register a corroborating SCITT statement:

~~~~ cddl
scitt-independent-rebuild = {
  &(schema-version: 1): 1,
  ; CWT cti of scitt-artifact-provenance
  &(target-provenance-cti: 2): bstr,
  &(verification-mode: 3): "reproducible_build" /
                           "deterministic_replay",
  ; Required for reproducible_build
  ? &(source-commit-digest: 4): hash-entry,
  ; Required for deterministic_replay
  ? &(replay-bundle-digest: 5): hash-entry,
  ; Reproduced binary digests or Merkle root
  &(reproduced-digests: 6): [ + hash-entry ],
  ; false logs a build or replay refutation
  &(match-confirmed: 7): bool,
  &(verification-environment-uri: 8): tstr,
  ? &(verifier-attestation-cmw: 9): bstr
}
~~~~
{: #fig-rebuild-cddl title="CDDL for Independent Rebuild and Deterministic Replay Verification Statement"}

Downstream consumers (including RATS Reference Value Providers and Verifiers) can require `k` independent `scitt-independent-rebuild` Transparent Statements with `match-confirmed == true` before promoting a component's claim from **self-asserted** to **mechanically verified**. Conversely, a signed statement with `match-confirmed == false` provides structured, logged cryptographic evidence of a reproducible-build discrepancy or failed record-chain replay.

## Accredited Third-Party Audit Statement

To separate *open-source visibility* from *certified third-party evaluation*-and to align with established frameworks such as Common Criteria {{ISO15408}}-an Accredited Security Evaluator registers a `scitt-audit-statement`:

~~~~ cddl
scitt-audit-statement = {
  &(schema-version: 1): 1,
  ; Provenance or System Manifest cti
  &(target-statement-cti: 2): bstr,
  &(audited-digests: 3): [ + hash-entry ],
  ; e.g., "urn:iso:std:iso-iec:15408:eal5"
  &(evaluation-framework: 4): tstr,
  ? &(protection-profile-uri: 5): tstr,
  &(inspection-depth: 6): "blackbox_binary" /
                          "nda_source_review" /
                          "public_source_review",
  ; Threat URNs verified by lab
  &(verified-threat-mitigations: 7): [ + tstr ],
  &(audit-report-uri: 8): tstr,
  ? &(audit-report-digest: 9): hash-entry,
  ? &(valid-until: 10): uint
}
~~~~
{: #fig-audit-cddl title="CDDL for Accredited Third-Party Audit Statement"}

## Composite System Release Manifest

Complex services (such as multi-node confidential AI inference pipelines combining CPU TEEs, GPU/TPU accelerators, sandboxes, egress proxies, runtime record loggers, federated third-party models, and governance controls) require a **wider-ranging supply-chain artifact representing the system as a whole**. An Artifact Producer registers a `scitt-system-manifest` binding component Transparent Statements-and any cross-organization third-party service manifests-into a single loggable system topology:

~~~~ cddl
scitt-system-manifest = {
  &(schema-version: 1): 1,
  &(system-id: 2): tstr,         ; Matches CWT sub
  &(system-version: 3): tstr,
  ; Prevents silent omission of TCB hops
  &(total-tcb-node-count: 4): uint,
  &(components: 5): [ + system-component-ref ],
  ? &(inter-component-channels: 6): [ + channel-binding-claim ],
  ? &(governance-policies: 7): [ + system-governance-claim ],
  ; CWT cti of prior system manifest
  ? &(supersedes-cti: 8): bstr,
  * $$system-manifest-extension
}

system-component-ref = {
  &(component-id: 1): tstr,
  &(component-role: 2): "foundational_tcb" /
                        "isolation_guardrail" /
                        "application_logic" /
                        "opaque_data_payload" /
                        "federated_remote_service",
  &(provenance-statement-cti: 3): bstr,
  ; Embedded COSE Receipt (RFC 9942)
  &(provenance-receipt: 4): bstr,
  ; Rebuilds, Replays & 3P Audits
  ? &(corroborating-statement-ctis: 5): [ + bstr ],
  ; 3P SCITT manifest cti or URI
  ? &(remote-system-manifest-ref: 6): bstr / tstr
}

channel-binding-claim = {
  &(source-component-id: 1): tstr,
  &(target-component-id: 2): tstr,
  &(protocol: 3): "ra_tls_1_3" / "noise_attested" /
                  "pcie_tdisp" / tstr,
  ? &(attested-mutual: 4): bool,
  ; Policy digest for controlled external I/O
  ? &(egress-policy-digest: 5): hash-entry
}

system-governance-claim = {
  &(policy-urn: 1): tstr,
  ? &(jurisdiction: 2): tstr,
  &(enforcement-summary: 3): tstr,
  ? &(evidence-uris: 4): [ + tstr ]
}
~~~~
{: #fig-system-cddl title="CDDL for Composite System Release Manifest"}

Declaring `total-tcb-node-count` alongside `inter-component-channels` and `federated_remote_service` references allows Auditors and downstream RATS Verifiers to confirm full multi-node and cross-organization topology completeness, preventing unlogged components or unattested third-party model hops from silently degrading system security below the evaluated component tiers.

*Note on SCITT Composite Artifacts*: Under {{RFC9943}}, `scitt-system-manifest` operates without any modification to base SCITT primitives by referencing component `provenance-statement-cti` identifiers and embedding their `COSE Receipts` {{RFC9942}}. Future SCITT charter extensions may optionally define compact multi-statement Merkle batch receipts to reduce receipt size when bundling dozens of component statements.

# Registration Policies, Witness Quorums, and Log Assurance

## Transparency Service Registration Policy Rules

A SCITT Transparency Service supporting this profile MUST publish its Registration Policy {{RFC9943}} specifying:

1. **Accepted Issuer Trust Anchors and Out-of-Band Key Binding**: Trusted anchors for Artifact Producers, Independent Rebuilders / Replay Verifiers, Accredited Evaluators, and Falsification Monitors. For independent open-source or third-party Issuers, Registration Policies MUST NOT rely solely on a public key co-hosted inside the Issuer's own mutable source repository; instead, policies SHOULD bind Issuer `iss` identifiers out-of-band via WebPKI (`/.well-known/jwks.json` + Certificate Transparency {{RFC6962}}), DNSSEC/DANE, `did:web` / Key Event Logs, OIDC-issued signing certificates, or witnessed key-rotation statements, pinned by explicit key identifiers or thumbprints ({{RFC7638}}, {{RFC9679}}).
2. **Structural Validation Checks**: Required schema invariants enforced at registration time (for example, rejecting `embargoed-retrospective` Provenance Statements that omit `precommitted-source-digest` or `embargo-until`, or rejecting `scitt-independent-rebuild` statements lacking the digest field matching `verification-mode`).
3. **Supersession Continuity Checks**: Optional policy checks verifying that any `supersedes-cti` references an existing registered statement sharing the same CWT `sub` and authorized `iss`.

## Single-Operator vs. Witness-Quorum COSE Receipts

Real-world deployments progress through two distinct transparency-log assurance stages, both of which MUST be distinguishable from a `COSE Receipt` {{RFC9942}}:

1. **Operator-Signed Log Receipt (`unwitnessed_log`)**: The COSE Receipt contains a verifiable Merkle inclusion proof signed solely by the Transparency Service's key. This prevents silent retroactive rewriting of entries already observed by a monitor, and represents a pragmatic intermediate deployment milestone before external witness federation is established. However, a compromised or coerced log operator could present divergent Merkle trees (a split-view attack) to targeted clients.
2. **Witness-Quorum Cosigned Receipt (`witnessed_log`)**: The Transparency Service's tree-head checkpoints are verified for append-only consistency and countersigned by a `k-of-n` quorum of independent Witnesses (e.g., cross-organizational witness networks), with witness countersignatures carried in or alongside the COSE Receipt. Relying Parties requiring split-view resistance MUST verify both the Transparency Service inclusion proof and the `k-of-n` Witness checkpoint signatures.

# Statement Lifecycle, Embargo Release, and Falsification Events

Because append-only SCITT ledgers never mutate or delete historical entries, state transitions over an artifact's lifecycle are recorded by registering subsequent Signed Statements sharing the same CWT `sub` and linking backward via `supersedes-cti`:

1. **Post-Embargo Disclosure Completion**: When `embargo-until` expires, the Artifact Producer registers an updated `scitt-artifact-provenance` statement setting `supersedes-cti` to the original embargoed statement's `cti`, updating `visibility-mode` to `public-source`, and publishing the repository URI whose commit tree matches `precommitted-source-digest`.
2. **Firmware Hotfixes with Stable Protocol Proofs**: When shipping an urgent security patch to firmware whose protocol specification was formally verified (`proof-scope == "protocol_spec"`), the Producer registers a new Provenance Statement with updated `binary-digests`, `build-provenance`, and `supersedes-cti`, referencing `applies-to-spec-version` without blocking deployment on re-proving unchanged protocol models.
3. **Falsification and Revocation Statements**: If an Artifact Producer revokes a compromised build, or an authorized Monitor proves falsification (e.g., `match-confirmed == false` in `scitt-independent-rebuild` for a broken build or failed deterministic replay, or a hardware vulnerability invalidating a mitigation), registering that statement on the SCITT Transparency Service creates a timestamped, receipt-backed proof. Operational monitors MAY translate these newly registered SCITT statements into real-time push notifications (such as Security Event Tokens {{RFC8417}} over the OpenID Shared Signals Framework) to trigger immediate enforcement at downstream gateways.

# Informative Bridge to Remote Attestation (RATS)

SCITT Transparent Statements prove that an artifact's digest, build provenance, runtime record root, and audit claims are logged and falsifiable in the supply chain, **not** that a remote server is currently executing that artifact inside genuine hardware isolation. Conversely, RATS Evidence proves what digest is executing at runtime, **not** its supply-chain transparency.

When combined with {{I-D.laurie-rats-tmif}}:

1. A RATS Endorser or Reference Value Provider ingests verified SCITT Transparent Statements (`scitt-artifact-provenance`, `scitt-independent-rebuild`, `scitt-audit-statement`, and/or `scitt-system-manifest`).
2. The Endorser maps the verified SCITT properties into the 5-Dimension `transparency-vector-map` inside a RATS CoRIM conditional endorsement {{I-D.ietf-rats-corim}} or standalone TMIF CMW {{RFC9999}}, attaching the compact SCITT `COSE Receipt` {{RFC9942}} in `supply-chain-receipts` and propagating predecessor linkage (`supersedes-cti`) into RATS endorsement chaining (`supersedes`).
3. During runtime appraisal, the RATS Verifier matches live TEE Evidence and runtime event logs against `binary-digests` and optionally verifies the attached `COSE Receipt` against its configured SCITT Transparency Service and Witness trust anchors-without requiring RATS protocols to define or operate transparency logs.

# Security Considerations

## Split-View Attacks and Witness Independence

An unwitnessed Transparency Service can mount a targeted split-view attack by signing an inclusion receipt over an ephemeral branch shown only to one victim. Deployments protecting high-sensitivity user data MUST require `witnessed_log` receipts backed by organizationally and jurisdictionally independent Witnesses.

## Superseded-Statement Replay (Freeze and Rollback Attacks)

Because SCITT `COSE Receipts` {{RFC9942}} prove historical inclusion in an append-only ledger and remain cryptographically valid indefinitely, a malicious intermediary can attempt a **freeze or rollback attack** by presenting an older, superseded Transparent Statement (for instance, a prior `scitt-artifact-provenance` or `scitt-system-manifest` claiming higher transparency before a regression or revocation was logged). Consumers MUST NOT assume that a valid `COSE Receipt` alone proves a statement is the *latest* state for a given `sub`. High-assurance relying consumers and RATS Endorsers SHOULD verify currency by querying the Transparency Service (e.g., via SCRAPI {{I-D.ietf-scitt-scrapi}}) for any newer statement linking via `supersedes-cti`, enforcing bounded acceptance windows on downstream endorsements, and subscribing to asynchronous falsification/revocation feeds.

## Confidentiality During Vulnerability Embargoes

Registering `embargoed-retrospective` statements prior to public vulnerability disclosure MUST NOT leak exploit details in cleartext metadata. Issuers SHOULD commit salted or tree-root hashes in `precommitted-source-digest` and omit fine-grained vulnerability descriptions until the embargo lifts.

## Denial-of-Service and False Contradiction Claims

If unauthenticated actors could register arbitrary `match-confirmed == false` rebuild/replay statements or falsification claims, attackers could trigger denial-of-service revocations against legitimate deployments. Transparency Services MUST enforce authenticated Issuer identities via Registration Policies, and downstream consumers MUST require reproducible counter-evidence or trusted Monitor anchors before acting on contradiction statements.

# IANA Considerations

IANA is requested to register the following CBOR media types in the "Media Types" registry and assign CoAP Content-Formats as needed for SCRAPI {{I-D.ietf-scitt-scrapi}} transport:

* `application/scitt-tmif-provenance+cbor`: `scitt-artifact-provenance` payload (Section 3.2).
* `application/scitt-tmif-rebuild+cbor`: `scitt-independent-rebuild` payload (Section 3.3).
* `application/scitt-tmif-audit+cbor`: `scitt-audit-statement` payload (Section 3.4).
* `application/scitt-tmif-system+cbor`: `scitt-system-manifest` payload (Section 3.5).

--- back

# Acknowledgments
{:numbered="false"}

The authors thank Yogesh Deshpande, John Geater, Thomas Fossati, Henk Birkholz, Kathleen Moriarty, Ned Smith, Daniel Masny, Mike Ounsworth, Shalini Sharma, Zhang Jun, Muhammad Usama Sardar, and Tom Sato for the IETF 127 discussions that shaped this SCITT Profile. The authors also thank Laurie Scheepers (CodeTonight / GRASP) for implementer feedback on runtime record-layer replay verification, independent Issuer key binding, and predecessor-linked anti-rollback chaining, and Jie Cai (OPPO / OPLUS) for feedback on system-wide node completeness (`total-tcb-node-count`), application code-signature bindings, inter-component link attestation, and federated third-party model manifests.
