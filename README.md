# mocha-tui

Use mocha from your terminal: tasks, boards, search and your agents, with the
keyboard.

Releases of mocha-tui are published here. This repository holds no source code.

## Install

```sh
curl -fsSL https://github.com/Pieli/mocha-tui-release/releases/latest/download/install-tui.sh | sh
```

The script picks the build for your system (Linux or macOS, x86_64 or arm64),
checks its sha256 and installs it to `~/.local/bin/mocha-tui`. If that folder
isn't on your `PATH`, it tells you.

Then run:

```sh
mocha-tui
```

Sign in with your mocha account: email and password, or `Ctrl+G` for Google in
the browser. Press `?` for every shortcut and `:` for the command palette.

### Options

| Variable                | Does                                          |
| ----------------------- | --------------------------------------------- |
| `MOCHA_TUI_INSTALL_DIR` | install somewhere else (default `~/.local/bin`) |
| `MOCHA_TUI_VERSION`     | install a specific version, e.g. `0.1.0`      |

```sh
curl -fsSL https://github.com/Pieli/mocha-tui-release/releases/latest/download/install-tui.sh | MOCHA_TUI_INSTALL_DIR=/usr/local/bin sh
```

### Update

Run the install command again. If your version is too old for the mocha cloud,
mocha-tui tells you so and shows the command.

### Manual install

Download `mocha-tui-<version>-<target>.tar.gz` and its `.sha256` from the
[latest release](https://github.com/Pieli/mocha-tui-release/releases/latest),
then:

```sh
sha256sum -c mocha-tui-*.tar.gz.sha256   # macOS: shasum -a 256 -c …
tar -xzf mocha-tui-*.tar.gz
mv mocha-tui-*/mocha-tui ~/.local/bin/
```

| System              | Target                       |
| ------------------- | ---------------------------- |
| Linux x86_64        | `x86_64-unknown-linux-musl`  |
| Linux arm64         | `aarch64-unknown-linux-musl` |
| macOS Apple silicon | `aarch64-apple-darwin`       |
| macOS Intel         | `x86_64-apple-darwin`        |

There is no Windows build yet.

### Uninstall

```sh
rm ~/.local/bin/mocha-tui
rm -rf ~/.config/mocha-tui                         # sign-in and settings, Linux
rm -rf ~/Library/Application\ Support/mocha-tui    # sign-in and settings, macOS
```

## Agents

Tasks work on their own. To run agents, the mocha desktop app has to be open on
one of your computers: mocha-tui starts the agents there and shows their
replies and questions.
