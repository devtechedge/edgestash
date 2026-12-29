# Security Policy

## Supported versions

Only the latest published version of edgestash receives security fixes.

## Threat model

This is a self-hostable application. Review the deployment environment, secrets and network exposure before putting real data into it.

Authentication: HMAC demo sessions. Do not store real credentials, API keys or personal data in a public deployment of this project. The browser build does not connect to a production payment processor unless explicitly documented in the README.

Dependencies are pinned in the committed lockfile and checked by weekly Dependabot updates. GitHub secret scanning and push protection are enabled on the repository. No secrets are committed to source control.

## Reporting a vulnerability

Please report security issues privately through GitHub Security Advisories for this repository (Security tab, Report a vulnerability). Include reproduction steps, affected files and the impact you observed. Do not open a public issue for a live vulnerability. You will receive an acknowledgement and a fix timeline before disclosure.
