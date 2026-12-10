# .github

Organization-level defaults, profile and brand assets for
[**fabric-android**](https://github.com/fabric-android) — the Android half of the
Hyperse **Fabric** native container.

## Layout

| Path | Purpose |
| --- | --- |
| `profile/README.md` | Rendered on the organization landing page. |
| `LOGO/` | Organization avatar, logo lockups and favicon set. |
| `CONTRIBUTING.md` | Contribution guidelines shared by all repos in the org. |
| `LICENSE.md` · `license/` | Licensing (GPLv3 community edition + commercial license). |

## The organization

`fabric-android` hosts the Android `lib-*` base libraries and `plugin-*` H5 bridge
plugins, plus the `android-mo-*` low-level native modules. Each module builds an
AAR and publishes to the organization's
[GitHub Packages](https://github.com/orgs/fabric-android/packages) registry through
the [`fabric-publish`](https://github.com/fabric-android/publish-plugin) Gradle plugin.

Start with the ecosystem documentation site,
[**fabric-docs**](https://github.com/fabric-biz-apps/fabric-docs), for integration
guides and the full bridge API reference.

## Development

This repo is configuration only — no product code. Change organisation-wide
defaults (issue/PR templates, workflows, the profile README, brand assets) here.

## LOGO

Brand assets are generated from the shared Fabric visual language (see
`fabric-docs/brand`). `LOGO/logo.svg` / `LOGO/logo.png` are the org avatar and
lockup; the `LOGO/favicon/` set feeds the org's favicon and touch icons.
