---
theme: default
version: 1.0
tags: [timezones, tz-database, dates, reference]
plugins: [com.thoughtasylum.callout]
---

# IANA Time Zone Reference

The `Area/Location` naming convention used by the IANA/Olson tz database (`tzdata`). It underpins timezone handling in almost every programming and scripting language.

## Naming convention

`Area/Location`, occasionally `Area/Region/Location` — e.g. `America/Argentina/Buenos_Aires`.

| Part        | Meaning                                                                                                                                                                                   |
| :---------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Area`      | Continent or ocean: `Africa`, `America`, `Antarctica`, `Arctic`, `Asia`, `Atlantic`, `Australia`, `Europe`, `Indian`, `Pacific`                                                           |
| `Location`  | Usually the largest city in the zone, chosen for stability rather than fame — cities are less likely to change countries or names than a hand-picked "representative" label would suggest |
| `Etc/GMT±N` | Fixed offsets with **inverted sign** (see gotcha below), no DST, mostly for legacy compatibility                                                                                          |

{callout type="warning" title="Etc/GMT signs are backwards"}
`Etc/GMT+5` is 5 hours BEHIND UTC (UTC-5), not ahead. The tz database inherited POSIX's sign convention here, which is the opposite of the everyday "+ means east/ahead" reading. Avoid `Etc/GMT±N` unless you specifically need a fixed offset with no DST — prefer a real `Area/Location` zone for anything user-facing.
{/callout}

Zone names are stable identifiers, not descriptions of the current offset — `Europe/London` is `Europe/London` in both January (UTC+0) and July (UTC+1); the zone encodes the *rules*, not a single offset.

## Example zones and their (current, non-DST) standard offset

| Zone                               | Standard UTC offset | Observes DST? |
|:-----------------------------------|:--------------------|:--------------|
| `Pacific/Honolulu`                 | UTC−10              | No            |
| `America/Anchorage`                | UTC−9               | Yes           |
| `America/Los_Angeles`              | UTC−8               | Yes           |
| `America/Denver`                   | UTC−7               | Yes           |
| `America/Chicago`                  | UTC−6               | Yes           |
| `America/New_York`                 | UTC−5               | Yes           |
| `America/Argentina/Buenos_Aires`   | UTC−3               | No            |
| `Atlantic/Azores`                  | UTC−1               | Yes           |
| `Europe/London`                    | UTC+0               | Yes           |
| `Europe/Paris` / `Europe/Berlin`   | UTC+1               | Yes           |
| `Europe/Athens` / `Africa/Cairo`   | UTC+2               | Yes           |
| `Europe/Moscow`                    | UTC+3               | No            |
| `Asia/Dubai`                       | UTC+4               | No            |
| `Asia/Karachi`                     | UTC+5               | No            |
| `Asia/Kolkata`                     | UTC+5:30            | No            |
| `Asia/Kathmandu`                   | UTC+5:45            | No            |
| `Asia/Dhaka`                       | UTC+6               | No            |
| `Asia/Bangkok` / `Asia/Jakarta`    | UTC+7               | No            |
| `Asia/Shanghai` / `Asia/Singapore` | UTC+8               | No            |
| `Asia/Tokyo` / `Asia/Seoul`        | UTC+9               | No            |
| `Australia/Adelaide`               | UTC+9:30            | Yes           |
| `Australia/Sydney`                 | UTC+10              | Yes           |
| `Pacific/Auckland`                 | UTC+12              | Yes           |
| `Pacific/Kiritimati`               | UTC+14              | No            |

{callout type="note" title="Not all offsets are whole hours"}
`Asia/Kolkata` (UTC+5:30) and `Asia/Kathmandu` (UTC+5:45) are the classic examples — roughly 20 zones worldwide sit on a half-hour or 45-minute offset rather than a whole hour, and there are nearly 40 distinct UTC offsets in use. Never assume `offset % 60 == 0` when parsing or generating one.
{/callout}

## DST behaviour

- DST start/end dates are **political**, not astronomical — they're set by each jurisdiction's law and change with surprisingly little notice (a country can move or abolish DST from one year to the next).
- This is exactly why the tz database ships **rules**, not fixed offsets, and why it needs periodic updates (`tzdata` releases several times a year) — an app pinned to an old `tzdata` version will compute the wrong local time for any zone whose government changed its DST rules since that version was built.
- The Southern Hemisphere flips DST's calendar relationship to standard time: `Australia/Sydney` is on daylight time around the Northern Hemisphere's winter, not its summer.
- Most of the world does **not** observe DST at all — it's mainly a North American/European/Oceanian practice; most of Africa and Asia stay on a fixed offset year-round.

## Common gotchas

{callout type="danger" title="Don't invent your own three-letter zone abbreviations"}
`EST`, `PST`, `CST`, `IST` and friends are ambiguous — `CST` alone could mean US Central Standard Time, Cuba Standard Time, or China Standard Time. They're fine for *display* (`%Z`), never safe as a stored identifier. Always persist the `Area/Location` name.
{/callout}

- **`UTC` offset ≠ time zone.** `UTC-5` describes an instant's relationship to UTC right now; it says nothing about DST rules, so it can't tell you what the local time will be in six months. Store the zone name (`America/New_York`), not a captured offset.
- **Windows zone names are a different vocabulary** (`"Eastern Standard Time"`, `"GMT Standard Time"`) mapped to IANA names via the CLDR `windowsZones.xml` table — don't assume a Windows zone string is interchangeable with a tz database identifier without translating it first.
- **Deprecated/linked names still work but shouldn't be written into new code** — e.g. `Asia/Calcutta` still resolves (as a link) to `Asia/Kolkata`; always try and use the current canonical name.
- **Two locations, same rules, still get their own name** if there's any chance their rules could diverge in the future — this is why the list has more entries than distinct current offsets.
