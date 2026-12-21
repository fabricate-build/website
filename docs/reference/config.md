---
icon: lucide/file-code
---

# Config file reference

`fab.lua` is a Lua 5.5 script in the project directory.
Fabricate runs it on every `fabricate setup`, and it must return the [install table](#install-table).

## Lua environment

- The base library and the `math`, `string`, `table`, and `package` libraries are available.
  `io`, `os`, `debug`, `coroutine`, and `utf8` are not.
  To pass values such as paths or flags into the build, use [options](#faboption).
- `require` loads Lua files from the project directory: `require("tools.flags")` loads `tools/flags.lua`, and `require("tools")` loads `tools.lua` or `tools/init.lua`.
  It also loads the [built-in modules](modules.md).
- `print()` writes to standard error, with each line prefixed by `[LUA PRINT]`.
  `warn()` uses the prefix `[LUA WARN]`.
- `error("message")` stops setup and prints the message.

## Install table

The value that `fab.lua` returns tells `fabricate install` which files to copy, and where.

- Each key is an install path, relative to the install prefix.
- Each value is a single source or artifact.
  Directories cannot be installed.

```lua
return {
    ["bin/hello"] = hello,
    ["include/hello.h"] = sources(fab.project_dir / "include/hello.h")[1],
}
```

`sources()` returns a list, so take its first item with `[1]`.
If there is nothing to install, return an empty table: `return {}`.

## The `fab` table

| Name                                         | Returns         | Description                                 |
| -------------------------------------------- | --------------- | ------------------------------------------- |
| `fab.project_dir`                            | path object     | The project directory.                      |
| [`fab.define_rule()`](#fabdefine_rule)       | rule            | Defines a rule.                             |
| [`fab.option()`](#faboption)                 | value or `nil`  | Reads an option passed with `-o`.           |
| [`fab.dependency()`](#fabdependency)         | path object     | Returns the root directory of a dependency. |
| [`fab.which()`](#fabwhich)                   | binary or `nil` | Finds a program on `PATH`.                  |
| [`fab.resolve_source()`](#fabresolve_source) | source          | Turns one path object into a source.        |

## `fab.define_rule()`

```lua
fab.define_rule(name, command, description, depstyle, build_compdb)
```

Defines a rule and returns it.
Add build steps to it with [`rule:build()`](#rulebuild).

| Parameter      | Type    | Default    | Description                                                                                                   |
| -------------- | ------- | ---------- | ------------------------------------------------------------------------------------------------------------- |
| `name`         | string  | required   | Unique rule name. Letters, digits, `-`, `_`, and `.` only. Names that start with `fab_` are reserved.         |
| `command`      | string  | required   | The command to run. It can contain [variables](#variables).                                                   |
| `description`  | string  | `nil`      | The text Ninja prints while the command runs. Without it, Ninja prints the command. It can contain variables. |
| `depstyle`     | string  | `"normal"` | How Ninja learns which headers a build step read. See [`depstyle` values](#depstyle-values).                  |
| `build_compdb` | boolean | `false`    | Add this rule's build steps to `compile_commands.json` in the build directory.                                |

To skip an optional parameter and set a later one, pass `nil`:

```lua
local asm = fab.define_rule("asm", "nasm -f elf64 -MD @depfile@ -o @out@ @in@", nil, "gcc")
```

Ninja runs the command from the build directory.
On Unix-like systems, it runs the command through `/bin/sh`, so shell features such as `>` redirects and `$HOME` work.

### Variables

A word between two `@` signs in the command or description is a variable.

| Variable    | Replaced with                                                       |
| ----------- | ------------------------------------------------------------------- |
| `@in@`      | The build step's inputs, separated by spaces.                       |
| `@out@`     | The build step's output path.                                       |
| `@depfile@` | The path of the build step's depfile, from the `depfile` variable.  |
| `@<name>@`  | The value that each build step sets for `<name>` in `rule:build()`. |

- Variable names contain letters, digits, and `_`.
- Names are not case-sensitive in the command, so `@OUT@` and `@out@` are the same.
  When you set a variable in `rule:build()`, write its name in lowercase.
- A variable that a build step does not set is replaced with nothing.
- Write `@@` for a literal `@`.
  An `@` that does not start a variable stays as it is.

### `depstyle` values

| Value             | Use it when the command                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"normal"`        | does not report which headers it read.                                                                                                            |
| `"gcc"`           | writes a Makefile-style depfile, as `gcc -MD -MF <file>` does. Set the `depfile` variable in each build step and pass `@depfile@` to the command. |
| `"msvc"`          | prints the headers it read the way MSVC's `cl /showIncludes` does.                                                                                |
| `"msvc:<prefix>"` | prints them like `"msvc"`, but each line starts with `<prefix>` instead of the English default.                                                   |

With `"gcc"` or `"msvc"`, Ninja rebuilds a build step when a header it read changes.

## `rule:build()`

```lua
rule:build(output, inputs, variables, implicit_inputs)
```

Adds a build step that runs the rule, and returns its output as an artifact.

| Parameter         | Type                          | Default  | Description                                                                                                                                                 |
| ----------------- | ----------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `output`          | string                        | required | Name of the output file. Letters, digits, `-`, `_`, and `.` only. Must be unique in the project. The file goes to `output/<output>` in the build directory. |
| `inputs`          | list of sources and artifacts | required | The files the command reads. They replace `@in@`.                                                                                                           |
| `variables`       | table of strings              | required | Values for the rule's variables. Pass `{}` if there are none.                                                                                               |
| `implicit_inputs` | list of sources and artifacts | `{}`     | Extra files that trigger a rebuild when they change, but do not appear in `@in@`.                                                                           |

The keys in `variables` must be variables that the rule's command or description uses, or `depfile`.
You cannot set `in` or `out`.
A `depfile` value follows the same naming rules as `output`, and the file also goes to `output/`.
Variable values reach the shell as written, like the command.

```lua
local compile = fab.define_rule(
    "cc",
    "gcc -MD -MF @depfile@ @cflags@ -c -o @out@ @in@",
    "Compiling @in@",
    "gcc",
    true
)

local obj = compile:build("main.o", sources(fab.project_dir / "src/main.c"), {
    cflags = "-O2 -Wall",
    depfile = "main.o.d",
})
```

A rule also has a `name` field with the name it was defined with.

## `fab.option()`

```lua
fab.option(name, type, required)
```

Returns the value of an option passed with `fabricate setup -o name=value`, converted to `type`.
Returns `nil` if the option was not passed.

| Parameter  | Type                      | Default  | Description                                                           |
| ---------- | ------------------------- | -------- | --------------------------------------------------------------------- |
| `name`     | string                    | required | The option name. Letters, digits, `-`, `_`, and `.` only.             |
| `type`     | string or list of strings | required | `"string"`, `"number"`, `"boolean"`, or a list of the allowed values. |
| `required` | boolean                   | `false`  | Stop setup with an error if the option was not passed.                |

| `type`      | Accepted values                                                 |
| ----------- | --------------------------------------------------------------- |
| `"string"`  | Any text.                                                       |
| `"number"`  | A number, such as `3` or `0.5`.                                 |
| `"boolean"` | `true`, `yes`, or `ok` for true, and `false` or `no` for false. |
| list        | One of the listed strings.                                      |

Use `or` to give an option a default:

```lua
local mode = fab.option("mode", { "debug", "release" }) or "debug"
local lto = fab.option("lto", "boolean") or false
```

Fabricate ignores `-o` values that `fab.lua` never reads, so a misspelled option name has no effect and causes no error.
Options are [not remembered between setup runs](../concepts.md#how-a-build-runs).

## `fab.dependency()`

```lua
fab.dependency(name)
```

Returns a path object for the root directory of the dependency `name` from [`fab-deps.toml`](dependencies.md).

```lua
local greet = fab.dependency("greet")
local greet_srcs = sources(greet:glob("src/*.c"))
```

## `fab.which()`

```lua
fab.which(name)
```

Looks up a program on `PATH` and returns a binary, or `nil` if it is not found.
`name` can also be a path to the program.
A binary's `path` field holds the absolute path, and `tostring(binary)` returns the same string.

```lua
local python = fab.which("python3")
if python == nil then
    error("python3 not found")
end

local gen = fab.define_rule("gen", python.path .. " @in@ @out@")
```

## `fab.resolve_source()`

```lua
fab.resolve_source(path)
```

Turns one path object into a source.
Fails if the file does not exist.
[`sources()`](#sources) does the same for many paths at once.

## Path objects

`fab.project_dir` and `fab.dependency()` return path objects.

| Operation                 | Returns              | Description                                                                   |
| ------------------------- | -------------------- | ----------------------------------------------------------------------------- |
| `path / "src/main.c"`     | path object          | Adds path segments.                                                           |
| `path:join("src/main.c")` | path object          | Same as `/`.                                                                  |
| `path:glob(pattern, ...)` | list of path objects | Lists what matches under `path`, sorted. See [glob patterns](#glob-patterns). |
| `tostring(path)`          | string               | The path relative to the build directory, for use in commands.                |

- `..` moves up one directory.
- A leading `/` in a segment is ignored: `fab.project_dir / "/src"` is the same as `fab.project_dir / "src"`.
- A path object is not a string.
  To combine it with a string, use `tostring(path)`.

### Glob patterns

`glob` matches each pattern against paths relative to the path object you call it on.

| Syntax     | Matches                             |
| ---------- | ----------------------------------- |
| `*`        | Any characters except `/`.          |
| `?`        | Any one character except `/`.       |
| `**`       | Any number of directories.          |
| `[abc]`    | One of the listed characters.       |
| `{a,b}`    | Either alternative.                 |
| `!pattern` | Removes paths that match `pattern`. |

A path is in the result if it matches any of the patterns, unless it also matches a `!` pattern.

```lua
local srcs = sources(fab.project_dir:glob("src/**/*.c", "src/**/*.asm", "!src/**/test_*"))
```

- Results include directories and hidden files.
  End your patterns with a file name or extension.
- `**` from the project directory also searches `fab-deps/` and any build directory inside the project.
  Glob from a subdirectory such as `src/` instead.
- Globs run during setup.
  After you add or remove files, run `fabricate setup` again.

## Sources, artifacts, and binaries

Each of these objects has a `path` field that holds a string.

| Object   | Created by                          | `path`                                                    |
| -------- | ----------------------------------- | --------------------------------------------------------- |
| source   | `sources()`, `fab.resolve_source()` | Relative to the build directory, such as `../src/main.c`. |
| artifact | `rule:build()`                      | Relative to the build directory, such as `output/hello`.  |
| binary   | `fab.which()`                       | Absolute.                                                 |

## Global helpers

These functions are available in `fab.lua` without `require`.

### `sources()`

```lua
sources(...)
```

Takes path objects or lists of path objects, and returns one list of sources.
Fails if any of the files does not exist.

```lua
local srcs = sources(fab.project_dir / "src/main.c", fab.project_dir:glob("lib/*.c"))
```

### `generate()`

```lua
generate(sources, generators)
```

Groups sources by file extension and passes each group to a function.
Returns all the artifacts that the functions return, as one list.

`generators` maps an extension, without the dot, to a function.
The function takes a list of sources and returns a list of artifacts.
Sources with an extension that has no function are left out.
The groups are sorted by extension, so in the example below the `asm` artifacts come before the `c` artifacts.

```lua
local objects = generate(sources(fab.project_dir:glob("src/*.{c,asm}")), {
    c = function(files) return cc:generate(files, { "-O2" }) end,
    asm = function(files) return nasm:generate(files, { "-f", "elf64" }) end,
})
```

### `generator_artifact_name()`

```lua
generator_artifact_name(source)
```

Returns an artifact name made from the source's path, such as `gen_.._src_main.c` for `../src/main.c`.
The built-in modules use it to name object files.
Use it when your own rule makes one output per source.

## Standard library additions

Fabricate adds these functions to Lua's `table` and `string` libraries.
You can call the `string` functions as methods, for example `name:ends_with(".c")`.

| Function                        | Description                                                                                                           |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `table.extend(t, list)`         | Appends the items of `list` to `t`.                                                                                   |
| `table.merge(t1, t2)`           | Returns a new table with the entries of both. `t2` wins on duplicate keys.                                            |
| `table.join(list, separator)`   | Joins a list of strings with `separator`.                                                                             |
| `table.contains(list, value)`   | Returns whether `list` contains `value`.                                                                              |
| `table.keys(t)`                 | Returns a list of the keys of `t`.                                                                                    |
| `table.map(t, fn)`              | Returns a list of `fn(key, value)` for each entry of `t`.                                                             |
| `table.print(t)`                | Prints each key and value of `t`.                                                                                     |
| `string.starts_with(s, prefix)` | Returns whether `s` starts with `prefix`.                                                                             |
| `string.ends_with(s, suffix)`   | Returns whether `s` ends with `suffix`.                                                                               |
| `string.split(s, separators)`   | Splits `s` at each character in `separators`, and drops empty parts. Splits at whitespace if `separators` is omitted. |
