# Secret controls

Repository: https://github.com/Brago475/cps5981-lab12

## 1. Platform controls are on
| Control | Evidence |
|---|---|
| Secret Protection (secret scanning) | secret-protection-on.png |
| Push protection | secret-protection-on.png |
| Required reviewer on `production`, no admin bypass | production-environment.png |
| Blocking gitleaks check | secrets-scan run 50950835906 failed on the finding (secrets-scan-fail.png); run 50952134216 failed again after the file edit; run 50952293574 passed only after revocation and the ignore entry; PR #1 run 50953235579 passed |

## 2. The finding
- gitleaks fingerprint: `572cf5f8be0fe867e5580635955a09478778b27f:config/app.env:generic-api-key:5`
- Where it was readable: the public commit 572cf5f (`config/app.env`, line 5); the public log of release run 50947125987 ("Deploy token loaded: cgr_live_8f3Kq9v..."); the live website at https://brago475.github.io/cps5981-lab12/app.env; the release asset `cougar-advising.tar.gz` on `latest`.

## 3. The lifecycle
| Step | What was done |
|---|---|
| Externalized | Removed from `config/app.env` and from the build; it no longer ships in the artifact or the website (post-deploy check confirms the new `app.env`) |
| Scoped | Environment secret `DEPLOY_TOKEN` on `production`, readable only by the `approve` job in `deploy.yml`, after a named approval |
| Rotated | New value stored 2026-12-21 |
| Audited | Consumers before: `release.yml` (Load configuration step), the build (copied into the tarball and the site), `hotfix.yml` (redeploy). Consumer now: `deploy.yml` job `approve` only |
| Revoked | Yes, revoked before anything else. Only then was the fingerprint added to `.gitleaksignore` |

## 4. Why deleting the line was not enough
The commit, the run log, the release asset and the website were all public. Deleting the line removes it from the next commit only; the old value stays in Git history, in the log and in any copy already downloaded. Only revocation at the issuer ends the exposure, and only rotation into a scoped secret lets the system keep working. The ignore entry records a revoked finding; it does not hide a live one, and any new secret still fails the scan.