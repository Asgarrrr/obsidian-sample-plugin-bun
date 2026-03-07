# Obsidian Sample Plugin — Bun Edition

A modern, faster alternative to the [official Obsidian sample plugin](https://github.com/obsidianmd/obsidian-sample-plugin). Same plugin, better tooling.

## Why this template?

| | Official template | This template |
|---|---|---|
| **Runtime** | Node.js | Bun |
| **Bundler** | esbuild | Bun (built-in) |
| **Linter** | ESLint + Prettier | Biome (single tool) |
| **Hot reload** | Manual reload in Obsidian | Automatic on save |
| **Vault setup** | Copy files manually | `bun run dev:install` (symlink) |
| **Releases** | Manual upload to GitHub | Automated via GitHub Actions |
| **Extended types** | No | [obsidian-typings](https://github.com/Fevol/obsidian-typings) included |
| **AI-ready** | Basic AGENTS.md | Full AGENTS.md with Obsidian CLI reference |

100% compatible with Obsidian's plugin system and guidelines.

## Hot reload

When you run `bun run dev`, the build script watches `src/` and rebuilds on every change. For auto-reload in Obsidian:

- **With [Obsidian CLI](https://help.obsidian.md/cli)** (recommended): the build script calls `obsidian plugin:reload` after each rebuild. Clean, no code injection — just enable the CLI in **Settings → General**.
- **Without CLI** (fallback): a WebSocket-based reload client is injected into the dev build. Works everywhere, zero setup.

The strategy is detected automatically at startup. Production builds (`bun run build`) are never affected.

## Vault setup

Instead of manually copying files, link your project directly:

```bash
bun run dev:install ~/path/to/your/vault
```

This creates a symlink from your vault's plugin directory to your project. Changes are reflected instantly.

## Automated releases

This template includes a GitHub Actions workflow that automates releases.

1. Update `minAppVersion` in `manifest.json` if needed
2. Run `bun version patch` (or `minor` / `major`)
3. Push the tag: `git push --tags`

The workflow builds your plugin and creates a GitHub release with `main.js`, `manifest.json`, and `styles.css` attached automatically.

## Scripts

| Command | Description |
|---|---|
| `bun run dev` | Build + watch + hot reload |
| `bun run build` | Production build (minified, no hot reload) |
| `bun run dev:install <vault>` | Symlink project into a vault |
| `bun run lint` | Lint with Biome |
| `bun run lint:fix` | Auto-fix lint issues |
| `bun run format` | Format source files |
| `bun run type-check` | TypeScript type checking |
| `bun run clean` | Remove build artifacts |

---

## First time developing plugins?

Quick starting guide for new plugin devs:

- Check if [someone already developed a plugin for what you want](https://obsidian.md/plugins)! There might be an existing plugin similar enough that you can partner up with.
- Make a copy of this repo as a template with the "Use this template" button (login to GitHub if you don't see it).
- Clone your repo to a local development folder. For convenience, you can place this folder in your `.obsidian/plugins/your-plugin-name` folder.
- This project uses [Bun](https://bun.sh/) instead of Node.js for improved performance. Install Bun, then run `bun install` in the command line under your repo folder.
- This project includes [Fevol's obsidian-typings](https://github.com/Fevol/obsidian-typings) which provides TypeScript typings for undocumented Obsidian API methods and variables, with additional descriptions and examples. Note that this currently covers only a subset of the full API, primarily the App interface and its sub-interfaces.
- Run `bun run dev` to compile your plugin from `src/main.ts` to `main.js` with hot reload.
- Make changes to `src/main.ts` (or create new `.ts` files). Those changes should be automatically compiled into `main.js` and the plugin reloads in Obsidian.
- Enable plugin in settings window.
- For updates to the Obsidian API run `bun update` in the command line under your repo folder.

## Project structure

```
src/
  main.ts        # Plugin entry point (lifecycle, commands)
  settings.ts    # Settings interface, defaults, and settings tab
  styles.css     # Plugin styles (copied to root on build)
```

Keep `main.ts` focused on plugin lifecycle. Split features into separate modules as your plugin grows.

## Releasing new releases

- Update your `manifest.json` with your new version number, such as `1.0.1`, and the minimum Obsidian version required for your latest release.
- Update your `versions.json` file with `"new-plugin-version": "minimum-obsidian-version"` so older versions of Obsidian can download an older version of your plugin that's compatible.
- Create new GitHub release using your new version number as the "Tag version". Use the exact version number, don't include a prefix `v`. See here for an example: https://github.com/obsidianmd/obsidian-sample-plugin/releases
- Upload the files `manifest.json`, `main.js`, `styles.css` as binary attachments. Note: The manifest.json file must be in two places, first the root path of your repository and also in the release.
- Publish the release.

> You can simplify the version bump process by running `bun version patch`, `bun version minor` or `bun version major` after updating `minAppVersion` manually in `manifest.json`.
> The command will bump version in `manifest.json` and `package.json`, and add the entry for the new version to `versions.json`

> If you have the GitHub Actions release workflow enabled, you only need to push the tag — the release is created automatically with all artifacts attached.

## Adding your plugin to the community plugin list

- Check the [plugin guidelines](https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines).
- Publish an initial version.
- Make sure you have a `README.md` file in the root of your repo.
- Make a pull request at https://github.com/obsidianmd/obsidian-releases to add your plugin.

## How to use

- Clone this repo.
- Make sure you have [Bun](https://bun.sh/) installed (`bun --version`).
- `bun install` to install dependencies.
- `bun run dev:install ~/path/to/your/vault` to link the plugin to your vault.
- `bun run dev` to start compilation in watch mode with hot reload.

## Manually installing the plugin

- Copy over `main.js`, `styles.css`, `manifest.json` to your vault `VaultFolder/.obsidian/plugins/your-plugin-id/`.

## Obsidian CLI

The [Obsidian CLI](https://help.obsidian.md/cli) (Obsidian 1.12+) is a powerful companion for plugin development. Enable it in **Settings → General → Command line interface**.

Useful commands for plugin devs:

```bash
obsidian dev:console              # View console output without DevTools
obsidian dev:screenshot path=screenshot.png  # Automated screenshots
obsidian dev:mobile on            # Test mobile layout
obsidian eval code="app.vault.getFiles().length"  # Run JS in Obsidian
obsidian plugin:reload id=my-plugin  # Reload your plugin (used by hot reload)
```

## Code quality with Biome

This project uses [Biome](https://biomejs.dev/) for fast linting and formatting:

- **Lint your code**: `bun run lint` — analyze code for issues and style problems
- **Fix automatically**: `bun run lint:fix` — auto-fix linting and formatting issues
- **Format code**: `bun run format` — format all TypeScript files
- **Type checking**: `bun run type-check` — verify TypeScript types

Biome provides the same code quality standards as ESLint + Prettier but with significantly better performance and a single configuration file.

## Funding URL

You can include funding URLs where people who use your plugin can financially support it.

The simple way is to set the `fundingUrl` field to your link in your `manifest.json` file:

```json
{
    "fundingUrl": "https://buymeacoffee.com"
}
```

If you have multiple URLs, you can also do:

```json
{
    "fundingUrl": {
        "Buy Me a Coffee": "https://buymeacoffee.com",
        "GitHub Sponsor": "https://github.com/sponsors",
        "Patreon": "https://www.patreon.com/"
    }
}
```

## Resources

- [Obsidian Plugin API](https://github.com/obsidianmd/obsidian-api)
- [Obsidian API docs](https://docs.obsidian.md)
- [Plugin guidelines](https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines)
- [Bun](https://bun.sh)
- [Biome](https://biomejs.dev)
- [Obsidian CLI](https://help.obsidian.md/cli)
- [obsidian-typings](https://github.com/Fevol/obsidian-typings)
