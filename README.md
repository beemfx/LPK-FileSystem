# LPK-FileSystem

A file system for video games. It mounts folders and LPK archives into one
virtual directory tree, so a game can open a file without caring where it is
stored.

The code keeps its original names: the header is `fs_sys2.h`, and functions
start with `FS_` or `LF_`.

## History

| Name | Where it was used | Notes |
| --- | --- | --- |
| Legacy File System 2.0 (`lf_sys2`) | Legacy engine | Separate ANSI and wide-character functions. Writes LPK version 1.02. |
| `fs_sys2` (2016) | Emergence Engine | Renamed from `lf_` to `fs_`. LPK version 1.03. |
| `fs_sys2` (current) | [EGEngine](https://github.com/beemfx/EGEngine) | Wide-character functions only. LPK version 1.03. |

Each of these is a commit in this repository, so the changes between them can be
compared.

The 1.03 code does not open 1.02 archives.

## Which copy is current

Changes are made first in
[EGEngine-lib3p](https://github.com/beemfx/EGEngine-lib3p/tree/main/fs_sys2),
which the engine builds from, and then copied here.

## Using it

There is no project file. Add the source files to your own project.

It is written for Windows and needs [zlib](https://zlib.net/).

## License

MIT. See [LICENSE](LICENSE).
