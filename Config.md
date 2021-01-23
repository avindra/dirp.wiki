## Configuration

The config is expected at `~/.config/dir/list`.

Users can run `dir cfg` to edit the file after it's been created.

A sample with the intended usage/spec is available below:

```sh
# Downloads (disk)|/mnt/hdd300/Downloads  <-- comments are supported (MUST be 1st char in line)

PXE Server|/mnt/tr200/ISOS
Videos|/mnt/space/Videos

Games|/mnt/space/Games
shared memory|/dev/shm
temp|/tmp
```