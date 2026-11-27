# Source

This folder is Cloudflare's official security audit skill, vendored without changes.

- Repository: https://github.com/cloudflare/security-audit-skill
- Path in that repository: `skills/security-audit/`
- Commit: `c1c8a8c1471069fb0e188eeaff69b8e8db6564a8`
- Modified: no. Every file except `LICENSE` (the repository's MIT license, copied from its root) and this `SOURCE.md` is
  byte for byte the same as at that commit.

To update it, copy `skills/security-audit/` again from a newer commit and change the commit above. Don't edit the files
here. How the `deploy` skill uses it (guidance mode, a focused review, fixes only with the user's OK) lives in
`skills/deploy/SKILL.md`.
