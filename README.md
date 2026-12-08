# EdgeComet for Claude

This repository holds the EdgeComet plugin for Claude and the checks that keep it in step with the EdgeComet connector. The plugin is in [plugins/edgecomet](plugins/edgecomet). Its README lists the skills, the prerequisites, how to install and connect the plugin, and what it sends where.

The plugin has its own folder because the Claude directory reads only that folder, and it accepts no scripts there. The scripts below stay at the repository root.

## Development

- `node scripts/stamp-ground-rules.mjs` writes `shared/ground-rules.md` into every skill.
- `node scripts/check.mjs` runs the repository checks: frontmatter keys, tool names against `tools.json`, the ground rules, writing rules and `references.json`.
- `node scripts/check.mjs --references` prints the report keys and issue ids the skills cite.
- `claude plugin validate --profile directory --strict plugins/edgecomet` validates the plugin.

## Support

Write to support@edgecomet.com. Documentation: https://edgecomet.com/docs/mcp/claude-connector.html. Privacy: https://edgecomet.com/privacy-policy/

## License

MIT. See [LICENSE](LICENSE).
