# A SCITT Profile for Falsifiable System Transparency and Software Provenance

This repository holds the working source for the Internet-Draft **`draft-laurie-scitt-tmif-profile`**, developed for discussion in the IETF [Supply Chain Integrity, Transparency, and Trust (SCITT)](https://datatracker.ietf.org/wg/scitt/about/) Working Group.

* **IETF Datatracker:** https://datatracker.ietf.org/doc/draft-laurie-scitt-tmif-profile/
* **Mailing List:** [scitt@ietf.org](mailto:scitt@ietf.org) ([Archive](https://mailarchive.ietf.org/arch/browse/scitt/))
* **Companion RATS Draft:** [AMathur20/draft-laurie-rats-tmif](https://github.com/AMathur20/draft-laurie-rats-tmif) ([Datatracker](https://datatracker.ietf.org/doc/draft-laurie-rats-tmif/))
* **Draft Source:** [`draft-laurie-scitt-tmif-profile.md`](./draft-laurie-scitt-tmif-profile.md)

## Scope

`draft-laurie-scitt-tmif-profile` profiles RFC 9943 (SCITT Architecture), RFC 9942 (COSE Receipts), RFC 9597 (CWT Claims in COSE Headers), and SCRAPI to register four composable transparency statement schemas:

1. **Artifact Provenance & Disclosure (`scitt-artifact-provenance`):** Digest-only, NDA auditor-restricted, public-binary, embargoed or contemporaneous open-source releases (with salted pre-commitment openings), and tamper-evident runtime record chains (`runtime_record_log` with `rfc6962_canonical`, `scitt_mmr_v1`, and `record-format`).
2. **Independent Rebuild & Replay Verification (`scitt-independent-rebuild`):** Independent corroboration or refutation of reproducible builds and deterministic runtime record replays.
3. **Accredited Third-Party Audit (`scitt-audit-statement`):** Structured third-party evaluation statements (e.g., Common Criteria EAL / Protection Profiles) decoupled from public source visibility.
4. **Composite System Release Manifest (`scitt-system-manifest`):** Multi-node and cross-organization system topology commitments (`total-tcb-node-count`, `inter-component-channels`, and governance claims).

It also specifies Registration Policy rules (including non-circular key binding), single-operator vs. split-view-resistant COSE Receipts (profiling RP-configured witness quorums and complementary public external anchors), forked-supersession equivocation handling, and cryptographic agility / archive re-witnessing guidance.

## Contributing & IETF Note Well

Issues and pull requests are welcome for design discussions, CDDL checks, interoperability reports, and editorial improvements. Working Group consensus decisions take place on the [scitt@ietf.org](mailto:scitt@ietf.org) mailing list.

> **IETF Note Well:** Any submission to this repository (including issues, comments, pull requests, and test vectors) is an IETF Contribution covered by the [IETF Note Well](https://www.ietf.org/about/note-well/) (RFC 8179, RFC 5378, RFC 8874). See [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening an issue or pull request.

## Building Locally

The draft is authored in [`kramdown-rfc`](https://github.com/cabo/kramdown-rfc) (v3 XML):

```bash
kramdown-rfc draft-laurie-scitt-tmif-profile.md > draft-laurie-scitt-tmif-profile.xml
xml2rfc --text --html draft-laurie-scitt-tmif-profile.xml
idnits draft-laurie-scitt-tmif-profile.txt
```

## Early Readers & Conformance Vector Suites

* **sebbi.pro Anchoring Vectors (`AV-1`-`AV-11`):** https://sebbi.pro/anchor-vectors
* **AMEP Witness Conformance Suite (Apache-2.0):** https://github.com/stafordtituss/amep
* **Isoluce Forked-Supersession & Governance Vectors (Apache-2.0):** https://github.com/Laurent-Lemonnier/dps-scitt-decision-layer
* **Independent Bitcoin Block 980018 Verification Run:** https://github.com/CryptoGeekPT/independent-runs/tree/main/runs/2026-12-13-tmif-anchor-vectors-980018
