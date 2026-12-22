# Security Policy

> **Note:** This is the organization-wide default policy. If a repository contains its own `SECURITY.md` (for example, [`ACM-CIT/acm-cit-website`](https://github.com/ACM-CIT/acm-cit-website/blob/main/SECURITY.md)), follow that repository's policy first.

## Reporting a vulnerability

**Do not open a public GitHub issue, pull request, or comment to disclose a security vulnerability.**

Report suspected vulnerabilities privately to the chapter's **faculty sponsors** or current **repository administrators** via the institutional contact channel at [cit.acm.org/contact/](https://cit.acm.org/contact/) or the faculty sponsor directory at [cit.acm.org/people/](https://cit.acm.org/people/).

Include:

- Affected repository and file, URL, or workflow
- Clear steps to reproduce the issue (without accessing or exfiltrating unrelated data)
- Potential impact and any suggested remediation

A dedicated institutional security mailbox and fixed response-time SLA have not yet been designated.

## Handling secrets and personal data

- Never commit credentials, API keys, deploy keys, tokens, certificates, private keys, or secret-bearing `.env` files.
- Never publish personal phone numbers, personal email addresses, roll numbers, or unapproved student records.
- If a credential is accidentally committed, treat it as compromised: revoke and rotate it immediately, then coordinate history remediation with repository administrators.

## Scope

This policy covers public repositories managed under the `ACM-CIT` GitHub organization. Individual repositories may document additional technical controls, release guards, or dependency review rules.
