# Logics Manager 2.24.10

Use the CDX and Logics names consistently, link the project website, and address a Vite advisory. Release date: 2026-12-26.

## Viewer and documentation

- Shorten the viewer's repository link tooltip to “Open Logics on GitHub” (PR #78).
- Use CDX and Logics consistently in user-facing messages and documentation (PR #77).
- Link to `logics.stellarok.com` from the README and the npm and Python package metadata (PR #76).

## Security

- Pin Vite to 8.3.7 to address Dependabot alert #49 (PR #74).

## Maintenance

- Remove a machine-specific path from a viewer source comment (PR #78).
- Update the jsdom development dependency and drop the undici override (PR #76).
- Align release metadata and lockfiles for 2.24.10 and regenerate the aggregate changelog.
