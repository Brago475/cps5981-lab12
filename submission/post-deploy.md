# Post-deploy verification

- Production URL: https://brago475.github.io/cps5981-lab12/
- Approved release: v1.0.0
- Approved SHA-256: `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81`
- Checked at: 2026-12-22 02:49:16 UTC
- Run: https://github.com/Brago475/cps5981-lab12/actions/runs/50956240987

| Check | Expected | Actual | Result |
|---|---|---|---|
| release.json version | `v1.0.0` | `v1.0.0` | PASS |
| release.json sha256 | `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81` | `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81` | PASS |
| live tarball sha256 | `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81` | `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81` | PASS |
| live file app.env | `e7a038d260559c5b` | `e7a038d260559c5b` | PASS |
| live file app.js | `012ba120d10008fc` | `012ba120d10008fc` | PASS |
| live file index.html | `b2333fc43ffa7b78` | `b2333fc43ffa7b78` | PASS |
| live file package-lock.json | `aa2b81a69d6bbfcd` | `aa2b81a69d6bbfcd` | PASS |
| live file package.json | `d42b49ec2ce9c667` | `d42b49ec2ce9c667` | PASS |
| live file styles.css | `469bf822750a7826` | `469bf822750a7826` | PASS |

**Result: production is serving the approved bytes**
