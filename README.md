```markdown
# ytpb - YouTube PlayBack
*A minimal Linux yt-dlp wrapper to synchronize the audio of your YouTube playlists for offline play. For use only with free content.*

YouTube PlayBack is a minimal, daemon-free synchronization client for YouTube playlists.
Useful if you want your personal playlists on disk.
A compact bash wrapper around `yt-dlp`; all configuration lives in plain text files
and explicit CLI flags (no configuration through environment variables).


- You retain total control over all `yt-dlp` parameters.
- Incremental (one `--download-archive` per playlist): never re-downloads archived items.
- Videos removed from YouTube **stay** on your disk.
- One folder per playlist, named after the playlist + its immutable ID.
- Audio only: the original Opus/AAC stream is extracted, no re-encoding.
- Sync-client friendly: non-hidden state directory (_ytpb) and external lock files so Nextcloud/Syncthing sync cleanly.
- Run it on demand, from `cron`, or from a `systemd` timer.

## Requirements
- **Core (`ytpb`):** Linux with `bash` >= 4.2 and the `yt-dlp` binary passed via `-b`. Standard utilities (`flock`, `sha1sum`, `wc`) are used by the script, which reports an error if any is missing.
- **Audio extraction & tags (`yt-dlp.conf`):** `ffmpeg` and `ffprobe` (plus `mutagen` when embedding cover art in formats such as `.opus`; bundled in `yt-dlp_linux`, otherwise provided via Python packages).
- **JavaScript runtime (optional):** [`deno`](https://deno.com), `node`, `bun`, or `quickjs` (add `--js-runtimes <runtime>` in `yt-dlp.conf` if not using `deno`). Not required for basic runs, as seen with direct stream extraction, but useful if YouTube requires JS challenge solving for specific formats or clients.

## Basic use: configure & one-shot on demand

```bash
# 1. Clone/download this repo, enter it, and fetch yt-dlp
cd ytpb
curl -fL [https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp_linux](https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp_linux) -o ./bin/yt-dlp
chmod +x ./bin/yt-dlp

# 2. Create local config and add playlists (<url> | <optional label>, # pauses/comments)
mkdir -p ./config
cp -n ./config.example/* ./config/
$EDITOR ./config/playlists.txt
# Copy a YouTube playlist URL (containing list=PL...) and add an optional label:
https://www.youtube.com/playlist?list=PLxxxxxxxxxxxx | My Chill Music

# 3. Run once on demand (-c config dir, -d destination, -b yt-dlp binary)
./bin/ytpb -c ./config -d ~/Music/ytpb -b ./bin/yt-dlp

```

Use `--list` to inspect active playlists (`./bin/ytpb -c ./config --list`) or `--dry-run` to simulate a run without downloading.

## Advanced use: local user install & automation

### 1. Local user install (`~/.local/bin` & `~/.config/ytpb`)

```bash
install -Dm755 ./bin/ytpb ~/.local/bin/ytpb
install -Dm755 ./bin/yt-dlp ~/.local/bin/yt-dlp
mkdir -p ~/.config/ytpb
cp -n ./config.example/* ~/.config/ytpb/

```

Always keep the **same `-d` destination**: download archives live in `<dest>/_ytpb/archive/`, so changing `-d` starts from an empty archive.

### 2. Schedule with systemd (user)

Catches up on runs missed while powered off (`Persistent=true`) and logs to `journald`.

```bash
mkdir -p ~/.config/systemd/user
cp -n ./scripts/ytpb.{service,timer} ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now ytpb.timer
loginctl enable-linger "$USER"    # headless server/NAS: run user timers without an active login

```

Adjust `-c`, `-d`, and `-b` in `ExecStart` inside `ytpb.service` if your paths differ. Run manually at any time with `systemctl --user start ytpb.service`.

### 3. Schedule with cron

Use absolute paths (`~` and `$HOME` are not expanded in `PATH=` by cron):

```cron
PATH=/home/YOUR_USER/.local/bin:/usr/local/bin:/usr/bin:/bin

30 3 * * * /home/YOUR_USER/.local/bin/yt-dlp -U >> /home/YOUR_USER/.local/state/ytpb.log 2>&1; nice -n 19 ionice -c 3 /home/YOUR_USER/.local/bin/ytpb -c /home/YOUR_USER/.config/ytpb -d /home/YOUR_USER/Music/ytpb -b /home/YOUR_USER/.local/bin/yt-dlp >> /home/YOUR_USER/.local/state/ytpb.log 2>&1

```

(Create `~/.local/state` first if it does not exist.)

## Layout of the destination

```text
ytpb/                        (the -d directory)
├── _ytpb/                   state (archives) - NOT hidden: Nextcloud skips dotfiles
│   └── archive/<playlist_id>.txt
├── Playlist A [<playlist_id>]/
│   └── Video title [id].opus
└── Playlist B [<playlist_id>]/

```

Extra sidecar files (such as `.info.json`) only appear if enabled in `yt-dlp.conf`.
The run lock lives outside the destination tree (`$XDG_RUNTIME_DIR` or `/tmp`), so it is never synced.

## Config & multiple profiles

* `playlists.txt`: one entry per line as `<url> [| <label>]` (label optional, defaults to the URL); blank lines and lines starting with `#` or `;` are ignored (prefix a line with `#` to pause it).
* `yt-dlp.conf`: pure native `yt-dlp` options (`ytpb` does not parse it and passes `-d` as `-P` on the CLI, which wins over any `-P` in the file). Use typed paths like `-P "temp:~/.cache/ytpb/tmp"` inside `yt-dlp.conf` for temporary working files.
* **Multiple profiles:** duplicate the config directory (e.g. `~/.config/ytpb-other/`) and pass its `-c` and `-d` paths to `ytpb` with a dedicated timer or cron entry.

## Exit codes

`0` ok · `1` at least one playlist failed (`yt-dlp` returned something other than `0` or `1`) ·
`2` usage/config error · `3` finished with warnings: `yt-dlp` returned `1`.

Exit `3` covers deleted/private/blocked videos, **but also any other error `yt-dlp` reports as `1**` (network down, outdated `yt-dlp`, bot check...): `ytpb` does not tell them apart. If a run that should have downloaded something exits `3`, read the log. Items that are not in the archive are retried on the next run.

## Keeping yt-dlp fresh

YouTube changes often and old `yt-dlp` versions stop working. `ytpb` does not update `yt-dlp` itself; update it manually or via `ExecStartPre` / `cron`: 

```bash
yt-dlp -U

```

(On a distro-packaged or `pipx` install, use your package manager or `pipx upgrade yt-dlp` instead.)

```

```
