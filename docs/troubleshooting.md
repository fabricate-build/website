---
icon: lucide/wrench
---

# Troubleshooting

Errors in `fab.lua` show the line they come from, as `fab.lua:<line>:`, followed by a stack trace.

## Finding the problem

- Add `print()` calls to `fab.lua`.
  Their output appears during setup, prefixed with `[LUA PRINT]`.
- Set `RUST_LOG=debug` to see the paths that Fabricate resolved and the rules and build steps it created:

    ```sh
    RUST_LOG=debug fabricate setup
    ```

- Run `ninja -C build -v` to see the full command of each build step, instead of its description.

## Setup and the command line

### Setup cannot find a file or directory

```text
Failed to canonicalize config file path (it likely does not exist)
Failed to canonicalize project directory path (it likely does not exist)
Failed to canonicalize dependency config file path (it likely does not exist)
```

Fabricate looks for `fab.lua` and `fab-deps.toml` in the project directory, which is the current directory by default.
Run the command from your project directory, or pass `--project-dir`.
`--config` and `--deps-config` are relative to the project directory, not the current directory.
`fabricate fetch` shows the last error when there is no `fab-deps.toml`.

### Ninja is not found

```text
Warning: failed to locate ninja, cannot cleanup or generate compdb (cannot find binary path)
```

Setup still writes the build file, but it cannot delete old outputs or write `compile_commands.json`, and you cannot build.
Install [Ninja](https://ninja-build.org/) and make sure it is on your `PATH`.

### An option is not in `key=value` form

```text
error: invalid value 'mode' for '--option <OPTION>': `mode` is not a key value pair
```

Write options as `-o name=value`, for example `-o mode=release`.

### The build directory is from another Fabricate version

```text
Fabricate cache is not intact
Unsupported fabricate cache version: 3
```

The build directory was set up by a different version of Fabricate, or its `fabricate_cache.toml` is damaged.
Delete the build directory and run `fabricate setup` again.

## Errors in `fab.lua`

### `fab.lua` does not return a table

```text
error converting Lua nil to HashMap<PathBuf, Either<UserDataRef<Artifact>, UserDataRef<Source>>> (expected table)
```

`fab.lua` must end by returning the [install table](reference/config.md#install-table).
If there is nothing to install, end it with `return {}`.

### An install table value is not a file

```text
error converting Lua table to Either<UserDataRef<Artifact>, UserDataRef<Source>>
```

Each value in the install table must be a single source or artifact.
A `table` here usually means a list from `sources()`: take its first item with `sources(...)[1]`.
A `string` here means a plain path: wrap it in `sources(fab.project_dir / "...")[1]`.

### A build step input is not a source or artifact

```text
bad argument #3 to `RuleRef.build`: error converting Lua string to userdata
error converting Lua Userdata to Source or Artifact
```

Inputs must be sources or artifacts, not strings or path objects.
Turn paths into sources with [`sources()`](reference/config.md#sources).

### A build step has no variables table

```text
bad argument #4 to `RuleRef.build`: error converting Lua nil to HashMap<String, String> (expected table)
```

`rule:build()` needs a variables table, even when it is empty: `rule:build("out.txt", inputs, {})`.

### A variable is unknown

```text
variables contains an unknown variable `cflags`
```

The rule's command and description do not use `@cflags@`.
Check the spelling, and write the variable name in lowercase in `rule:build()`, even if the command uses `@CFLAGS@`.

### An output or depfile name is invalid

```text
output name `obj/main.o` contains invalid characters
depfile `obj/main.d` contains invalid characters
```

Output and depfile names can only contain letters, digits, `-`, `_`, and `.`.
They cannot contain `/`: every artifact goes directly into `output/`.

### Two build steps have the same output

```text
build with output path `output/main.o` already exists
```

Each output name must be unique in the project.
To name one output per source, use [`generator_artifact_name()`](reference/config.md#generator_artifact_name).

With the built-in modules, this also happens when you compile the same source twice, for example for two programs.
Compile shared sources once with `cc:generate()`, and pass the objects to each `cc:link()`.

### A rule is defined twice

```text
a rule with the name `compiler_gcc_compile` is already defined
```

A `get_*` function from a built-in module was called twice for the same tool, or `fab.define_rule()` was called twice with the same name.
Call each `get_*` function once and reuse the result.

### A source file does not exist

```text
source path `/home/me/hello/src/mian.c` not found
```

Check the path.
Paths are relative to the path object you join them to, usually `fab.project_dir`.

### A dependency is unknown

```text
unknown dependency `greet`
```

There is no `[greet]` table in `fab-deps.toml`, or setup did not find `fab-deps.toml`.

### An option is missing or has a wrong value

```text
option `mode` is missing
value `fast` for option `mode` is not one of the allowed values
value `1` for option `lto` is not a boolean
value `abc` for option `jobs` is not a number
```

Pass the option with `-o name=value`, using a value that matches the [option type](reference/config.md#faboption).

## Dependencies

### A revision does not exist

```text
Failed to resolve revision `v2.0`
```

The repository has no commit, tag, or branch named in `revision`.
Check `fab-deps.toml`.

### `fab-deps.toml` is invalid

```text
missing field `revision`
unknown variant `svn`, expected `git`
```

Each dependency needs `type`, `url`, and `revision`, and `type` must be `"git"`.
See the [dependency file reference](reference/dependencies.md).

### A dependency does not update

A dependency on a commit hash or tag stays at that revision until you change `revision`.
A dependency in `fab-deps/` stays as it was at the last `fabricate fetch`, so run `fabricate fetch` to update it.
See [choosing a revision](reference/dependencies.md#choosing-a-revision).

## Installing

### A file has not been built

```text
Unable to install artifact `output/hello`, it does not exist
```

Run `ninja -C build` before `fabricate install`.

### The prefix is not writable

```text
Unable to install artifact `output/hello`, could not create dest dir `/usr/local/bin`
```

Run the install as a user who can write to the prefix, or install into a staging directory with `--dest-dir`.

### The build directory was never set up

```text
Cache is not initialized, make sure the build directory path is correct
```

Run `fabricate setup` first, or point `--build-dir` at the right directory.

## Problems without an error

### A new source file is not built

Globs run during setup.
Run `fabricate setup` again after you add, remove, or rename source files.

### Outputs disappear or options are back to their defaults

Setup does not remember `-o` or `--prefix` from earlier runs, and it deletes outputs that the current configuration no longer produces.
Pass the same options on every setup.
See [how a build runs](concepts.md#how-a-build-runs).

### An option has no effect

Fabricate ignores `-o` values that `fab.lua` never reads.
Check that the name matches the one in `fab.option()`.
