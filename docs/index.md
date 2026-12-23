---
icon: lucide/hammer
---

# Introduction

Fabricate is a minimal build system.
Instead of fully abstracting away toolchains, compiler flags, and dependency management, it is a thin layer over [Ninja](https://ninja-build.org/).
You write the build in Lua, and Fabricate turns it into a Ninja build file.
Built-in modules handle common toolchains, and you can write your own rules wherever you need more control.

Fabricate primarily caters to projects that call their compilers, assemblers, and linkers directly, such as kernels and firmware.
However, tries to be flexible enough to be useful for projects of any kind.

## What Fabricate is not

- **A build runner.**
  Fabricate only writes a Ninja build file, and Ninja runs the build, so you need both.
- **A package manager.**
  A dependency is a Git repository at a revision that you choose, and your `fab.lua` builds the files it needs from it.
  Fabricate does not pick versions or fetch the dependencies of your dependencies.
- **A configure tool.**
  `fab.lua` can find programs on your `PATH` and list files, but it cannot run programs or read file contents.
  So it cannot try a test compile or ask `pkg-config` for flags; pass such settings in with [options](reference/config.md#faboption) instead.

## Who this is for

Fabricate is a good fit when:

- you call compilers, assemblers, and linkers yourself and want full control over their flags, for example for a kernel or firmware,
- your build mixes several tools or generates source files, and you want to write that logic in a programming language,
- you know which tools are installed on the machines that build your project.

Use another tool when:

- your language has its own build tool, such as Cargo or `go build`,
- your project must build on machines you do not control, where the build has to detect libraries and compiler features, which is what CMake and Meson are made for,
- you need a stable configuration format, because Fabricate is at version 0.4 and new versions can still change the Lua API.

To get started, [install Fabricate](installation.md) and follow the [quick start](quick-start.md).
