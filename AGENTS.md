# Agent Notes

## Repo

This repo contains curated IPTV playlists (`iptv.m3u`, etc.).

## `iptv-master` source

The upstream/source collection lives at:

- `~/code/repository/iptv-master/`
- Stream lists: `~/code/repository/iptv-master/streams/*.m3u` (e.g. `us.m3u`, `us_local.m3u`, `us_pbs.m3u`, `us_stirr.m3u`, `us_vizio.m3u`, ...)

When adding channels, search there first (by name/tvg-id), then verify availability before adding to this repo.

## Checking streams with `iptv-checker`

`iptv-checker` validates M3U entries and writes results to an **output directory** (not a file).

Important: `-o` is a directory path. Passing a `.m3u` file path will fail with `ENOTDIR` (it tries to write `<output>/online.m3u`).

### Common workflow

```sh
# Check a playlist (timeout per request 10s, 10 concurrent)
mkdir -p /tmp/iptv-check
iptv-checker iptv.m3u -t 10000 -o /tmp/iptv-check -p 10

# Results:
#   /tmp/iptv-check/online.m3u
#   /tmp/iptv-check/failed.m3u

# Replace playlist with only online entries
cp /tmp/iptv-check/online.m3u iptv.m3u
```

### Useful options

```sh
iptv-checker --help
```

- `-t, --timeout <ms>`: per-request timeout (default 60000)
- `-p, --parallel <n>`: concurrent checks (default 8)
- `-o, --output <dir>`: output directory (required to control where results go)
- `-r, --retry <n>`: retries for failed requests
- `-a, --user-agent <string>`: custom User-Agent
- `-x, --proxy <url>`: HTTP proxy
- `-D, --debug`: debug mode

### Verifying candidates before adding

To test a subset (e.g. ABC/PBS candidates pulled from `iptv-master`), write a temp `.m3u` with the candidate entries and run `iptv-checker` on it, then append only the URLs that appear in `online.m3u`.

Note: `iptv-checker` confirms stream reachability, not current program/schedule content (e.g. it cannot confirm what is airing at 8pm).
