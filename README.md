# tayyab-subbly-plugins

A marketplace of plugins for Subbly Builder, the AI agent inside a Subbly shop's project. `marketplace.json` lists every plugin by slug; each plugin lives in `plugins/<slug>/` and follows the [Agent Plugins 1.0.0](https://agent-plugins.org) standard, with everything Subbly-specific under `extensions["co.subbly.builder"]` and `co.subbly.builder/`.

## Plugins

| Plugin | What it does |
| --- | --- |
| `plugins/tayyab-klaviyo` | Klaviyo: OAuth connector to Klaviyo's MCP server, a setup chat that loads the onsite script, signup forms and onsite event tracking. |

## Work on a plugin

The `plugin-creator` skill in `skills/plugin-creator/` is the authority on every manifest key, layout rule, naming rule and release step. Load it before touching `plugins/` or `marketplace.json`.

```bash
pnpm install
```

```bash
pnpm lint
```

```bash
pnpm lint:strict
```

Zero lint errors is the release gate. A warning means the content is dead or broken at runtime: remove the cause or write down why it stays.

## Release

1. Edit the plugin, keeping the layout.
2. Run `pnpm lint` and continue only at 0 errors.
3. Bump `version` in `marketplace.json`. The bump is the only release trigger; content merged without it changes nothing.
4. Commit and merge to `main`. `main` is append-only: released commits are pinned by sha, so never rewrite or force-push it.

An entry with `"published": false` stays hidden except to shops Subbly support has enabled for testing. Flipping it is a content change and needs a version bump too.

Never rename a released plugin slug or connector: installations freeze and lose their config and credentials. Change `displayName` instead.
