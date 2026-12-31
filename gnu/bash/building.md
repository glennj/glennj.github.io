# Installed bash versions

Each directory is an install prefix, so the binary is `~/bash/<version>/bin/bash`.

| Version | Patch | Commit     | Commit date | Special build instructions              |
|---------|-------|------------|-------------|-----------------------------------------|
| 4.0     | 44    | `89a92869` | 2011-11-21  | [Set `CC`](#macos-bash-40-to-44-and-50), [apply patches](#applying-official-patches-40-to-43) |
| 4.1     | 17    | `30d188c2` | 2011-11-21  | [Set `CC`](#macos-bash-40-to-44-and-50), [add missing files](#bash-41-missing-files), [apply patches](#applying-official-patches-40-to-43) |
| 4.2     | 53    | `f281b8f4` | 2013-03-07  | [Set `CC`](#macos-bash-40-to-44-and-50), [apply patches](#applying-official-patches-40-to-43) |
| 4.3     | 48    | `30a978b7` | 2016-06-20  | [Set `CC`](#macos-bash-40-to-44-and-50), [apply patches](#applying-official-patches-40-to-43) |
| 4.4     | 19    | `b0776d8c` | 2018-02-06  | [Set `CC`](#macos-bash-40-to-44-and-50)       |
| 5.0     | 18    | `36f2c406` | 2020-07-10  | [Set `CC`](#macos-bash-40-to-44-and-50)       |
| 5.1     | 16    | `9439ce09` | 2022-01-04  | None                                    |
| 5.2     | 37    | `c5c97b37` | 2024-09-23  | None                                    |
| 5.3     | 20    | `9c465866` | 2026-09-15  | None                                    |

The patch numbers come from each installed binary.
The git history stops at 4.3 patch 46 (`30a978b7`), so patches 47 and 48 are [applied by hand](#applying-official-patches-40-to-43).
Likewise, it stops at 4.2 patch 45 (`f281b8f4`), so patches 46 to 53 are applied by hand.
For 4.0, git stops at `patchlevel 38` (`89a92869`), so patches 39 to 44 are applied by hand.
The commits are the `Bash-X.Y patch N` commits with those numbers in `~/src/bash` (4.1 says `patchlevel 11`, and patches 12 to 17 are applied by hand).

## Building a version

On Debian or Ubuntu, install the build tools first.

```sh
sudo apt install build-essential autoconf texinfo
```

On macOS, install the Xcode Command Line Tools, which provide `git`, `make` and the compiler (`gcc` is Apple clang).

```sh
xcode-select --install
```

If you don't have a checkout yet, clone the repo first.

```sh
git clone https://git.savannah.gnu.org/git/bash.git ~/src/bash
```

Then build from the bash source checkout.

```sh
cd ~/src/bash
make clean
git reset --hard       # discards local changes

# use a tag
git tag -l
# or a commit, e.g. to find the latest patch release for 5.3
git log --grep 'Bash-5.3 patch '

git checkout $tag_or_commit   # if untracked files block this, e.g. doc/bash.info, remove them

./configure --prefix=$HOME/bash/X.Y
make && make install

# clean up afterward
make clean && git reset --hard && git checkout master
```

`configure` overwrites some tracked files, such as `support/bashbug.sh`.
Do not restore them until after `make install`, or the installed `bashbug` script is left with unfilled placeholders.

## macOS: bash 4.0 to 4.4, and 5.0

Verified 2026-12-27 on arm64 with Apple clang 21, including `make install`.

**Symptom:** `configure` succeeds, then `make` fails with errors such as:

- `parse.y`: call to undeclared function `count_all_jobs` (4.4)
- `siglist.c`: redefinition of `sys_siglist`
- `snprintf.c` / `_string.h`: expected parameter declarator, expected `)`

**Cause:** the test programs run by `configure` are old-style C that clang rejects, so it wrongly concludes that features are missing.

**Fix:** set the flags in `CC`, so that the `configure` tests use them too.

```sh
CC='gcc -std=gnu89 -Wno-implicit-function-declaration' ./configure --prefix=$HOME/bash/4.4  # or 4.0 to 4.3, or 5.0
make && make install
```

If `configure` has already run in the checkout, discard its results first.
`distclean` also deletes tracked files (`y.tab.c`, docs, ...), so restore them.
Note that `git restore .` also discards any local edits.

```sh
make distclean && git restore .
```

## Applying official patches (4.0 to 4.3)

Check out the commit, then apply the official patches before running `configure`.
If you need to run `make distclean && git restore .`, do that first, because it removes the patches.

For 4.0, check out `89a92869`.
Patches 39 to 44 include the Shellshock fixes.

```sh
for n in 039 040 041 042 043 044; do
    curl -fsS https://ftp.gnu.org/gnu/bash/bash-4.0-patches/bash40-$n | patch -p0
done
sleep 1; touch parse.y   # so that make regenerates y.tab.c
```

For 4.1, check out `30d188c2` and [add the missing files](#bash-41-missing-files).
Patches 12 to 17 include the Shellshock fixes.

```sh
for n in 012 013 014 015 016 017; do
    curl -fsS https://ftp.gnu.org/gnu/bash/bash-4.1-patches/bash41-$n | patch -p0
done
sleep 1; touch parse.y   # so that make regenerates y.tab.c
```

For 4.2, check out `f281b8f4`.
Patches 48 to 53 include the Shellshock fixes.

```sh
for n in 046 047 048 049 050 051 052 053; do
    curl -fsS https://ftp.gnu.org/gnu/bash/bash-4.2-patches/bash42-$n | patch -p0
done
sleep 1; touch parse.y   # so that make regenerates y.tab.c
```

Without the `touch`, `make` can miss that `parse.y` changed, and linking fails on `parser_remaining_input`.

For 4.3, check out `30a978b7`.

```sh
for n in 047 048; do
    curl -fsS https://ftp.gnu.org/gnu/bash/bash-4.3-patches/bash43-$n | patch -p0
done
```

After `make install`, run `git restore .` to remove the patches from the checkout.

## bash 4.1: missing files

Commit `30d188c2` lacks some source files, so `make` stops with `No rule to make target`.
Copy them from the 4.1 import commit `5171e6eb` before running `make`.

```bash
files=(
    include/posixselect.h
    lib/readline/posixselect.h
    lib/sh/fnxform.c
    lib/sh/mbscasecmp.c
    lib/sh/mbschr.c
    lib/sh/strcasestr.c
)
for f in "${files[@]}"; do
    git show "5171e6eb:$f" > "$f"
done
```

After `make install`, remove them with `rm "${files[@]}"`.
