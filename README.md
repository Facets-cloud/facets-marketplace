# Facets Marketplace

A plugin marketplace for Facets products. Skoop and Visualise are available
in both Claude Code and Codex. Visualise opens a live local page for interactive
explanations, comparisons, and decisions. madal publishes HTML and Markdown to
end-to-end encrypted links and is available in Claude Code; `madal-desktop` is
its build for Claude Desktop.

## Requirements

Install the [Skoop CLI](https://skoop.facets.cloud/docs) before using the Skoop
plugin.

## Claude Code

Add the marketplace and install the plugins you want:

```text
/plugin marketplace add Facets-cloud/facets-marketplace
/plugin install skoop@facets
/plugin install visualise@facets
/plugin install madal@facets
/plugin install madal-desktop@facets
```

Update the marketplace with `/plugin marketplace update facets`.
To enable automatic updates, open `/plugin`, choose **Marketplaces**, select
`facets`, and turn on its auto-update toggle.

## Codex

This marketplace is public. Codex uses HTTPS with the repository shorthand below.

Add the marketplace, install the plugins you want, and update marketplace data with:

```sh
codex plugin marketplace add Facets-cloud/facets-marketplace
codex plugin add skoop@facets
codex plugin add visualise@facets
codex plugin marketplace upgrade facets
```

## Licence

The MIT licence in this repository covers its catalogs, documentation, and
validation workflow. Skoop is distributed from
[Facets-cloud/skoop-releases](https://github.com/Facets-cloud/skoop-releases)
under its own licence. Skoop is proprietary and all rights are reserved. The
repository's MIT licence does not apply to Skoop. Visualise is distributed under
the MIT licence from
[Facets-cloud/visualise-plugin](https://github.com/Facets-cloud/visualise-plugin).
madal and madal-desktop are distributed from
[Facets-cloud/madal-releases](https://github.com/Facets-cloud/madal-releases)
under their own proprietary licence; the repository's MIT licence does not apply
to them.

## Support

For support, email [support@facets.cloud](mailto:support@facets.cloud) or open
an issue in this repository. To report a security vulnerability, follow
[SECURITY.md](SECURITY.md) and do not use a public issue.
