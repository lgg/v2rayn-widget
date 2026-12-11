# 0047 - README brand icon refresh

Status: Done (documentation only)

## Context and scope

Use the approved violet liquid-glass V, globe and security-check artwork in the public README header. Keep the existing 88 px presentation and alt text. Store a local repository image rather than an external image URL. Native application and tray icons, code, version and published packages are out of scope.

## Acceptance and verification

- README points at the new local image.
- The image is a valid 176 × 176 WebP with transparent corners, optimized for the 88 px header.
- The uploaded Git blob matches the locally prepared image.
- No runtime/build changes or private data.

Full application CI is not necessary for this documentation-only change. See [report](../reports/0047-readme-brand-icon-refresh-report.md).
