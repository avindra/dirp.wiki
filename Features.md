## Usage

```
$ dir
```

Just run `dir`. You will be asked to select one of the bookmarked directories. 

After picking a directory, your shell is `cd` to it thereafter.

It's a fast way one might change their working directory to another of the common directories they might use.

Internally, `dir` uses [pushd](https://en.wikipedia.org/wiki/Pushd_and_popd), which means you can use `cd -` or `popd` to get back to the folder you were in before.

Hooks are implemented for both **Bash** and **Fish**.

On development: the code was designed to enable transitioning to other shells, as the core code (`bin/lib/dir`) handles the bulk of the functionality.

## Driller

`dir` now has a driller feature. Use it by passing a directory as the first argument to `dir`. For example, to get a dir picker using your current working directory, run `dir .` The switcher will locate all the shallow subdirectories in the specified folder and present it to you. 