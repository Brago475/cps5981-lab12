# Pipeline runs

Repository: https://github.com/Brago475/cps5981-lab12
Pull request: https://github.com/Brago475/cps5981-lab12/pull/1 (merged as 50fadb1)
Failing secrets-scan on the branch: https://github.com/Brago475/cps5981-lab12/actions/runs/50950835906

| Run | Workflow | Run ID | URL | What it shows |
|---|---|---|---|---|
| A | release (starter) | 50947125987 | https://github.com/Brago475/cps5981-lab12/actions/runs/50947125987 | Released as "latest"; no hash, no version; token printed in the log and served at /app.env; asset sha256:8ecd2a9a...adc2c |
| H | hotfix (starter) | 50949022612 | https://github.com/Brago475/cps5981-lab12/actions/runs/50949022612 | Yes, same name, different bytes (asset now sha256:a95142d5...009ac, notes still cite Run A); built from an unpushed commit; deployed with no review |
| B | release (trusted) | 50954900447 | https://github.com/Brago475/cps5981-lab12/actions/runs/50954900447 | v1.0.0 from 50fadb1; provenance and SBOM attested (84936139, 84936148); immutable |
| P | provenance-check | 50955706861 | https://github.com/Brago475/cps5981-lab12/actions/runs/50955706861 | PASS for the released bytes; FAIL for one changed byte; FAIL for the wrong builder |
| C | deploy | 50956240987 | https://github.com/Brago475/cps5981-lab12/actions/runs/50956240987 | Approved by Brago475 (James Mardi) on production; post-deploy: production is serving the approved bytes |

The digest that ties B, P and C together: `003c33757fe280128dabcaf54c1b51b7af2efea1e6821a92d731ee282733af81`
Production: https://brago475.github.io/cps5981-lab12/

## Independent V&V
Not run. See independent-vv/README.md.