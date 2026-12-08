# Changelog

## 1.1.3

- `ai-visibility`, `fix-drafts` and `site-audit` name the `has` and `has_any` filters as operators. The plugin scan read the bare word "op" before them as a password manager command.

## 1.1.2

- The plugin moves to `plugins/edgecomet`, so the Claude directory reads only the plugin's own files. The scripts and checks stay at the repository root. The install commands do not change.
- `ai-visibility` and `site-report` describe security probes without naming the files they ask for.

## 1.1.1

- Keyword, SERP and backlink tools state no price: ground rule 8 no longer tells Claude to quote one, and `keyword-opportunities` drops its paid steps wording. Claude still asks before each call.
- `tools.json` lists `recache_urls`.

## 1.1.0

- New skill `linking-program`: finds the pages that need internal links from the crawl and Search Console, builds a linking program with the connector's linking tools (on a store, one program for products and one for categories), prices and computes it on the user's yes, and reviews the links and anchors before a person deploys them in the dashboard.
- `structured-data` drafts fixes with the connector's structured data tools: the site profile for Organization and WebSite, a template for every page of a type, an AI run that drafts templates on the user's yes, and JSON-LD page patches for single pages, each previewed with the validator's findings. A raw JSON-LD block stays as the route for sites with structured data off.
- `tools.json` lists the connector's linking and structured data tools, `site_briefing`, `list_findings`, `dismiss_finding` and `acknowledge_alert`.

## 1.0.0

- First release: ten skills (`get-started`, `site-audit`, `ai-visibility`, `rendering-check`, `traffic-drop`, `release-check`, `fix-drafts`, `keyword-opportunities`, `structured-data`, `site-report`) and the EdgeComet connector.
