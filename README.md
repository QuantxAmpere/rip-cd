# rip-cd

Copies an audio CD to FLAC files, one folder per CD:

```
Album [FLAC]/
  01 - Artist - Title.flac
  02 - Artist - Title.flac
```

Insert a CD, run `rip-cd` in the folder where the music should go, wait until
the tray opens, repeat.

To copy only some songs, look up their numbers with `rip-cd --info` and list them:

```
rip-cd --fast 3-5,8
```

If the folder of that CD already exists, listed songs are added to it.

| Option | |
|---|---|
| `-i`, `--info` | only show the songs, total length and estimated copying time |
| `-n`, `--name NAME` | folder name to use (default: album title of the CD) |
| `-f`, `--fast` | faster, with less checking for read errors |
| `--no-eject` | leave the CD in the drive when finished |
| `-d`, `--device DEV` | CD drive (default: `/dev/sr0`) |

Titles come from the CD itself (CD-TEXT) or, if it has none, from
[MusicBrainz](https://musicbrainz.org). A failed or cancelled copy is removed.

Needs `cyanrip`, `cd-info` (libcdio), `metaflac` (flac), `jq`, `curl`, and
`column`, `eject` and `flock` (util-linux). Missing programs are fetched through
`nix shell` if Nix is available. Linux only.
