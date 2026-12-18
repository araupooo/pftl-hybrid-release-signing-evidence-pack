# Release-Signing Claim → Immutable Evidence Index

Repository: `https://github.com/araupooo/pftl-hybrid-release-signing-evidence-pack`
Immutable reference for the claims below: commit
`2a141f4e397ffdabcce15ebbd2557fccc3ace0f7`. This index was added after
that commit; every claim row pins its evidence to that commit, and
the digest CI workflow added alongside this file re-verifies the
committed `SHA256SUMS` manifest from a clean checkout on every push.

Pinned base:
`https://github.com/araupooo/pftl-hybrid-release-signing-evidence-pack/blob/2a141f4e397ffdabcce15ebbd2557fccc3ace0f7/`

Labels: **verified** = digest-checked against the committed manifest
by CI; **documented only** = claim in a pinned document, measurement
not re-executed by the digest CI; **partially supported**;
**unsupported**.

## Document and log checksums (from committed SHA256SUMS)

| File | SHA-256 |
|---|---|
| `README.md` | `6d75bbec7a006fce13adc2486d06e1b5a8319d514e21b7207fb0284422fc76a5` |
| `docs/claims.md` | `f75505c667162cd2dc9898a7919e730919f57f4d081cf4018235b7f76d2dd0a7` |
| `docs/findings.md` | `a88563c17e51eb0e3ad3b9811cfb0b34e5796161e31f23dc79e027ec1c90af50` |
| `docs/scheme-comparison.md` | `1dec658f08ca010ad6958b4abab769753e967056c61b0f714e8e74b6fd2916b4` |
| `docs/key-compromise-playbook.md` | `1a90aeb17c71fda99aaaa7876b40173f89988682df090c87a1240d38bc7d5316` |
| `docs/postfiatd-release-gap.md` | `e574a210acfd584f24e5d07cdc88c51e66ae57bd3387c6277f0a49fb7f812498` |
| `outputs/bench_openssl.log` | `c1944cc8cd5af9bc88e4563c12c00abe559055ae99152f985d19dc3f9c843b71` |
| `outputs/dual_sign_demo.log` | `d8428d1a41ae9ddee4f1cf60a7deba4c5e015960d567371a5feebb53f986956c` |
| `outputs/downgrade_sim.log` | `9e2eec4b696a1f6c5935880500e79755f3a25764f7cdf471820574530b735d43` |
| `outputs/compromise_drill.log` | `9fada63fd0868861d7beda26e7f75be9d0b6879dcc8b09ce5be3131f1880daa5` |
| `outputs/composite_probe.log` | `049f8a9711598c5c354e9bbb633759f233acbbfaa958720e95842067887c6703` |
| `repro/fresh-clone-run.log` | `906e05ecde944bba0b7b1773b5055151c39c0c5b2bf763f02ce5097812db9549` |
| `repro/REPRODUCTION.md` | `734a792857d6b1560e37206ac4509bb656f399728a29238e2451a17e4f4e65e1` |

Verification command (clean checkout): `sha256sum -c SHA256SUMS`
Expected: every listed file `: OK`, exit 0. The digest CI workflow
(`.github/workflows/digest-verify.yml`) runs exactly this.

## Claims

| ID | Claim | Source (pinned) | Type | Verification | Label |
|---|---|---|---|---|---|
| H-1 | Hybrid Ed25519 + ML-DSA-65 signing ~1.66 ms vs ~547.5 ms SLH-DSA-SHA2-128s (~330x) | `README.md` headline; `outputs/bench_openssl.log` | measurement | digest check of log; re-measure via `scripts/run_all.sh` per README | documented only (digest-verified log; timing machine-specific) |
| H-2 | Hybrid signature 3,373 B vs 7,856 B SLH-DSA-128s, 17,088 B SLH-DSA-128f | `README.md`; `docs/scheme-comparison.md` | measurement | digest check | documented only |
| H-3 | Runnable hybrid manifest sign/verify demo with version, monotonic counter, digests, rollback protection | `README.md`; `outputs/dual_sign_demo.log`, `outputs/dual_sign_demo/manifest.json`, `signatures.json`, public keys `ed25519-pub.pem`, `mldsa65-pub.pem` | verified signature (demo) | digest check; `scripts/verify_manifest.sh` per README | partially supported (demo keys; digest-verified artifacts) |
| H-4 | Downgrade simulation rejected in 6 cases | `README.md`; `outputs/downgrade_sim.log` | negative cases | digest check | documented only |
| H-5 | Key-compromise and recovery drill, 5 steps | `README.md`; `outputs/compromise_drill.log`; `docs/key-compromise-playbook.md` | drill | digest check | documented only |
| H-6 | Composite ML-DSA (RFC 10073) not available in stock OpenSSL 3.5.9 | `README.md`; `outputs/composite_probe.log` | probe | digest check | documented only |
| H-7 | Fresh-clone reproduction log committed | `repro/REPRODUCTION.md`, `repro/fresh-clone-run.log` | reproduction | digest check + CI run | verified (digest) |
| H-8 | Signed release tags / SBOM / provenance attestation for this repository | — | tag signing, SBOM | repository inventory | unsupported (none present; not claimed) |

Intent vs implementation vs verified: the recommendation to sign
releases with hybrid Ed25519 + ML-DSA-65 (README headline) is
documented intent; the demo manifest signing (H-3) is implemented
with demo keys; no production release signature exists in this
repository (H-8). A companion index auditing
`araupooo/postfiatd-release-signing-assessment` at commit
`30f8009f0105fcacacdaf0318895ffe986da8aa9` is published at
`https://github.com/araupooo/release-signing-claim-evidence-index`
(commit `3861550f1f24e6b42eab711bac5cadb4e44431b4`); it complements,
and does not replace, this in-repository index.

No private keys or secrets are added by this index; the demo public
keys already in `outputs/dual_sign_demo/` are the only key material
referenced.
