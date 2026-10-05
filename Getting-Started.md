# Getting started

## Install BossConsole

Use [bossconsole.ai/downloads](https://bossconsole.ai/downloads) or the [official release downloads](https://github.com/risa-labs-inc/BossConsole-Releases/releases).

| Platform | Installer |
| --- | --- |
| macOS | Universal DMG for Apple Silicon and Intel, or Homebrew. |
| Windows | MSI for x64 or ARM64. |
| Linux | DEB, RPM, or JAR for AMD64 or ARM64. |

On macOS, Homebrew installation is:

```sh
brew install --cask boss
```

Pick the installer matching your system architecture. The [README download table](https://github.com/risa-labs-inc/BossConsole#downloads) also provides links that resolve to the latest stable release.

## Your first session

1. Launch **BOSS** and sign in when you need account-backed features. Use the same account across BossConsole, BossTerm, and [cli.risaboss.com](https://cli.risaboss.com/).
2. Open **Toolbox** and install or enable the tools you need. Browser, Terminal, and Code Editor are provided by plugins.
3. Open a project folder, then arrange your browser, terminal, and editor in [split panes](Spaces-and-Everyday-Use).
4. If you use an agent CLI, open **Toolbox → MCP** and attach your installed client. See [Agents and MCP](Agents-and-MCP).
5. Review the exposed tools and turn off the ones you do not want the agent to use.

The external agent CLI must be installed separately. BossConsole supports attachment workflows for Claude Code, Codex, Gemini CLI, and OpenCode; you can also use compatible MCP clients.

## Use your session from another device

Open [cli.risaboss.com](https://cli.risaboss.com/) and sign in with the host's BOSS account. The page separates **BossTerm live sessions** from **BossConsole live sessions**.

Terminals must have sharing active to appear. BossConsole window sharing starts automatically after sign-in when the local sharing settings and capture permission allow it. Full-window publishing currently requires **macOS 14 or later**; see the [sharing guide](Live-Sessions-and-Window-Sharing) before setting it up.

## Next steps

[Save your layout as a Space](Spaces-and-Everyday-Use) · [Install more plugins](Plugins) · [Learn the local CLI](CLI) · [Troubleshoot a missing feature](Troubleshooting)

Source: [installation and agent setup in the README](https://github.com/risa-labs-inc/BossConsole#readme).
