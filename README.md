# Hypr Wellbeing

A "Digital Wellbeing"-style app-usage tracker and daily limiter for
[Hyprland](https://hyprland.org) — Arch, Omarchy, or any other Hyprland setup.
Pure Python 3, standard library only: no pip installs, no GUI toolkit, and
nothing ever leaves your machine.

## Features

- **Event-driven tracking** — the daemon blocks on Hyprland's IPC event socket
  (`.socket2.sock`) and wakes only when you switch windows (plus a 15-second
  limit check), so it sits at ~0% CPU and a few MB of RAM. If the socket is
  unavailable it falls back to polling `hyprctl`.
- **Per-app daily limits** — get a notification as you approach a limit; when
  you hit it, a critical notification fires and the app's windows are closed.
- **Reports** — a terminal bar chart for today or the last N days, an HTML
  report for the browser, and a live full-screen terminal dashboard (last
  7 days as bars, today as an ASCII pie chart, updating every second).
- **Local-only data** — usage history lives in a local SQLite database under
  `~/.local/share/hypr-wellbeing/`; configuration under
  `~/.config/hypr-wellbeing/`.

### Why it's light

- No polling loop and no third-party packages — just `sqlite3`, `curses`, and
  `socket` from the standard library.
- SQLite runs in WAL mode with `synchronous=NORMAL`; writes happen only on an
  actual window switch.
- The systemd unit runs it at `Nice=19` with idle I/O priority and a hard
  `MemoryMax=80M` ceiling (in practice it uses far less — check with
  `systemctl --user status hypr-wellbeing.service`).

## Requirements

- Hyprland (with `hyprctl`)
- Python 3
- systemd (optional — see the Hyprland-config alternative below)
- A notification daemon, if you want limit warnings

## Install

```bash
git clone https://github.com/jhacklabs/hypr_wellbeing.git
cd hypr_wellbeing
chmod +x install.sh
./install.sh
```

This copies the script to `~/.local/bin/hypr_wellbeing.py`, installs a systemd
**user** service, and starts the tracking daemon in the background. Make sure
`~/.local/bin` is on your `PATH` (Omarchy's default shell config already has
it).

Prefer starting it from your Hyprland config instead of systemd? Add this to
`~/.config/hypr/hyprland.conf` and skip/remove the systemd service so it
doesn't run twice:

```ini
exec-once = ~/.local/bin/hypr_wellbeing.py track
```

## Usage

```bash
# What's focused right now, and today's total for it
hypr_wellbeing.py status

# Live full-screen dashboard: last 7 days as bars + today as a pie chart
hypr_wellbeing.py dashboard        # press q to quit

# Today's usage as a plain terminal bar chart (good for scripts)
hypr_wellbeing.py report
hypr_wellbeing.py report --days 7  # last 7 days

# HTML report you can open in a browser
hypr_wellbeing.py html -o ~/wellbeing.html

# Daily limits — durations accept 1800 / 45m / 2h / 1h30m
hypr_wellbeing.py limits set discord 1h
hypr_wellbeing.py limits set steam 2h30m
hypr_wellbeing.py limits show
hypr_wellbeing.py limits unset discord
```

### Finding the right app name

Limits are keyed by Hyprland's window `class`, not the friendly app name.
Focus the app and run:

```bash
hyprctl activewindow -j | grep class
```

Use that value (e.g. `discord`, `steam`, `firefox`, `code`) with `limits set`.

## Project structure

```text
hypr_wellbeing.py        # The whole app: daemon, reports, dashboard, limits
hypr-wellbeing.service   # systemd user unit (low priority, memory-capped)
install.sh               # Copies the script + unit into place and starts it
```

## Limitations

- The dashboard needs a terminal of at least 90×20; it tells you to resize if
  yours is smaller.
- Enforcement closes windows via `hyprctl dispatch closewindow` — it is a
  nudge/friction tool, not a lock. A determined user can reopen the app right
  away.
- No idle detection yet: time with an app focused while you're away still
  counts. Piping in `hypridle`/`swayidle` state is a natural future addition.

## Uninstall

```bash
systemctl --user disable --now hypr-wellbeing.service
rm ~/.config/systemd/user/hypr-wellbeing.service
rm ~/.local/bin/hypr_wellbeing.py
# Optional — also deletes your usage history and limits:
rm -rf ~/.local/share/hypr-wellbeing ~/.config/hypr-wellbeing
```

## Contributing

Issues and pull requests are welcome. Please keep the zero-dependency,
stdlib-only design intact — that's the point of the project.

## خلاصه فارسی

ابزاری سبک برای ردیابی میزان استفاده از برنامه‌ها و تعیین سقف روزانه برای
هر برنامه در Hyprland؛ کاملاً با پایتون و بدون هیچ وابستگی خارجی. داده‌ها فقط
روی سیستم خودتان و در یک پایگاه داده SQLite محلی ذخیره می‌شوند. نصب با
`./install.sh` انجام می‌شود و گزارش‌ها از طریق ترمینال، داشبورد زنده یا فایل
HTML در دسترس‌اند.

## License

[GNU General Public License v2.0](LICENSE)
