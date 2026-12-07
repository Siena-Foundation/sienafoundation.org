# sienafoundation.org

Holding page for the Saint Catherine of Siena Foundation, served by GitHub Pages
from `main` at the repository root.

- `index.html` — the coming-soon page
- `CNAME` — binds the custom domain `sienafoundation.org`
- `intake/index.html` — the patient questionnaire, served at `sienafoundation.org/intake/`
- `clinician/index.html` — the clinician assessment workflow, served at `sienafoundation.org/clinician/`

## Intake and clinician pages

Both pages are single self-contained files. Fonts are embedded under the SIL Open
Font License; nothing loads from another host. Each page carries a Content
Security Policy that blocks every outside connection, a `noindex` robots tag and a
`no-referrer` policy. Answers are kept only in the browser's local storage on the
device that entered them; the patient returns a response code that the clinician
pastes into the clinician page. No server receives patient data.

DNS is hosted in AWS Route 53. The apex A records point at the four GitHub Pages
addresses (185.199.108–111.153); `www` is a CNAME to `siena-foundation.github.io`.
