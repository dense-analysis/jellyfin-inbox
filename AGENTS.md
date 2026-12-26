# Project rules

- Keep README.md small and exclusively for humans. Keep engineering
  instructions here.
- Keep one public-domain Bash executable, `jellyfin-inbox`. Its sole job is to
  run the inbox watcher under systemd. Keep installation, linting, test code
  and unit generation out of the executable.
- Maintain `systemd/jellyfin-inbox.service` and
  `systemd/jellyfin-inbox.service.d/settings.conf` as separate tracked files.
  Keep README installation commands in sync with both files.
- Python, Ruby, Perl and every other scripting language except Bash are
  strictly prohibited. Heredocs are completely banned, including during
  development. Use only Bash and standard GNU programs, plus inotifywait,
  Jellyfin commands and curl for optional Wikidata requests. Use ShellCheck
  for mandatory linting and systemd for service management.
- Always run `bash -n jellyfin-inbox && shellcheck jellyfin-inbox` after every
  script edit and before installation. Fix every ShellCheck finding and rerun
  until clean. Never suppress a diagnostic.
- Validate the staged service and drop-in with `systemd-analyze verify`.
- Only process file locations reported by inotifywait. Never poll or enumerate
  the inbox. Warn about folder moves without listing their contents. Exit for
  systemd to restart if the inbox itself moves, disappears or unmounts.
  Deduplicate each burst and wait for a full second of quiet.
- Coalesce Jellyfin refreshes in Bash. The first publication opens a fixed
  30-second window. Send one scan at its end even during a lookup or copy.
  Keep one pending request on failure and back off from 30 seconds to
  15 minutes. Skips and collisions must leave the deadline unchanged.
  Leave Jellyfin configuration untouched when refreshes are disabled.
- Never replace a destination or delete the source before successful
  publication. Preserve the ownership of other hard links. Log both absolute
  paths of every completed move on one journal line.
- Keep only `movie` (Movies) and `show` (Shows) as built-in defaults. Keep
  `libraries.conf.example` in sync. Parse library settings as data with Bash
  `read`. Never source or evaluate them. Test custom folders and invalid
  settings. Require a plain Movies and Shows fallback before adding category
  rules. Explicit destinations and existing shows take precedence.
- Query Wikidata only for enabled types. Use a descriptive User-Agent with a
  public contact, serial requests, at least three seconds between them and
  a shared cooldown respecting Retry-After. Cache decisions in memory.
  Never accept paths from the network. Missing, ambiguous and failed lookups
  must fall back to the locally inferred type.
- Keep the existing short and series-prefixed episode styles. Follow
  [Jellyfin show naming][shows] and [movie naming][movies]. Preserve titles,
  years and subtitle tags when stripping release metadata.

[shows]: https://jellyfin.org/docs/general/server/media/shows/
[movies]: https://jellyfin.org/docs/general/server/media/movies/

## Verify with Jellyfin

1. Use temporary `INBOX` and `VIDEO` roots. On a disposable local Jellyfin
   server, add `$VIDEO/movie` and `$VIDEO/show` as Movies and Shows. Disable
   real-time monitoring so only the watcher triggers the test scan.
2. Set `MEDIA_USER` and `MEDIA_GROUP` to the non-root test account. Set
   `JELLYFIN_CONFIG_DIR` and `JELLYFIN_API_KEY_FILE`, leaving `JELLYFIN_PORT`
   unset. Put one file in the inbox before starting `./jellyfin-inbox`
   without arguments.
3. Move short clips generated with Jellyfin's FFmpeg and matching subtitles
   in several bursts. Cover the README examples, an existing season and a
   duplicate. After each second of quiet, check logged paths, contents and
   ownership. The backlog and duplicate must stay put.
4. Expect one scan 30 seconds after the first import. Compare
   `GET /Items?Recursive=true&IncludeItemTypes=Movie,Episode&Fields=Path`
   with the moved videos. Check episode numbers and subtitles, then stream
   and decode a clip through Jellyfin.

Repeat with split and shared anime folders, documentary films and series,
and a Hindi film from India. Test a queue lasting over 30 seconds and verify
the first scan during imports and a final scan for later files. Simulate
empty results, ambiguous titles, timeouts and HTTP 429 with a Bash curl
stub. Check default folders, spacing between calls and cache hits without
deliberately triggering public rate limits.

Also test recovery. Hold a writable descriptor open across a move with `VIDEO`
on another filesystem. Append more bytes after the quiet period and close it.
Verify the full file arrived only after close. Check that replacing the inbox
causes a restart and that a failed refresh retries after at least 30 seconds
without another file.

## Style

- Limit every line in all `.md` files to 80 characters, including links and
  code blocks.
- Use descriptive names, keep variables local, and explain unusual Bash
  syntax, naming rules and safety decisions with comments and examples.
- Never use `[[ ... ]] ||`. Use explicit `if` blocks for conditional actions,
  including `return` and `continue`. Keep the action on its own indented line.
  Combine tests inside `[[ ... ]]` when possible.
- Put a blank line immediately before `if`, `for`, `while`, `until`, `select`
  and standalone `return` unless they start a new indentation level.
- Put a blank line immediately after `fi` and `done` unless the next line drops
  to a lower indentation level. Never put a blank line before `elif`. Keep
  branch-specific comments inside the branch.
- Check these rules across the whole script after edits. ShellCheck does
  not enforce them.
