# 0047 - README brand icon refresh report

## Changes

- Added `docs/branding/vpn-widget-logo.webp`, a 176 × 176 optimized version of the approved artwork.
- Changed only the README header image path; kept size and accessible alt text.
- Preserved existing native icons, application code, versions and release assets.

## Verification

The locally prepared WebP was produced from the approved image with Pillow; its Git blob SHA `74a491b68cf4d6134644103b17f8aa3ec2ecb317` matched GitHub's uploaded blob. The README target is a repository-relative path. Redaction review: artwork and documentation contain no private information. Application CI and release build were not run because no executable inputs were modified.

Remaining limitation: the Windows executable icon is intentionally unchanged.
