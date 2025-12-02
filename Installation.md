Users will need to build `dirp` from source at this time. A software package is available for openSUSE (see _Compatibility_).

`dirp` depends primarily on the binary/package [`fzf`](https://github.com/junegunn/fzf), which must be installed beforehand if you are installing `dirp` from source (i.e., using `go build` or `go install`).

<!--

:warning:  Binding `fzf` directly is possible with a small patch. However, `dirp` respects the author intent to keep fzf a standalone program by declaring it to be a dependency rather than polymerizing it into the build.

-->

## Go

```go
go install github.com/avindra/dirp@latest
```

<!-- 

Fix 1: go get -u workaround via https://github.com/getgauge-contrib/gauge-go/issues/33#issuecomment-1148530688
Fix 2: https://stackoverflow.com/a/68809471
-->

## Setup

After installing the `dirp` binary, [setup your shell profile](https://github.com/avindra/dirp/wiki/Shell) with the relevant `dirp hook`, and [configure](https://github.com/avindra/dirp/wiki/Config) your bookmarks.

Upon reloading your shell, the `dir` function will now be defined and ready for use.

## Compatibility

### Linux

[`dirp`](https://software.opensuse.org/package/dirp) was created on and for Linux. There is a development repo where you can grab it right now:

 * [openSUSE Tumbleweed binaries](https://build.opensuse.org/projects/home:avindra/packages/dirp/repositories/openSUSE_Tumbleweed/binaries) for openSUSE Tumbleweed. 
    * Fedora 33 and other ports possible by reusing the [`.spec` file](https://build.opensuse.org/package/view_file/home:avindra/dirp/dirp.spec)

If you install via the package, you can skip manually configuring your shell with a relevant `dirp hook`.

### macOS

On macOS, `dirp` was tested using `go` to produce a binary and was determined to be compatible.

No homebrew package exists at this time.

### Windows

Support for Windows has been added through creation of a PowerShell hook (`dirp hook pwsh`).