# Yorker Homebrew tap

Homebrew tap for the [Yorker](https://yorkermonitoring.com) CLI.

Yorker is synthetic monitoring for websites, HTTP APIs and remote MCP servers. Monitors are defined in a YAML file and deployed from the CLI, and every run is sent as standard OpenTelemetry (OTLP) to the observability backend you already use.

## Install

```bash
brew install reverse-sweep-ltd/tap/yorker
```

The CLI is also on npm:

```bash
npx @yorker/cli init
```

## Get started

```bash
yorker login    # authenticate in the browser
yorker init     # write a starter yorker.config.yaml
yorker deploy   # create or update the monitors in the file
```

## Links

- [Documentation](https://yorkermonitoring.com/docs)
- [Monitoring MCP servers](https://yorkermonitoring.com/docs/guides/monitor-mcp-servers)
- [CLI on npm](https://www.npmjs.com/package/@yorker/cli)
- Questions or problems: support@yorkermonitoring.com

The formula in this repository is generated automatically on each CLI release.
