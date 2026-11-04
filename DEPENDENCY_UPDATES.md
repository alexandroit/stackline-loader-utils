# Dependency maintenance for @stackline/loader-utils 1.0.4

Reviewed 2026-09-28. Direct dependency aliases retain the original import names and pin the verified Stackline maintenance releases. The public API and declared runtime compatibility remain unchanged.

| Import / install key | Previous requirement | Maintained requirement | Verified release |
| --- | --- | --- | --- |
| `emojis-list` | `3.0.0` | `npm:@stackline/emojis-list@1.0.0` | [@stackline/emojis-list](https://github.com/alexandroit/stackline-emojis-list/releases/tag/stackline-v1.0.0) |
| `json5` | `2.2.3` | `npm:@stackline/json5@1.0.0` | [@stackline/json5](https://github.com/alexandroit/stackline-json5/releases/tag/stackline-v1.0.0) |

Each linked release was published through GitHub Actions and checked against its exact CI tarball, npm provenance and signatures, direct/aliased installations, and immutable release assets before adoption. Original upstream attribution and license texts remain in the dependency packages. Test-only upstream comparison packages remain independent oracles. Only the original parent projects’ direct/runtime/dev dependencies are in this audit scope; transitive dependencies are not recursively forked.

## 2026-11-04 security review

Refresh the `emojis-list` and `json5` aliases to their currently published Stackline 1.0.2 releases. Preserve import names and upstream compatibility coverage.
