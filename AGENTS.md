# Tehachapi Mesh guide

The book sources are in `src/`. Run `mdbook test` and `mdbook build` from
the repository root to check the book.

When helping someone edit the guide, point them to the
[local editing instructions](README.md#edit-and-preview-locally) for tool
installation, Zed setup, preview, and linting.

See the [workflow guidance](.github/workflows/AGENTS.md) for action updates,
CI diagnostics, and link-check exemptions.

## thams theme

Keep the mdBook pin in `.github/actions/setup-mdbook/action.yml` and the README
tool table aligned with the exact release supported by the thams installer.
Use the theme repository’s `main` branch and `--locked` in the setup action
and the local install command. Run `mdbook-thams install .` before building
a fresh checkout. See [theme maintenance](README.md#theme-maintenance).

## Published URLs

The book is published under `/mesh/`. The original
[Tehachapi Meshtastic repository][legacy repository] handles links to the old
book. When moving a chapter or section, check both sites' redirects so existing
bookmarks still reach the right content.

[legacy repository]: https://github.com/tehachapi-hams/tehachapi-meshtastic

## Agent Documentation Standards

Maintain this file according to the [AGENTS.md standard](https://agents.md/),
and keep it portable across compatible agent clients, without assumptions
about user-specific paths or session state.
