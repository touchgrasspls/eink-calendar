# E-ink Outlook calendar (CalSync → Waveshare e-ink)

Shows today's remaining meetings and the rest of the week from a Singapore Government Outlook
calendar, using GovTech **CalSync** (CalDAV) — the same login the CalSync phone app uses.

Hardware: Waveshare **e-Paper ESP32 Driver Board (Rev 3)** + Waveshare **7.5" V2** (800×480)
black-and-white panel — the parts inside a *Bus Aunty*. Inspired by
[awesomelionel/singapore-bus-timing-edisplay](https://github.com/awesomelionel/singapore-bus-timing-edisplay).

## How it works
- Every 5 minutes the display connects to Wi-Fi, logs into CalSync over HTTPS and downloads
  meetings from today to 7 days ahead. It redraws only when something visible changed.
- Left side: today's remaining meetings (the current one is shown white-on-black, marked NOW).
  Right side: the coming days.
- Your Wi-Fi and CalSync login are typed into the display's own setup page and stored only on the
  display. Nothing secret is in this repository.
- Press **BOOT** on the back (while it's running) to reopen the setup page.

## Building
GitHub Actions compiles everything (`.github/workflows/build.yml`) and publishes a one-click
installer page on GitHub Pages. To rebuild, open the **Actions** tab → *Build installer* → *Run workflow*.

## Settings on the setup page
| Field | What to enter |
|---|---|
| Wi-Fi | Your home Wi-Fi (2.4 GHz) or phone hotspot |
| CalSync server | Leave as `https://caldav.pixeltools.sg/` unless told otherwise |
| CalSync username | The random code shown in the CalSync app (e.g. `ab12cd34ef56gh78`) |
| CalSync password | Your CalSync password (not your main WOG password) |
| Hide meeting titles | Tick to show "Busy" instead of titles (e.g. on an office desk) |

## Going back to Bus Aunty
With the backup made before the first install:
```
python -m esptool --port COM6 write-flash 0 busaunty-backup.bin
```

## Known limits
- CalSync itself can take up to ~15 minutes to pick up calendar changes.
- Times are shown in Singapore time.
- If the server doesn't expand repeating meetings, some recurring meetings may be missing —
  compare with your phone after the first sync.
