# Independent verification and validation

Release v1.0.0, SHA-256 `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81`, repository https://github.com/Brago475/cps5981-lab12

## Status: not run
ShipShield (repository scan) and CTOScore (release-practice assessment) were not run. Both require granting a third-party service access to the GitHub account, which I chose not to do.

## What covers part of the gap
- Provenance check run 50955706861: independent of the build job, it verified the signature and builder, and showed two required failures.
- Post-deploy check in run 50956240987: production serves the approved bytes, file by file.
- secrets-scan (gitleaks 8.29.1, pinned by SHA-256) blocks any new secret.

## What neither covers
No independent scan of the source code or dependencies for vulnerabilities was done for this release.