# jev-bookmarks Architecture

## Function & public port map

| Module | Source | Owner | Responsibility | Public port |
| --- | --- | --- | --- | --- |
| `cli` | `src/jev_bookmarks/cli.py`, `runner.py`, `settings.py`, `paths.py`, `phonebook.py`, `typesafe.py` | Isabel (`bot-2e8ca15c`) | CLI entry, bookmark/phonebook resolution, settings, TypeSafe integration, task runner | `jev-bookmarks CLI` |
| `browser` | `src/jev_bookmarks/browser.py`, `harnesses/`, `platforms/` | Isabel (`bot-2e8ca15c`) | Cross-OS browser & AI harness launching and session wiring | `browser & harness launcher` |
| `native-host` | `src/jev_bookmarks/native_host.py`, `history_bridge.py`, `bin/` | Isabel (`bot-2e8ca15c`) | Native messaging host bridging local CLI and Chrome extension | `Chrome native messaging bridge` |
| `extension` | `extension/` | Isabel (`bot-2e8ca15c`) | Chrome extension reading/forwarding bookmark & history context | `Chrome bookmark/history extension` |
| `install` | `src/jev_bookmarks/install.py` | Isabel (`bot-2e8ca15c`) | Cross-OS installation and native-messaging manifest registration | `install/uninstall/native-host setup` |

## Data-flow diagram

```
User / AI Harness
  │  jev-bookmarks CLI
  ▼
cli (cli.py / runner.py / phonebook.py / typesafe.py)
  ├──► install (install.py) ──► OS native messaging manifest & setup
  └──► browser (browser.py / harnesses/ / platforms/)
         └──► native-host (native_host.py / history_bridge.py / bin/)
                └──► extension (extension/background.js) ──► Chrome
```
