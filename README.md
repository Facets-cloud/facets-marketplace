# Facets Marketplace

A plugin marketplace for Facets products. Skoop is the first plugin, available
in both Claude Code and Codex.

## Requirements

Install the [Skoop CLI](https://skoop.facets.cloud/docs) before using the Skoop
plugin.

## Claude Code

Add the marketplace and install Skoop:

```text
/plugin marketplace add Facets-cloud/facets-marketplace
/plugin install skoop@facets
```

Update the marketplace with `/plugin marketplace update facets`.
To enable automatic updates, open `/plugin`, choose **Marketplaces**, select
`facets`, and turn on its auto-update toggle.

## Codex

This marketplace is private. You need repository access and GitHub
authentication for Git. Codex uses HTTPS with the repository shorthand below.

Add the marketplace, install Skoop, and update marketplace data with:

```sh
codex plugin marketplace add Facets-cloud/facets-marketplace
codex plugin add skoop@facets
codex plugin marketplace upgrade facets
```

## Licence

The MIT licence in this repository covers its catalogs, documentation, and
validation workflow. Skoop is distributed from
[Facets-cloud/skoop-releases](https://github.com/Facets-cloud/skoop-releases)
under its own licence. Skoop is proprietary and all rights are reserved. The
repository's MIT licence does not apply to Skoop.

## Support

For support, email [support@facets.cloud](mailto:support@facets.cloud) or open
an issue in this repository. To report a security vulnerability, follow
[SECURITY.md](SECURITY.md) and do not use a public issue.
