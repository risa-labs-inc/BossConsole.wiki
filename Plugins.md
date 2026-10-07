# Plugins

BossConsole's **Toolbox** is where you install and manage workspace tools. Plugins can contribute tabs and panels, MCP tools for agents, or services used by other plugins.

## Install and manage tools

1. Open **Toolbox**.
2. Browse or search for a plugin and install it.
3. Enable it and open the surface it contributes.
4. Use Toolbox's **MCP** tab to inspect and control its agent-facing tools.

Use the plugin's update controls to install compatible updates. Many plugins can reload while the app is running; infrastructure plugins may require a restart. Account roles and permissions can limit availability.

| Common plugin | Provides |
| --- | --- |
| **Fluck Browser** | Embedded browser tabs and browser automation tools. |
| **Terminal** | BossTerm terminals, splits, sharing, and MCP connectivity. |
| **Code Editor** | BossEditor-based editing. |
| **Toolbox / Plugin Manager** | Plugin installation, management, and MCP tool controls. |

Store signatures validate a plugin's identity/version/content binding. They are not a guarantee that a plugin is harmless. Installed JVM plugins run in the host process, so inspect the publisher and capabilities before installing unfamiliar tools.

## A plugin surface beside an agent

[![The Arcade 2048 plugin beside Fluck Agent in BossConsole](https://raw.githubusercontent.com/wiki/risa-labs-inc/BossConsole/images/arcade-fluck.png)](https://raw.githubusercontent.com/wiki/risa-labs-inc/BossConsole/images/arcade-fluck.png)

Arcade contributes a visible game surface and agent-callable tools. This capture shows Fluck Agent looking up tools during an in-progress session; it does not establish that the agent completed the game. macOS capture published on [risaboss.com](https://risaboss.com/product/2026-09/arcade-fluck.png) in September 2026; the version was not identified. Click for the original 2940 × 1912 image.

## Build a plugin

Start with **Toolbox → Create → Tool Creator** to scaffold a plugin and launch a
coding agent. Hosted BOSS gives ordinary users the publishing and key-creation
permissions; refresh your session if the controls are missing. Follow
**[Create and publish a plugin](Create-and-Publish-a-Plugin)** for GitHub setup,
your own publish key, and release verification.

### Developer CLI alternative

The developer CLI can create a starter project:

```sh
boss plugin init my-tools
cd my-tools
./gradlew build
boss plugin validate .
boss plugin link .
```

The link step expects built plugin output. Available templates include MCP tools, UI panels, background services, and full plugins. See the [Plugin Launchpad guide](https://github.com/risa-labs-inc/BossConsole/blob/main/docs/PLUGIN_LAUNCHPAD.md) for options and validation diagnostics.

## Repository layout

Dynamic plugins live in [boss-plugins](https://github.com/risa-labs-inc/boss-plugins), with individual plugins tracked as Git submodules. A commit inside a plugin belongs to that plugin's repository; updating the umbrella pointer is a separate change.

Plugins depend on `boss-plugin-api` as `compileOnly`; the running host supplies it. Follow each plugin's `AGENTS.md` and build instructions. Many use `./gradlew buildPluginJar` to produce the distributable JAR.

For manual testing, release-mode plugins live under `~/.boss/plugins/`; debug-mode plugins use `~/.boss_debug/plugins/`. Match the data root to the instance you are testing.

Sources: [plugin catalog and repositories](https://github.com/risa-labs-inc/boss-plugins), [developer CLI](https://github.com/risa-labs-inc/BossConsole/blob/main/docs/PLUGIN_LAUNCHPAD.md).

---

**Continue:** [Home](Home) · [← Agents and MCP](Agents-and-MCP) · [Live sessions and window sharing →](Live-Sessions-and-Window-Sharing)
