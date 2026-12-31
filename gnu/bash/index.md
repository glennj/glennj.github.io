# Bash

* [bash man page](./bash.html)
* [bash reference manual](./bashref.html)

## Version

```sh
$ ~/bash/5.3/bin/bash --version
GNU bash, version 5.3.20(1)-release (aarch64-apple-darwin27.2.0)
Copyright (C) 2025 Free Software Foundation, Inc.
```

## Source

The bash source is available from [Chet Ramey's bash page](https://tiswww.case.edu/php/chet/bash/bashtop.html) (git or tarball).
Chet Ramey is the long-time bash maintainer.

For full instructions covering bash 4.0 through 5.3 on Linux and macOS (including compiler flags and official patches), see **[building bash versions](./building.md)**.

In short, to build a recent version from a source checkout and install the HTML docs:

```sh
git checkout $tag_or_commit
./configure --prefix=$HOME/bash/5.3
make && make install
make -C doc install-html
```

That installs the HTML pages to `$HOME/bash/5.3/share/doc/bash`.
