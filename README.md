<p align="center">
  <b>English</b> · <a href="README.ja.md">日本語</a>
</p>

# gh-yard

> [!WARNING]
> **gh-yard is no longer maintained and this repository is archived.** The last release continues to work, but it will receive no further updates.
>
> Its successor is **[kura](https://github.com/22mb/kura)**, a standalone binary with the same commands that no longer depends on `gh`. To migrate:
>
> ```sh
> brew install 22mb/tap/kura
> gh extension remove yard
> git config --global --rename-section yard kura
> ```
>
> Then replace `gh yard` with `kura` in your shell functions and aliases, and rename the `YARD_ROOT` environment variable to `KURA_ROOT` if set (the default root moved from `~/yard` to `~/kura`).
>
> As a behavior difference, `kura get` runs plain `git clone` over HTTPS for every host—so GitHub users should run `gh auth setup-git` once—and forks no longer get an `upstream` remote automatically.

A gh extension that picks a repository with fuzzy search and prints its path to stdout. It folds the ghq + fzf workflow into a single binary.

## Installation

```
gh extension install 22mb/gh-yard
```

Requires only [gh](https://cli.github.com/) and git. Supported platforms: macOS / Linux (amd64 / arm64). A prebuilt binary is installed — no Rust toolchain needed.

## Usage

| Command | What it does |
|---|---|
| `gh yard [-q <query>]` | Open the selector and print the chosen repository's absolute path. With `-q` / `--query` the selector starts filtered, and if exactly one repository matches, its path is printed without opening the selector |
| `gh yard list [-p]` | Print repositories, one per line. `-p` / `--full-path` for absolute paths |
| `gh yard get <spec>` | Clone and print the path |
| `gh yard create <spec>` | Create a local repository (`git init`) and print the path |
| `gh yard root` | Print the root directory |

`<spec>` takes three forms: `owner/repo` (host defaults to github.com), `host/owner/repo`, or a URL (`https://` / `ssh://` / `git@host:owner/repo`). Deep hierarchies such as GitLab subgroups work as-is.

gh-yard does not cd or launch an editor. It prints a path; you wire it up yourself.

```fish
# fish
function d
    set -l d (gh yard -q "$argv"); and cd $d
end
function c
    set -l d (gh yard -q "$argv"); and code $d
end
abbr gg 'gh yard get'
```

```zsh
# zsh / bash
d() { local d; d=$(gh yard -q "$*") && cd "$d"; }
c() { local d; d=$(gh yard -q "$*") && code "$d"; }
```

`d` alone opens the selector. `d zod` jumps straight to the only repository matching `zod`, or opens the selector filtered to `zod` when there are several.

Capturing into a variable first keeps an abort from doing anything. Writing `cd (gh yard)` directly would run a bare `cd` on abort — the output is empty — and drop you in your home directory.

## Selector keys

| Key | Action |
|---|---|
| `Enter` | Accept |
| `Esc` / `Ctrl-C` | Abort |
| `↑↓` / `Ctrl-P` / `Ctrl-N` / `Ctrl-K` / `Ctrl-J` | Move through candidates |
| `←→` / `Ctrl-B` / `Ctrl-F` | Move the input cursor |
| `Ctrl-A` / `Ctrl-E` | Start / end of line |
| `Backspace` | Delete the char before the cursor |
| `Del` / `Ctrl-D` | Delete the char at the cursor |
| `Ctrl-U` | Delete everything before the cursor |
| `Ctrl-W` | Delete the word before the cursor |

## Root directory

Resolved in the order `YARD_ROOT` → `git config yard.root` → `~/yard`. The layout is `root/host/owner/repo`.

To keep using an existing ghq tree, just point the root at it:

```
git config --global yard.root ~/ghq
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Selector aborted, or nothing found |
| 2 | Error |

## Development

CI runs these checks on every pull request; run them before pushing:

```
cargo clippy --all-targets -- -D warnings
cargo fmt --check
cargo test
```

To use a local build as the gh extension, link the release binary into the repository root and install from there:

```
cargo build --release
ln -s target/release/gh-yard gh-yard
gh extension install .
```

After that, `cargo build --release` alone picks up changes: the link keeps pointing at the freshly built binary.

## Acknowledgements

gh-yard follows the workflow that [ghq](https://github.com/x-motemen/ghq) and [fzf](https://github.com/junegunn/fzf) established: keep repositories in one fixed layout and pick one by fuzzy search. Thank you to both projects for years of daily use.
