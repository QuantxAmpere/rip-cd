# rip-cd

Copies an audio CD to FLAC files, one folder per CD:

```
Album [FLAC]/
  01 - Artist - Title.flac
  02 - Artist - Title.flac
```

`rip-cd` alone only shows what is on the CD and how long copying would take. To
copy it, run `rip-cd --fast` in the folder where the music should go, wait until
the tray opens, repeat with the next CD. Use `--slow` if a CD is scratched.

To copy only some songs, look up their numbers with `rip-cd` and list them:

```
rip-cd --fast 3-5,8
```

If the folder of that CD already exists, listed songs are added to it.

| Option | |
|---|---|
| `-f`, `--fast` | copy the CD as fast as the drive can, without checking for read errors |
| `-s`, `--slow` | copy the CD carefully, for scratched CDs |
| `-i`, `--info` | only show the information, copy nothing (default) |
| `-n`, `--name NAME` | folder name to use (default: album title of the CD), also added to the end of every file name |
| `--no-eject` | leave the CD in the drive when finished |
| `-d`, `--device DEV` | CD drive (default: `/dev/sr0`) |

Titles come from [MusicBrainz](https://musicbrainz.org) or, if the CD is not
listed there, from the CD itself (CD-TEXT). A failed or cancelled copy is removed.

Needs `cdparanoia` (`--fast`), `cyanrip` (`--slow`), `cd-info` (libcdio), `metaflac` (flac), `jq`, `curl`, and
`column`, `eject` and `flock` (util-linux). Missing programs are fetched through
`nix shell` if Nix is available. Linux only.
