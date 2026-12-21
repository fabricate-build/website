---
icon: lucide/hammer
---

# Introduction

Fabricate is a meta build system.
You describe your build in a Lua script, `fab.lua`, and Fabricate turns it into a build file for [Ninja](https://ninja-build.org/).
Ninja then runs the build and rebuilds only what changed.

Fabricate ships with [built-in modules](reference/modules.md) for common toolchains, and you can define your own rules for any other tool.
It can also fetch other Git repositories that your project builds against.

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
