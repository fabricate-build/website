---
icon: lucide/download
---

# Installation

## Requirements

To use Fabricate, you need [Ninja](https://ninja-build.org/) 1.9 or later on your `PATH`.

To build Fabricate itself, you need:

- a recent stable Rust toolchain,
- a C compiler,
- on Linux, `pkg-config` and the OpenSSL development headers.

## Install

```sh
cargo install --git https://github.com/fabricate-build/fabricate
```

Check that the `fabricate` command works:

```console
$ fabricate --version
fabricate 0.4.0
```

Next, follow the [quick start](quick-start.md).
You can also set up [shell completions](reference/commands.md#fabricate-support-completions) and [editor support](tasks.md#set-up-your-editor).
