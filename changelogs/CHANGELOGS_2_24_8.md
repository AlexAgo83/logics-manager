# Logics Manager 2.24.8

Fix the dependency advisories that failed the security audit. Release date: 2026-12-09.

## Security

Delivered in PR #70 (commit `0c1a58a`): Fix the dependency advisories that failed the security audit.

- Pin `cross-spawn` to 7.1.1 for GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f.
- Raise `ws` to 8.23.1, `dompurify` to 3.5.0 and `minimatch` to 11.0.8.

## Maintenance

- Align release declarations, lockfiles, and the README version badge for 2.24.8, and regenerate the aggregate changelog.
