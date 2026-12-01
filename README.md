# heavy-cmd

Run a heavy command — an install, a build, a test suite — once the machine has room. Every heavy-cmd on the machine, whichever agent, project or terminal starts it, joins one machine-wide queue, so a dozen agents running `npm ci` at once take turns instead of drowning the machine.

```sh
heavy-cmd -- npm run check
```

## Install

One binary, Linux and Windows on x86_64, installed once its SHA-256 matches the release's `SHA256SUMS`. It then updates itself (see [Updates](#updates)).

**Linux** (needs `curl` and `sha256sum`): installs `~/.local/bin/heavy-cmd` (`HEAVY_CMD_BIN_DIR` overrides the folder).

```sh
curl -fsSL https://raw.githubusercontent.com/Ploppy3/heavy-cmd/main/install.sh | sh
```

**Windows** (PowerShell): installs `%LOCALAPPDATA%\Programs\heavy-cmd\heavy-cmd.exe` (`HEAVY_CMD_INSTALL_DIR` overrides the folder) and puts that folder on your PATH.

```powershell
irm https://raw.githubusercontent.com/Ploppy3/heavy-cmd/main/install.ps1 | iex
```

## Usage

```
heavy-cmd
heavy-cmd -- <command>...
heavy-cmd logs
heavy-cmd update
```

Those are the only command lines it takes: anything else, and a bare `heavy-cmd` off a terminal, prints the usage, whose first line names the version, and exits `64`.

### `heavy-cmd`

On a terminal, the queue live: the commands running, the next ones in the order they start, and the last 10 runs, redrawn every second until Ctrl+C. A running command shows when it started, a next one when it was queued, a run when it ended.

```
heavy-cmd v0.5.0 · 1 running · cpu 72%/60%, last start 12s ago

running
  14:02:11  ~/workspace/api  npm run check  waited 12s  running 3m 4s

next
  14:04:03  ~/workspace/web  npm ci  waiting 1m 12s

history
  14:01:59  ~/workspace/api  cargo build  exit 0  waited 0s  ran 2m 40s
```

It uses the terminal's alternate screen, so the screen before comes back once it ends; a line too wide is cut, and what does not fit the terminal's height is left out.

### Running a command

It waits for its turn, then runs the command in the foreground: stdin, stdout and stderr are the command's, and heavy-cmd exits with the command's exit code. One argument is a shell line, run through `sh -c` (`heavy-cmd -- 'npm ci && npm test'`), or `cmd.exe /d /s /c` on Windows; several are the program and its arguments. On Windows a bare program name is looked up with `PATHEXT`, so `heavy-cmd -- npm ci` finds `npm.cmd`.

A command starts when:

- it is the oldest waiter on the machine (one FIFO queue);
- while another heavy command runs, the last start was at least 10 seconds ago, long enough for it to show in the CPU usage, and the whole machine's CPU usage over the last 10 seconds is under 60 %;
- with none running, it starts at once when that usage is unmeasured or under 60 %; a reading at 60 % or more falls back to the 10 seconds since the last start.

It checks every 2 seconds, and gives up with exit `75` when it could not start within 900 seconds.

A signal (`SIGINT`, `SIGTERM`, `SIGHUP`) while it waits stops the wait and ends heavy-cmd as that signal would end the command. Once the command runs, `SIGTERM` and `SIGHUP` are passed on to it, and a terminal's `SIGINT` reaches it through its process group. On Windows, Ctrl+C, Ctrl+Break or the console closing while it waits exit `130`, `149` or `129`; once the command runs, the console's events reach it directly, and it runs in a job object, so whatever ends heavy-cmd ends it too.

The queue and the record live in `heavy.db` (SQLite) in `${XDG_STATE_HOME:-~/.local/state}/heavy-cmd`, `%LOCALAPPDATA%\heavy-cmd` on Windows.

### `heavy-cmd logs`

Every run is recorded once it is over, and kept 30 days. `logs` lists the last 50, the last ended first: when it ended, where it ran, the command, and how it went.

```
14:02:11  ~/workspace/api  npm run check  exit 0  waited 12s  ran 3m 4s
13:58:40  ~/workspace/web  npm ci  gave up after 15m (75)
```

A command that never started is `gave up` (exit `75`) or `stopped while waiting` (`128 +` the signal). A run that cannot be recorded says so in one stderr line, and its exit stays the command's.

### Updates

A release's heavy-cmd updates itself. After a command ends, at most once an hour on the machine, it starts `heavy-cmd update` in the background, detached, its output in `update.log` beside `heavy.db`; the command's own output and exit are never touched, and a check that fails waits for the next hour.

`heavy-cmd update` does it at once: it reads the newest release from GitHub (the tag `releases/latest` redirects to, through the system's `curl`), and when it is newer than this one, downloads the binary and the release's `SHA256SUMS`. The new binary takes the place of the one that runs only once its SHA-256 is the one `SHA256SUMS` names and, run, it names that release; anything else leaves the binary as it was and exits `1`. It never moves to an older release. A build of your own (`cargo build`) does not update itself: `heavy-cmd update` says so and exits `1`.

## Exit codes

| Exit | Meaning |
|------|---------|
| the command's | it ran: its own exit code, `128 + n` when signal `n` ended it; a shell line's unknown program is the shell's to report (`127` from `sh`, `9009` from `cmd.exe`) |
| `75` | it could not start within 900 s (sysexits' `EX_TEMPFAIL`); the command never ran |
| `127` | the program could not be started (not found, not executable) |
| `64` | a command line other than `heavy-cmd`, `heavy-cmd -- <command>...`, `logs` or `update`, or `heavy-cmd` off a terminal (sysexits' `EX_USAGE`) |
| `1` | another failure of heavy-cmd's own, such as a `heavy.db` it cannot open or an update that failed |

## Output

- **The waiting line.** When a command cannot start on its first try, heavy-cmd writes one line on stderr, once, containing `every heavy slot is busy`:
  ```
  heavy-cmd: every heavy slot is busy: 1 running · cpu 72%/60%, last start 3s ago; waiting up to 900s
  ```
  Match the phrase, not the rest of the line.
- **Exit 75** means the command never ran, with one stderr line, `heavy-cmd: no heavy command could start in 900s`.
- **Nesting.** The command runs with `HEAVY_CMD_ID` set to its id in the queue. A heavy-cmd started with `HEAVY_CMD_ID` set runs its command at once, since waiting for its own parent would never end.
- Its own messages on stderr start with `heavy-cmd: `.

## Development

Rust, built and tested in a Docker toolchain so nothing but Docker is needed: `scripts/check` runs the format, clippy and every suite for Linux and for Windows (under Wine). See [AGENTS.md](AGENTS.md).

## License

MIT, see [LICENSE](LICENSE).
