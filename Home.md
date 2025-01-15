## dirp

## Description

`dirp` is a ⚡ fast _directory picker_ for the command line (i.e., [Unix](https://dra.vin/vidya/comp/unix.html) shells).

Under the hood, it calls upon [fzf](https://github.com/junegunn/fzf) and [find](https://www.gnu.org/software/findutils/) to get the job done.

> **Warning**: after installing dirp, it may become one of your most frequently used commands.  Coming soon: GIF demo.


## Requirements

After installing `fzf`, you will just need `find` for the driller feature. This tool is generally included by [`findutils`](https://www.gnu.org/software/findutils/) in Linux distributions, as well as _MacOS_.


## Demo

Users who want to try dirp can try it in the Browser courtesy of [jslinux](https://bellard.org/jslinux/).

https://vfsync.org/vm.html?guest_url=https://vfsync.org/u/avindra/pub

:information_source:  Remember to use `dir` in your invocations (see "Features" for more detail).

Note: This demo machine starts up a BusyBox shell. The machine also contains a `zsh` shell with dirp hooked up in `.zshrc`. Other software may be available and will be loaded on demand (Bellard's 9P implementation will lazy load the needed files).

<!--

TODO: self host the vms

-->