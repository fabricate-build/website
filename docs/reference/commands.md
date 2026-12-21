---
icon: lucide/square-terminal
---

# Command reference

```text
fabricate <command> [options]
```

`fabricate --help` and `fabricate <command> --help` print usage.
`fabricate --version` prints the version.

Fabricate exits with status `0` on success, `1` when a command fails, and `2` when the command line is invalid.
It prints errors to standard error, followed by the list of causes.

## `fabricate setup`

Runs `fab.lua`, fetches missing [dependencies](dependencies.md), and updates the build directory.
Creates the build directory if it does not exist.

```sh
fabricate setup -b build-release -o mode=release --prefix /opt/hello
```

| Option                       | Default           | Description                                                                                                        |
| ---------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| `-b`, `--build-dir <dir>`    | `./build`         | The build directory, relative to the current directory. You can also set the `BUILD_DIR` environment variable.     |
| `-p`, `--project-dir <dir>`  | `./`              | The project directory, relative to the current directory. You can also set the `PROJECT_DIR` environment variable. |
| `--config <file>`            | `./fab.lua`       | The config file, relative to the project directory.                                                                |
| `--deps-config <file>`       | `./fab-deps.toml` | The dependency file, relative to the project directory. Setup works without one.                                   |
| `--prefix <dir>`             | `/usr/local`      | The install prefix that `fabricate install` uses.                                                                  |
| `-o`, `--option <key=value>` |                   | Sets an option for [`fab.option()`](config.md#faboption). Repeat it for each option.                               |

Setup uses only the options on its own command line; it does not [remember earlier runs](../concepts.md#how-a-build-runs).

When Ninja is on your `PATH`, setup also:

- deletes the outputs of build steps that no longer exist, when it runs on an existing build directory,
- writes `compile_commands.json` into the build directory, if any rule records compile commands.

Without Ninja, setup prints a warning and skips both.

## `fabricate fetch`

Clones or updates every dependency into `fab-deps/` in the project directory.
See [fetching ahead of time](dependencies.md#fetching-ahead-of-time).

| Option                      | Default           | Description                                                                                                        |
| --------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| `-p`, `--project-dir <dir>` | `./`              | The project directory, relative to the current directory. You can also set the `PROJECT_DIR` environment variable. |
| `--deps-config <file>`      | `./fab-deps.toml` | The dependency file, relative to the project directory. It must exist.                                             |

## `fabricate install`

Copies each file in the [install table](config.md#install-table) to `<prefix>/<install path>`, creating directories as needed.
Existing files are overwritten.

Run it after you build with Ninja:

```sh
fabricate install
```

| Option                    | Default   | Description                                                                                                                                |
| ------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `-b`, `--build-dir <dir>` | `./build` | The build directory. You can also set the `BUILD_DIR` environment variable.                                                                |
| `-d`, `--dest-dir <dir>`  |           | A directory to put in front of every install path, for staged installs and packaging. You can also set the `DESTDIR` environment variable. |

For example, with the prefix `/usr/local` and `--dest-dir /tmp/stage`, the install path `bin/hello` goes to `/tmp/stage/usr/local/bin/hello`.

`fabricate install` does not build anything.
If a file from the install table has not been built yet, the install fails.

## `fabricate support setup-lsp`

Sets up the [Lua language server](https://luals.github.io/) (LuaLS) so that your editor knows the Fabricate API in `fab.lua`.
It writes Fabricate's API definitions into a support directory, and writes `.luarc.json` into the current directory.
Run it in your project directory.

| Option                | Default                                                                                  | Description                         |
| --------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------- |
| `--support-dir <dir>` | `./fabricate/lsp-support` in your user data directory, such as `~/.local/share` on Linux | Where to write the API definitions. |

The definitions do not update by themselves.
Run `setup-lsp` again after you upgrade Fabricate.

!!! warning

    `setup-lsp` replaces any existing `.luarc.json` in the current directory.

!!! note

    The `.luarc.json` and support directory are not supposed to be tracked by version control.

## `fabricate support completions`

```text
fabricate support completions <shell>
```

Prints a completion script for `<shell>`.
Run `fabricate support completions --help` to see the supported shells.

For example, for bash:

```sh
fabricate support completions bash > ~/.local/share/bash-completion/completions/fabricate
```

## `fabricate support licenses`

Prints Fabricate's license and the notices for the third-party code it includes.
