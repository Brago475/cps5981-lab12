# Provenance record

Release v1.0.0, artifact `cougar-advising.tar.gz`, SHA-256 `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81`
Checked by provenance-check run 50955706861: https://github.com/Brago475/cps5981-lab12/actions/runs/50955706861

| Case | File | Expected | Result |
|---|---|---|---|
| The released bytes, builder constrained to release.yml | verify-pass.txt, verify-pass.json | verifies | PASS. Signed by https://github.com/Brago475/cps5981-lab12/.github/workflows/release.yml@refs/heads/main, source 50fadb1, build run 50954900447, issuer token.actions.githubusercontent.com |
| The same bytes plus one byte | verify-fail-tampered.txt | fails | FAIL: HTTP 404, no attestation exists for the new digest sha256:f72e6481...ec4f |
| The right bytes, but demanding hotfix.yml as builder | verify-fail-wrong-builder.txt | fails | FAIL: verification refused; the certificate names release.yml, not hotfix.yml |

attestation-bundle.jsonl is the signed attestation itself: anyone can check it with `gh attestation verify --bundle`.

## SBOM
`release-sbom.json` (CycloneDX) carries the release SHA-256, version, source commit, build run and builder in its metadata, so it is bound to these bytes. It lists cougar-advising 1.0.0, dayjs 1.11.13 and dompurify 3.2.4. The fourth row, `/tmp/syft-archive-contents-.../package-lock.json`, is not something we ship as a component: it is the scanner describing a file it unpacked from the tarball.

## What this proves, and what it does not
It proves these exact bytes were built by `release.yml` on `main` of this repository, from commit 50fadb1, in run 50954900447, and have not changed since signing: one changed byte or a different builder fails. It does not prove the source was correct or reviewed well, that dayjs and dompurify are free of vulnerabilities, or that the GitHub-hosted runner was not compromised. A perfectly attested artifact built from defective source is defective and fully attested.