# Security & Account Posture

This document records the security configuration of the **GoCraft-sketch** GitHub account and its public repositories, and explains how to report a vulnerability. It contains no secrets, tokens, private keys, or personal contact details.

**Last verified:** 2026-12-25 via the GitHub REST API and local Git configuration.

## Reporting a vulnerability

- Please do not report security issues in public issues, discussions, or pull requests.
- Use GitHub **Private Vulnerability Reporting** (**Security → Report a vulnerability**) on either public repository; it is enabled on both.
- Each repository also has its own `SECURITY.md` with scope and supported versions: [`2-Password/SECURITY.md`](https://github.com/GoCraft-sketch/2-Password/blob/main/SECURITY.md) and this file for the profile repository.
- Include the affected repository/version/commit, the impact, and reproduction steps. Never include real passwords, passphrases, tokens, private keys, or personal data.
- Both repositories are maintained by the account owner only; reports are reviewed on a best-effort basis. No bug bounty or paid support is offered.

## Scope

| Repository | Purpose |
| --- | --- |
| [`GoCraft-sketch/2-Password`](https://github.com/GoCraft-sketch/2-Password) | Offline password generator and strength checker (Electron desktop app + web PWA) |
| [`GoCraft-sketch/GoCraft-sketch`](https://github.com/GoCraft-sketch/GoCraft-sketch) | GitHub profile README and account security documentation |

## Account-level controls

| Control | Status |
| --- | --- |
| Owned public repositories | 2 (`2-Password`, `GoCraft-sketch`); no organizations, no gists |
| Repository access | Only `GoCraft-sketch` is a collaborator on both repositories |
| Webhooks and deploy keys | None on either repository |
| Actions / Dependabot secrets and variables | None on either repository |
| Public email | Hidden (`null` on the public profile) |
| Linked social accounts | LinkedIn only |
| Commit identity | `GoCraft-sketch <GoCraft-sketch@users.noreply.github.com>` |
| Commit and tag signing | Enabled locally with SSH (Ed25519, passphrase-protected signing key); GitHub web-flow commits are verified, while local commits are signed only when the key passphrase is supplied |
| Required signed commits | Not enforced on either `main` branch |

The following account-level settings are managed in the GitHub UI and are **not exposed by the API token used for verification** (the audit received HTTP 404/403 for these endpoints). They must be reviewed manually in GitHub Settings and are not asserted by this document:

- [ ] Two-factor authentication (2FA), passkeys/security keys, and recovery codes
- [ ] Primary email verification and backup email
- [ ] Active sessions and SSH/GPG keys (including SSH signing keys)
- [ ] OAuth apps and installed GitHub Apps
- [ ] Personal access tokens (classic and fine-grained), their scopes, and expiry
- [ ] Package listings

## Repository controls

Both public repositories share the same baseline:

| Control | `2-Password` | `GoCraft-sketch` |
| --- | --- | --- |
| Visibility / fork / archived | public / no / no | public / no / no |
| Default branch | `main` | `main` |
| Forking | allowed (public) | allowed (public) |
| Ruleset `Protect main` | active (ID 30428509) | active (ID 30431831) |
| Ruleset rules | block deletions, block force pushes (`non_fast_forward`), require a pull request before merging | same |
| Ruleset bypass actors | none | none |
| Required approving reviews | 0 (solo maintainer) | 0 (solo maintainer) |
| Allowed merge methods | merge, squash, rebase | merge, squash, rebase |
| Delete head branch on merge | enabled | enabled |
| Auto-merge | disabled | disabled |
| Dependabot alerts + automated security updates | enabled | enabled |
| Secret scanning + push protection | enabled | enabled |
| Private vulnerability reporting | enabled | enabled |
| Secret scanning non-provider patterns / validity checks | disabled (personal public repository limitation; recheck in the UI) | disabled (same) |
| Classic branch protection | not used (ruleset on `main`) | not used (ruleset on `main`) |

### `GoCraft-sketch/2-Password`

| Control | Status |
| --- | --- |
| CodeQL | Default setup configured, weekly schedule, JavaScript/TypeScript and Actions, default query suite, threat model `remote_and_local` |
| Advanced CodeQL workflow | `.github/workflows/codeql.yml` exists but is manually disabled while default setup is active |
| Other workflows | `Build, test & publish 2 Password` (`build.yml`), `Dependabot Updates`, dynamic `CodeQL` |
| Actions permissions | enabled; allowed actions: all; SHA pinning not required; default workflow token permissions: read; workflows cannot approve pull request reviews |
| GitHub Pages | built with GitHub Actions; HTTPS enforced; no custom domain; `github-pages` environment restricted by branch policy (deployments from `main` only) |
| Releases / tags | `v1.2.0` |
| Security policy | `SECURITY.md` in the repository root |
| Open alerts (CodeQL / Dependabot / secret scanning) | 0 / 0 / 0 |
| Open pull requests / issues | 0 / 0 |
| Branches | `main` only (the merged `fix/ci-macos-opt-in-winget-sync` branch was deleted after PR #6) |

### `GoCraft-sketch/GoCraft-sketch`

| Control | Status |
| --- | --- |
| Branches | `main` only (the redundant `GoCraft-sketch-patch-1` branch was deleted) |
| Workflows / environments | none |
| CodeQL | not applicable (documentation-only repository) |
| Security policy | `SECURITY.md` in the repository root (this file) |
| Open alerts (Dependabot / secret scanning) | 0 / 0 |
| Open pull requests / issues | 0 / 0 |

## Dependency and code scanning baseline

- The 21 Dependabot alerts reported before remediation were resolved with npm `overrides` for transitive `tar` (8.2.0), `semver` (7.8.6), and `minimatch` (11.0.22); `npm audit` reports 0 vulnerabilities.
- The 18 CodeQL alerts reported before remediation were resolved in source; the latest CodeQL analyses for `main` report 0 results.
- A full account security review (profile, collaborators, rulesets, hooks, deploy keys, environments, workflows, Pages, releases, and alerts) is the basis for this document.

## Notes and limitations

- Paid GitHub plans, custom domains, commercial code-signing certificates, and paid security features are not part of this configuration.
- Installers and packages published by `2-Password` are not signed with commercial certificates; verify downloads against the published `SHA256SUMS.txt` and the landing-page checksum table.
- Some security settings (2FA, passkeys, sessions, tokens, OAuth/GitHub Apps, keys, package listings) require manual verification in the GitHub UI; they are listed as a checklist above and are not asserted by this document.
- This document records a point-in-time configuration and should be updated after any change to account or repository settings.
