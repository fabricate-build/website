---
icon: lucide/git-branch
---

# Dependency file

`fab-deps.toml` in the project directory lists the Git repositories that your build uses.
The file is optional.
Each table in it is one dependency, and the table name is the dependency name.

```toml
[greet]
type = "git"
url = "https://github.com/example/greet.git"
revision = "3f2a1c9e5b7d8f0a1b2c3d4e5f60718293a4b5c6"
```

| Key        | Type   | Required | Description                                        |
| ---------- | ------ | -------- | -------------------------------------------------- |
| `type`     | string | yes      | The kind of dependency. Only `"git"` is supported. |
| `url`      | string | yes      | The repository URL to clone.                       |
| `revision` | string | yes      | The commit hash, tag, or branch to check out.      |

In `fab.lua`, [`fab.dependency("greet")`](config.md#fabdependency) returns a path object for the root of the repository.

## Where dependencies are stored

`fabricate setup` clones each dependency into `deps/<name>` in the build directory and checks out `revision`.
When you change `revision`, the next setup fetches the repository and checks out the new revision.
Each build directory has its own copy.

## Choosing a revision

- A commit hash or a tag pins the dependency.
  Setup only fetches the repository again when you change `revision`.
- A branch name follows the branch.
  Every setup fetches the repository and checks out the newest commit on the branch.

For reproducible builds, use a commit hash or a tag.

## Fetching ahead of time

`fabricate fetch` clones the dependencies into `fab-deps/<name>` in the project directory instead.
`fabricate setup` uses a dependency from `fab-deps/` if it is checked out at `revision`.
Otherwise, setup ignores that copy and fetches into the build directory as usual, without a message.
For a branch, setup uses the copy in `fab-deps/` as of the last `fabricate fetch`, without fetching.

Use `fab-deps/` to:

- share one copy of each dependency between several build directories,
- fetch once, then set up and build without network access,
- edit a dependency's code while you build your project against it.

After you change a `revision`, run `fabricate fetch` again, or setup goes back to fetching into the build directory.

!!! warning "Fetch overwrites local edits"

    When `fabricate fetch` updates a dependency in `fab-deps/`, it discards uncommitted changes to the files tracked in that repository.
    A dependency on a branch is updated on every `fabricate fetch`, even when the branch has not moved.
