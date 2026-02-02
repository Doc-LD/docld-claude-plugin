# DocLD Claude Code Plugin

Claude Code plugin to make it easier to **use DocLD** when building applications: get product and API guidance, and search DocLD documentation from Claude Code.

## What this plugin does

- **Skill `/docld:docld`** — When you or Claude are building with or asking about DocLD, Claude uses this skill to explain the product (parse, extract, chat, knowledge bases, workflows), point to the right APIs, and follow official docs. It focuses on what DocLD offers and how to integrate it, not internal tech.
- **Command `/docld:docs`** — Search DocLD documentation. Pass a query (e.g. `/docld:docs extraction schemas` or `/docld:docs chat API`). If a DocLD docs search tool is configured, Claude uses it; otherwise it uses the official DocLD docs or in-repo documentation.

## Install / test

### Local (clone this repo)

```bash
git clone https://github.com/Doc-LD/docld-claude-plugin.git
cd docld-claude-plugin
claude --plugin-dir .
```

Then run `/docld:docld` when working with DocLD, or `/docld:docs <query>` to search the docs.

### From a marketplace (optional)

If this plugin is published to a Claude Code plugin marketplace:

```bash
claude plugin install docld@<marketplace-name>
```

Use your marketplace's docs for the exact install command and scope.

## Optional: DocLD docs search

If you have a DocLD docs search tool (e.g. SearchDocLdDocumentation) configured in Claude Code, the skill and `/docld:docs` will use it for API and product docs. The plugin does not bundle any external tools; it only instructs Claude to use the DocLD docs when available.

## Links

- [DocLD](https://docld.com)
- [Claude Code](https://claude.com/code)
