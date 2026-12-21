---
icon: lucide/list-checks
---

# Common tasks

## Build debug and release configurations

Read the configuration from an [option](reference/config.md#faboption), and give each configuration its own build directory.

```lua
local c = require("lang_c")
local cc = c.get_gcc()

local mode = fab.option("mode", { "debug", "release" }) or "debug"

local args = { "-Wall" }
if mode == "release" then
    table.insert(args, "-O2")
else
    table.insert(args, "-g")
end

local hello = cc:compile("hello", sources(fab.project_dir:glob("src/*.c")), args)

return { ["bin/hello"] = hello }
```

```sh
fabricate setup -b build-debug
fabricate setup -b build-release -o mode=release
ninja -C build-release
```

When you run setup on `build-release` again, pass `-o mode=release` again.

## Use a different compiler

Pass the compiler's name or path to `get_gcc()` or `get_clang()`.
To choose it at setup time, read it from an option:

```lua
local c = require("lang_c")

local cc = c.get_gcc(fab.option("cc", "string"))
if cc == nil then
    error("C compiler not found")
end
```

```sh
fabricate setup -b build-arm -o cc=aarch64-linux-gnu-gcc
```

Without `-o cc=...`, `get_gcc()` looks up `gcc`.

## Add a dependency

1. Add the repository to `fab-deps.toml` in your project directory:

    ```toml
    [greet]
    type = "git"
    url = "https://github.com/example/greet.git"
    revision = "3f2a1c9e5b7d8f0a1b2c3d4e5f60718293a4b5c6"
    ```

2. Use it in `fab.lua`:

    ```lua
    local c = require("lang_c")
    local cc = c.get_gcc()
    local greet = fab.dependency("greet")

    local srcs = sources(fab.project_dir:glob("src/*.c"), greet:glob("src/*.c"))
    local app = cc:compile("app", srcs, {}, { c.include_dir(greet / "include") })
    ```

3. Run `fabricate setup`.
   It clones the repository into the build directory.

See the [dependency file reference](reference/dependencies.md) for how revisions and fetching work.

## Generate source files

Define a rule that runs your generator, and use its artifact like any other source.

```lua
local c = require("lang_c")
local cc = c.get_gcc()

local codegen = fab.define_rule(
    "codegen",
    "python3 @script@ @in@ @out@",
    "Generating @out@"
)

local script = sources(fab.project_dir / "tools/gen_greeting.py")
local greeting_c = codegen:build(
    "greeting.c",
    sources(fab.project_dir / "data/greeting.txt"),
    { script = script[1].path },
    script
)

local srcs = sources(fab.project_dir:glob("src/*.c"))
table.insert(srcs, greeting_c)

local app = cc:compile("app", srcs)
```

- `@script@` is a variable that the build step sets to the script's path.
  The path comes from the source object, because commands run in the build directory.
- The script is also an implicit input, so the file is generated again when the script changes.

A generated header must exist before the files that include it are compiled.
Pass the header's artifact, here `version_h`, as an implicit input of the compile steps.
Also add `-Ioutput`, because artifacts are in `output/` in the build directory:

```lua
local objects = cc:generate(sources(fab.project_dir:glob("src/*.c")), { "-Ioutput" }, {}, { version_h })
local app = cc:link("app", objects)
```

## Mix C and assembly

Use [`generate()`](reference/config.md#generate) to send each file type to its own tool, then link all the objects together.

```lua
local c = require("lang_c")
local nasm_mod = require("lang_nasm")

local cc = c.get_gcc()
local nasm = nasm_mod.get_nasm()

local objects = generate(sources(fab.project_dir:glob("src/*.{c,asm}")), {
    c = function(files) return cc:generate(files, { "-O2" }) end,
    asm = function(files) return nasm:generate(files, { "-f", "elf64" }) end,
})

local app = cc:link("app", objects)

return { ["bin/app"] = app }
```

## Install and package

Set the install prefix during setup, build, then install.
`--dest-dir` puts the files in a staging directory instead of the real prefix, which is what packaging tools expect.

```sh
fabricate setup --prefix /usr
ninja -C build
fabricate install --dest-dir "$PWD/pkg"
```

With the install table `{ ["bin/hello"] = hello }`, this creates `pkg/usr/bin/hello`.
To install into the real prefix, leave out `--dest-dir` and run the command as a user who can write to the prefix.

## Clean the build

- To remove everything that was built, run `ninja -C build -t clean`.
  The next `ninja -C build` builds everything again.
- To start over, delete the build directory and run `fabricate setup` again.
  This also deletes the dependencies that setup fetched into it.

You do not need to clean after removing a build step from `fab.lua`.
The next setup deletes its output.

## Set up your editor

For C code, point your language server at `compile_commands.json` in the build directory.
clangd finds `build/compile_commands.json` on its own.
For another build directory, start clangd with `--compile-commands-dir=<dir>`.

For `fab.lua`, run this in your project directory:

```sh
fabricate support setup-lsp
```

It writes a `.luarc.json` that gives the Lua language server (LuaLS) completion and type checks for the Fabricate API.
The file contains absolute paths for your machine, so you may want to keep it out of version control.
See [`fabricate support setup-lsp`](reference/commands.md#fabricate-support-setup-lsp).

## Run in CI

```sh
fabricate setup -o mode=release
ninja -C build
```

Both commands exit with a non-zero status on failure.
Setup needs network access to fetch dependencies, unless they are already in `fab-deps/` at the right revision.
To fetch in a separate step, or to restore dependencies from a CI cache, use `fabricate fetch` and the [`fab-deps/` directory](reference/dependencies.md#fetching-ahead-of-time).
