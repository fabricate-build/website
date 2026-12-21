---
icon: lucide/package
---

# Built-in modules

Built-in modules define rules and build steps for common tools.
Load one with `require`:

```lua
local c = require("lang_c")
```

| Module                    | Provides                                   |
| ------------------------- | ------------------------------------------ |
| [`lang_c`](#lang_c)       | GCC and Clang, to compile and link C code. |
| [`lang_nasm`](#lang_nasm) | The NASM assembler.                        |
| [`ld`](#ld)               | The `ld.lld` and `ld` linkers.             |

Each `get_*` function looks up its tool on your `PATH` and returns `nil` if the tool is not found.
It also defines the rules for that tool, so call it once and reuse the result.
A second call for the same tool fails with ``a rule with the name `...` is already defined``.

Inputs can be sources or artifacts everywhere, so you can compile generated files and link objects from other build steps.

## `lang_c`

```lua
local c = require("lang_c")

local cc = c.get_gcc()
local includes = { c.include_dir(fab.project_dir / "include") }
local hello = cc:compile("hello", sources(fab.project_dir:glob("src/*.c")), { "-O2" }, includes)
```

| Function              | Returns           | Description                                                  |
| --------------------- | ----------------- | ------------------------------------------------------------ |
| `c.get_gcc(path)`     | compiler or `nil` | A GCC compiler.                                              |
| `c.get_clang(path)`   | compiler or `nil` | A Clang compiler.                                            |
| `c.get_compiler()`    | compiler or `nil` | The first of `cc`, Clang, and GCC found on your `PATH`.      |
| `c.include_dir(path)` | include directory | Wraps a path object for the `include_dirs` parameters below. |

`path` in `get_gcc` and `get_clang` is optional.
It is a program name or path to use instead of `gcc` or `clang`, for example a cross compiler:

```lua
local cc = c.get_gcc("aarch64-linux-gnu-gcc")
```

Compile steps track the headers that each source includes, so changing a header rebuilds the files that use it.
They are also recorded in `compile_commands.json`.

Object files are named after their source, so you can compile each source only once per project.
To use the same objects in several programs, compile them once with `cc:generate()` and pass them to each `cc:link()`.

### `cc:compile()`

```lua
cc:compile(output, sources, args, include_dirs, linker_script, implicit_inputs)
```

Compiles each source into an object file and links the objects into `output`.
Returns the linked file as an artifact.

| Parameter         | Type                          | Default  | Description                                    |
| ----------------- | ----------------------------- | -------- | ---------------------------------------------- |
| `output`          | string                        | required | Name of the linked file.                       |
| `sources`         | list of sources and artifacts | required | The C files to compile.                        |
| `args`            | list of strings               | `{}`     | Flags for both compiling and linking.          |
| `include_dirs`    | list of include directories   | `{}`     | Passed as `-I` flags when compiling.           |
| `linker_script`   | source or artifact            | `nil`    | Passed as `-T` when linking.                   |
| `implicit_inputs` | list of sources and artifacts | `{}`     | Extra files that make the link step run again. |

### `cc:generate()`

```lua
cc:generate(sources, args, include_dirs, implicit_inputs)
```

Compiles each source into its own object file.
Returns the object files as a list of artifacts, named with [`generator_artifact_name()`](config.md#generator_artifact_name).
`implicit_inputs` are extra files that every compile step depends on, such as a generated header.

### `cc:compile_object()`

```lua
cc:compile_object(output, source, include_dirs, args, depfile, implicit_inputs)
```

Compiles one source into the object file `output`.
Note that `include_dirs` comes before `args` here.
`depfile` is the name of the dependency file the compiler writes, and defaults to `output .. ".d"`.

### `cc:link()`

```lua
cc:link(output, objects, args, linker_script, implicit_inputs)
```

Links object files into `output`, using the compiler as the linker driver.
The parameters match [`cc:compile()`](#cccompile).

### Rules

A compiler's rules are in `cc.compile_rule` and `cc.link_rule`, if you want to add build steps to them directly with [`rule:build()`](config.md#rulebuild).

## `lang_nasm`

```lua
local nasm_mod = require("lang_nasm")

local nasm = nasm_mod.get_nasm()
local objects = nasm:generate(sources(fab.project_dir:glob("src/*.asm")), { "-f", "elf64" })
```

`nasm_mod.get_nasm(path)` returns a NASM assembler, or `nil`.
`path` is optional, and replaces `nasm` as the program to look up.

Assemble steps track files pulled in with `%include`.

### `nasm:assemble()`

```lua
nasm:assemble(output, source, args, depfile, implicit_inputs)
```

Assembles one source into `output`.
`args` is a list of flags and is required; pass `{}` for none.
`depfile` defaults to `output .. ".d"`.

### `nasm:generate()`

```lua
nasm:generate(sources, args, implicit_inputs)
```

Assembles each source into its own object file and returns them as a list of artifacts.
`args` is required, as in `nasm:assemble()`.

The assembler's rule is in `nasm.rule`.

## `ld`

```lua
local ld_mod = require("ld")

local ld = ld_mod.get_linker()
local script = sources(fab.project_dir / "linker.ld")[1]

-- objects: artifacts from earlier build steps, for example nasm:generate()
local kernel = ld:link("kernel.elf", objects, {}, script)
```

`ld_mod.get_linker(linker_type, path)` returns a linker, or `nil`.

| Call                                         | Uses                                     |
| -------------------------------------------- | ---------------------------------------- |
| `get_linker()`                               | `ld.lld` if it is found, otherwise `ld`. |
| `get_linker("ld.lld")` or `get_linker("ld")` | Only that program.                       |
| `get_linker(nil, "/opt/cross/bin/ld")`       | The program at that path.                |

### `linker:link()`

```lua
linker:link(output, objects, args, linker_script, implicit_inputs)
```

Links object files into `output`.

| Parameter         | Type                          | Default  | Description                                    |
| ----------------- | ----------------------------- | -------- | ---------------------------------------------- |
| `output`          | string                        | required | Name of the linked file.                       |
| `objects`         | list of sources and artifacts | required | The object files to link.                      |
| `args`            | list of strings               | `{}`     | Linker flags.                                  |
| `linker_script`   | source or artifact            | `nil`    | Passed as `-T`.                                |
| `implicit_inputs` | list of sources and artifacts | `{}`     | Extra files that make the link step run again. |

The linker's rule is in `ld.rule`.
