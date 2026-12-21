---
icon: lucide/lightbulb
---

# Concepts

## How a build runs

A build takes three commands:

1. `fabricate setup` runs your config file, `fab.lua`, fetches dependencies, and writes a Ninja build file into the build directory.
2. `ninja -C build` runs the build.
   Ninja rebuilds only the outputs whose inputs changed.
3. `fabricate install` copies the files from the [install table](#install-table) to their install location.

Ninja does not re-run `fabricate setup` for you.
Run `fabricate setup` again after you:

- edit `fab.lua` or `fab-deps.toml`,
- add, remove, or rename source files, because globs only run during setup,
- want different [options](#options) or a different install prefix.

!!! warning "Setup does not remember options"
    Each `fabricate setup` run uses only the `-o` and `--prefix` values on its own command line.
    If you leave them out, setup goes back to the defaults.
    Setup also deletes the outputs of build steps that no longer exist, so running it without your usual options can remove files that only those options produced.

## Project directory and build directory

The *project directory* is the root of your project.
It holds `fab.lua` and, if you use dependencies, `fab-deps.toml`.
By default, it is the current directory.

The *build directory* holds everything that Fabricate and Ninja generate.
By default, it is `./build`.
One project can have several build directories, for example [one per configuration](tasks.md#build-debug-and-release-configurations).

Ninja runs every command from inside the build directory.
The paths that Fabricate puts into commands are relative to the build directory, for example `../src/main.c`.

| Path                    | Contents                                                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `build.ninja`           | The Ninja build file. Every `fabricate setup` overwrites it.                                                              |
| `output/`               | Every file your build steps produce.                                                                                      |
| `deps/`                 | [Dependencies](reference/dependencies.md) fetched during setup.                                                           |
| `compile_commands.json` | A compilation database for editors and tools, if any rule [records compile commands](reference/config.md#fabdefine_rule). |
| `fabricate_cache.toml`  | The install table and prefix, read by `fabricate install`.                                                                |

The build directory also contains a `.gitignore` that ignores everything in it, so Git skips it without changes to your own `.gitignore`.

## The config file

`fab.lua` is a Lua 5.5 script in the project directory.
Fabricate runs it during every `fabricate setup`.
It uses the `fab` API to define rules and build steps, and it must end by returning the install table.
See the [config file reference](reference/config.md).

## Rules and build steps

A *rule* is a command template.
You define one with `fab.define_rule()`.
In the command, `@in@` stands for the inputs and `@out@` for the output.

A *build step* runs a rule once and produces one output file.
You add one with `rule:build()`.

```lua
local copy = fab.define_rule("copy", "cp @in@ @out@", "Copying @in@")
local readme = copy:build("README.txt", sources(fab.project_dir / "README.md"), {})
```

The [built-in modules](reference/modules.md) define rules and build steps for you, so a plain C project may not need any rules of its own.

## Sources, artifacts, and paths

Build steps take two kinds of input:

- A *source* is a file that already exists, in your project or in a dependency.
- An *artifact* is a file that a build step produces.
  `rule:build()` returns one.

To chain build steps, pass the artifact of one step as an input of the next.
Ninja runs them in the right order.

Artifacts go to `output/` in the build directory, under the name you give them.
Names cannot contain `/`, so each artifact name must be unique in the project.

You refer to files through *path objects*.
`fab.project_dir` is the path object for the project directory.
`/` adds path segments, and `glob()` lists matching files.
`sources()` turns path objects into sources, and fails if a file does not exist.

```lua
local main = sources(fab.project_dir / "src" / "main.c")
local all_c = sources(fab.project_dir:glob("src/**/*.c"))
```

## Install table

The table that `fab.lua` returns is the *install table*.
It maps install paths to sources or artifacts.
Install paths are relative to the *install prefix*, which is `/usr/local` unless you pass `--prefix` to `fabricate setup`.

```lua
return {
    ["bin/hello"] = hello,
}
```

See [install table](reference/config.md#install-table) for the details.

## Options

*Options* let you change a build from the command line.
`fab.lua` reads an option with `fab.option()`:

```lua
local mode = fab.option("mode", { "debug", "release" }) or "debug"
```

You set it when you run setup:

```sh
fabricate setup -o mode=release
```

See [`fab.option()`](reference/config.md#faboption) for the option types.

## Dependencies

A *dependency* is another Git repository that your build uses, such as a library.
You list dependencies in `fab-deps.toml`.
Fabricate fetches them during setup, and `fab.dependency(name)` returns a path object for each one.
See [dependency file](reference/dependencies.md).
