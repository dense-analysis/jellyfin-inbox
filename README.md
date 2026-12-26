# Jellyfin inbox

Move **finished, closed files** into `/content/inbox` while the service runs.
Imports start after one second of quiet and never replace existing files.
Keep a temporary extension like `.part` until writing finishes. The watcher
checks Linux `/proc` for writers but may miss other accounts' open files.

Create folders first, then move files into them. Moving a populated folder
only logs a warning. There are no inbox scans, even on startup. To retry a
missed file, move it out and back in.

Examples under `/content/video`

- `Back.To.The.Future.1985.2160p.4K.BluRay.x265.10bit.AAC5.1-[YTS.MX].mkv`
  → `movie/Back to the Future (1985).mkv`
- `Twin.Peaks.S01E07.Realization.Time.1080p.mkv`
  → `show/Twin Peaks/Season 01/Twin Peaks - S01E07 - Realization Time.mkv`
- `Berserk.S02.1080p/08.mkv`
  → `show/Berserk/Season 02/S02E08.mkv`

Explicit episode codes override folder hints. Episodes join matching series
with or without a year. Specials reuse `Season 00`, `Season 0` or `Specials`.
Match subtitles to videos, adding tags like `.en.forced.srt`.

## Libraries

The built-in defaults work offline. To customise them, edit
`/etc/jellyfin-inbox/libraries.conf` and restart the service. Keep both plain
defaults first. Folder names may contain spaces.

```text
Movies  movie
Shows   show
# Shows:anime        anime
# Movies:anime       anime_movie
# Shows:documentary  documentary
# Movies:documentary documentary_movie
# Movies:bollywood   Bollywood
```

Uncomment categories to enable [Wikidata] matching. Add each folder to
Jellyfin as [Movies] or [Shows]. To combine anime films and series, give
both rules the same folder and choose [Mixed]. Jellyfin recommends separate
libraries for better metadata. See the [example](libraries.conf.example).

Use a configured inbox folder such as `/content/inbox/movie/` to override
matching. Otherwise existing series take priority, followed by anime,
documentary and Bollywood rules. Bollywood approximates Hindi films from
India. If lookup fails or is ambiguous, episodes and season folders use the
Shows default and other recognised titles use Movies. With no category
rules, loose films need a year or quality marker.

Wikidata receives the title, type, optional year and public contact
(`WIKIDATA_CONTACT`, default `support@denseanalysis.org`). Requests run
one at a time, at least three seconds apart. The watcher remembers up to
2,048 decisions in memory, including fallbacks. Restart to clear them.

[Movies]: https://jellyfin.org/docs/general/server/media/movies/
[Shows]: https://jellyfin.org/docs/general/server/media/shows/
[Mixed]: https://jellyfin.org/docs/general/server/libraries/
[Wikidata]: https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service

## Install on Linux with systemd

Requires Bash 5, GNU coreutils and inotify-tools with `%0` support. Only
Wikidata rules need curl 7.84 or newer and trusted CA certificates. Give
`jellyfin:jellyfin` access to read and move files under both roots. The library
must support hard links. Imports across filesystems or with different
ownership require a private copy.

On Debian with Jellyfin installed, run from the repository. Skip directory
creation for existing folders.

```bash
sudo apt install inotify-tools shellcheck curl ca-certificates
sudo install -d -o jellyfin -g jellyfin /content/inbox /content/video
bash -n jellyfin-inbox && shellcheck jellyfin-inbox &&
  sudo install -Dm755 jellyfin-inbox /usr/local/bin/jellyfin-inbox
sudo install -Dm644 systemd/jellyfin-inbox.service \
  /etc/systemd/system/jellyfin-inbox.service
config=/etc/jellyfin-inbox/libraries.conf
sudo test -e "$config" || sudo install -Dm644 libraries.conf.example "$config"
settings=jellyfin-inbox.service.d/settings.conf
sudo test -e "/etc/systemd/system/$settings" ||
  sudo install -Dm644 "systemd/$settings" "/etc/systemd/system/$settings"
```

Edit `/etc/systemd/system/jellyfin-inbox.service.d/settings.conf` for custom
paths. Keep `RequiresMountsFor` in sync. To change ownership, set systemd’s
`User` and `Group` and matching `MEDIA_USER` and `MEDIA_GROUP` environment
variables. Root is refused.

```bash
sudo systemctl daemon-reload
sudo systemctl enable jellyfin-inbox.service
sudo systemctl restart jellyfin-inbox.service
journalctl -u jellyfin-inbox.service --since yesterday --full --no-pager
```

The journal records both paths for every move. If the inbox moves or
disappears, systemd restarts the watcher.

## Optional Jellyfin refresh

The watcher sends `POST /Library/Refresh` to scan all Jellyfin libraries for
new and updated files. It does not force metadata replacement. The journal
message `Requested Jellyfin library scan.` means Jellyfin accepted the request.
Check **Scan Media Library** in Jellyfin’s scheduled tasks for completion.

Set `JELLYFIN_API_KEY_FILE` to a private file containing the API key. The first
successful import starts a **30-second timer**. Further imports share that
scan without delaying it, even during slow lookups. Later imports start the
next window. Failures retry after 30 seconds, doubling up to 15 minutes.
Restarting clears pending scans.

Local HTTP uses `InternalHttpPort` from Jellyfin’s `network.xml` (normally in
`/etc/jellyfin`), falling back to 8096. `JELLYFIN_PORT` overrides it.

Public domain.
