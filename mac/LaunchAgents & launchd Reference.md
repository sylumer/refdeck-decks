---
theme: default
version: 1.0
tags: [macos, launchd, launchagents, scheduling, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.collapse]
---

# LaunchAgents & launchd Reference

macOS's scheduler/supervisor for background jobs — run something at login, on an interval, on a calendar schedule, or keep it alive forever.

{callout type="note"}
A LaunchAgent runs as the logged-in user and can show UI. A LaunchDaemon runs as root (or a configured user) with no session and no UI access — use it for system-level background work, not for anything that needs to talk to the user.
{/callout}

## Where the plists live

| Location                                  | Runs as                  | Scope                    | Needs sudo to install |
| :---------------------------------------- | :----------------------- | :----------------------- | :-------------------- |
| `~/Library/LaunchAgents/`                 | Logged-in user           | This user only           | No                    |
| `/Library/LaunchAgents/`                  | Logged-in user           | All users on the Mac     | Yes                   |
| `/Library/LaunchDaemons/`                 | root (or `UserName` key) | System-wide, no session  | Yes                   |
| `/System/Library/Launch{Agents,Daemons}/` | —                        | Apple's own, don't touch | Yes (and don't)       |

File naming convention: match the `Label` exactly, e.g. `com.example.mytool.plist`.

## Core keys

| Key                     | Type                   | Purpose                                                                                   |
| :---------------------- | :--------------------- | :---------------------------------------------------------------------------------------- |
| `Label`                 | string                 | Unique reverse-DNS identifier; must match the filename (minus `.plist`)                   |
| `ProgramArguments`      | array of strings       | The executable path plus each argument, one per array element                             |
| `RunAtLoad`             | bool                   | Run once immediately when `launchctl load`ed (e.g. at login for a LaunchAgent)            |
| `StartInterval`         | integer                | Run every N seconds; a firing is skipped if the job is still running or the Mac is asleep |
| `StartCalendarInterval` | dict or array of dicts | Run at specific wall-clock times (cron-like)                                              |
| `KeepAlive`             | bool or dict           | Restart the job whenever it exits (or only under specific conditions)                     |
| `StandardOutPath`       | string                 | Redirect stdout to a file (otherwise it's discarded)                                      |
| `StandardErrorPath`     | string                 | Redirect stderr to a file                                                                 |
| `WorkingDirectory`      | string                 | Set the working directory before running                                                  |
| `EnvironmentVariables`  | dict                   | Extra environment variables for the job                                                   |
| `UserName`              | string                 | (LaunchDaemons only) run as a specific user instead of root                               |

{callout type="warning" title="StartInterval vs. cron"}
`StartInterval` is a plain timer, not a clock schedule. A firing that falls while the previous run is still going, or while the Mac is asleep, is skipped. For fixed wall-clock times, use `StartCalendarInterval`, which runs a job missed during sleep when the Mac wakes.
{/callout}

## `StartCalendarInterval` fields

Any field you omit matches every value (e.g. no `Weekday` means every day). All are integers.

| Field     | Range                          |
| :-------- | :----------------------------- |
| `Minute`  | 0–59                           |
| `Hour`    | 0–23                           |
| `Day`     | 1–31                           |
| `Weekday` | 0–7 (0 and 7 both mean Sunday) |
| `Month`   | 1–12                           |

```xml
<!-- Every day at 09:30 -->
<key>StartCalendarInterval</key>
<dict>
    <key>Hour</key><integer>9</integer>
    <key>Minute</key><integer>30</integer>
</dict>
```

Use an **array** of *dicts* for multiple schedules (e.g. weekdays at two different times each).

## `KeepAlive` conditions

Plain `<true/>` restarts on any exit, success or failure — usually not what you want for a one-shot script. A dict scopes it:

```xml
<key>KeepAlive</key>
<dict>
    <key>SuccessfulExit</key><false/>   <!-- only restart on non-zero exit -->
    <key>Crashed</key><true/>           <!-- also restart after a crash, e.g. a segfault -->
</dict>
```

## A complete example

{collapse label="Full example plist — runs a script daily at 09:30, logs stdout/stderr"}
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.dailybackup</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/backup.sh</string>
        <string>--quiet</string>
    </array>

    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>9</integer>
        <key>Minute</key>
        <integer>30</integer>
    </dict>

    <key>RunAtLoad</key>
    <false/>

    <key>StandardOutPath</key>
    <string>/tmp/com.example.dailybackup.out.log</string>

    <key>StandardErrorPath</key>
    <string>/tmp/com.example.dailybackup.err.log</string>
</dict>
</plist>
```
{/collapse}

{callout type="tip"}
Use absolute paths in `ProgramArguments`. launchd jobs don't inherit your shell's environment: an agent gets `HOME` and `USER`, but only a minimal `PATH` (`/usr/bin:/bin:/usr/sbin:/sbin`), and none of your shell customisations.
{/callout}

## `launchctl` basics (modern, `bootstrap`/`bootout` style)

```bash
# Load (start) a LaunchAgent for the current user
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.dailybackup.plist

# Unload (stop) it
launchctl bootout gui/$(id -u)/com.example.dailybackup

# List loaded jobs and check status/last exit code
launchctl list | grep com.example

# Print full details for one job (PID, last exit status, etc.)
launchctl print gui/$(id -u)/com.example.dailybackup

# Trigger a one-off run right now, without waiting for its schedule
launchctl kickstart gui/$(id -u)/com.example.dailybackup

# LaunchDaemons use the "system" domain instead of "gui/<uid>"
sudo launchctl bootstrap system /Library/LaunchDaemons/com.example.daemon.plist
```

{callout type="note"}
The older `launchctl load`/`launchctl unload` commands still work on current macOS but are deprecated in favour of `bootstrap`/`bootout` — `load -w` used to also flip the persisted `Disabled` state, which `bootstrap` doesn't touch at all.
{/callout}

## Debugging a job that won't run

- Check `launchctl list | grep <label>` — a non-zero "last exit status" column means it ran and failed, not that it never ran.
- Read the files named in `StandardOutPath`/`StandardErrorPath` — with neither key set, output is silently discarded.
- Validate the XML first: `plutil -lint ~/Library/LaunchAgents/com.example.plist`.
- Permissions: the plist itself should be owned by the user loading it, `644`, and not group/world-writable, or launchd may refuse to load it.
