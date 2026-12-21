---
icon: lucide/rocket
---

# Quick start

This page builds a small C program.
You need Fabricate, Ninja, and GCC on your `PATH`.

## Create the project

Create this layout:

```text
hello/
├── fab.lua
└── src/
    └── main.c
```

`src/main.c`:

```c
#include <stdio.h>

int main(void) {
    printf("Hello from Fabricate!\n");
    return 0;
}
```

`fab.lua`:

```lua
local c = require("lang_c")

local cc = c.get_gcc()
if cc == nil then
    error("gcc not found")
end

local srcs = sources(fab.project_dir:glob("src/*.c"))
local hello = cc:compile("hello", srcs, { "-O2", "-Wall" })

return {
    ["bin/hello"] = hello,
}
```

What each part does:

- `require("lang_c")` loads the built-in C module.
- `c.get_gcc()` finds `gcc` on your `PATH`, or returns `nil` if there is none.
  To use Clang, call `c.get_clang()` instead.
- `fab.project_dir:glob("src/*.c")` lists the C files in `src/`.
  `sources()` turns them into sources that build steps accept.
- `cc:compile()` compiles each source and links the results into a program named `hello`.
- The returned table is the install table.
  It tells `fabricate install` to copy `hello` to `bin/hello` under the install prefix.

## Set up the build

Run this in the `hello/` directory:

```console
$ fabricate setup
Fetching dependencies...
Dependencies are up-to-date
Evaluating configuration...
```

Fabricate runs `fab.lua`, creates the build directory `build/`, and writes the Ninja build file into it.

## Build

```console
$ ninja -C build
ninja: Entering directory `build'
[1/2] Compiling C object output/gen_.._src_main.c.o from ../src/main.c
[2/2] Linking C objects output/gen_.._src_main.c.o to output/hello
```

Everything the build produces goes to `build/output/`:

```console
$ ./build/output/hello
Hello from Fabricate!
```

When you edit `src/main.c`, run `ninja -C build` again.
When you add a new `.c` file, run `fabricate setup` first, so that the glob picks it up.
See [when to run setup again](concepts.md#how-a-build-runs).

## Install

`fabricate install` copies the files from the install table.
This example installs into a staging directory, so it does not need root:

```sh
fabricate install --dest-dir "$PWD/stage"
```

The program is now at `stage/usr/local/bin/hello`.
