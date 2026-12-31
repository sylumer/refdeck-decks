---
theme: default
version: 1.0
tags: [shell, cron, crontab, scheduling, reference]
plugins: [com.thoughtasylum.callout, com.thoughtasylum.copy]
---

# Cron Syntax Reference

The 5-field crontab time format, ranges/steps/lists, the `@` shorthand strings, and some examples.

## Build a schedule

Type into any field (`*` is a wildcard) and read the resulting cron line and plain-English description below.

<div class="rd-cron" id="rdCron">
  <div class="rd-cron-fields">
    <div class="rd-cron-field">
      <input type="text" data-field="min" value="*" maxlength="12">
      <label>minute<br><span>0-59</span></label>
    </div>
    <div class="rd-cron-field">
      <input type="text" data-field="hour" value="*" maxlength="12">
      <label>hour<br><span>0-23</span></label>
    </div>
    <div class="rd-cron-field">
      <input type="text" data-field="dom" value="*" maxlength="12">
      <label>day of month<br><span>1-31</span></label>
    </div>
    <div class="rd-cron-field">
      <input type="text" data-field="mon" value="*" maxlength="12">
      <label>month<br><span>1-12</span></label>
    </div>
    <div class="rd-cron-field">
      <input type="text" data-field="dow" value="*" maxlength="12">
      <label>day of week<br><span>0-6 (Sun=0)</span></label>
    </div>
  </div>
  <div class="rd-cron-line" id="rdCronLine">* * * * *  command</div>
  <div class="rd-cron-desc" id="rdCronDesc">Runs every minute.</div>
  <div class="rd-cron-presets">
    <button type="button" data-preset="* * * * *">Every minute</button>
    <button type="button" data-preset="*/15 * * * *">Every 15 min</button>
    <button type="button" data-preset="0 * * * *">Hourly</button>
    <button type="button" data-preset="0 0 * * *">Daily midnight</button>
    <button type="button" data-preset="0 9 * * 1-5">Weekdays 9am</button>
    <button type="button" data-preset="0 0 1 * *">Monthly 1st</button>
  </div>
</div>

<style>
.rd-cron {
  margin: 1em 0;
  padding: 0.9em 1em 1em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.18);
}
.rd-cron-fields {
  display: flex;
  gap: 0.6em;
  flex-wrap: wrap;
}
.rd-cron-field {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3em;
}
.rd-cron-field input {
  font: inherit;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.05em;
  width: 4.5em;
  text-align: center;
  padding: 0.25em 0.3em;
  border-radius: 4px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.rd-cron-field input.is-wildcard { color: #e05252; }
.rd-cron-field label {
  font-size: 0.72em;
  opacity: 0.7;
  text-align: center;
  line-height: 1.3;
}
.rd-cron-line {
  margin-top: 0.9em;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 1.05em;
}
.rd-cron-desc {
  margin-top: 0.4em;
  font-size: 0.88em;
  opacity: 0.8;
}
.rd-cron-presets {
  margin-top: 0.8em;
  display: flex;
  gap: 0.4em;
  flex-wrap: wrap;
}
.rd-cron-presets button {
  font: inherit;
  font-size: 0.78em;
  cursor: pointer;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: transparent;
  color: inherit;
  padding: 0.25em 0.6em;
  border-radius: 999px;
  opacity: 0.8;
}
.rd-cron-presets button:hover { opacity: 1; }
</style>

<script>
(function () {
  var root = document.getElementById('rdCron');
  if (!root) return;
  var inputs = {};
  ['min', 'hour', 'dom', 'mon', 'dow'].forEach(function (f) {
    inputs[f] = root.querySelector('input[data-field="' + f + '"]');
  });
  var lineOut = document.getElementById('rdCronLine');
  var descOut = document.getElementById('rdCronDesc');

  var dowNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'];
  var monNames = ['', 'January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];

  function describeField(val, unit, names) {
    if (val === '*') return null;
    var stepped = val.match(/^(\d+)-(\d+)\/(\d+)$/);
    if (stepped) {
      var from = names ? (names[stepped[1]] || stepped[1]) : stepped[1];
      var to = names ? (names[stepped[2]] || stepped[2]) : stepped[2];
      return 'every ' + stepped[3] + ' ' + unit + (stepped[3] === '1' ? '' : 's') + ' from ' + from + ' to ' + to;
    }
    if (/^\*\/(\d+)$/.test(val)) {
      return 'every ' + val.match(/^\*\/(\d+)$/)[1] + ' ' + unit + (val.match(/^\*\/(\d+)$/)[1] === '1' ? '' : 's');
    }
    if (val.indexOf(',') !== -1) {
      var parts = val.split(',').map(function (v) { return names ? (names[v] || v) : v; });
      return unit + ' ' + parts.join(', ');
    }
    if (val.indexOf('-') !== -1) {
      var range = val.split('-');
      var a = names ? (names[range[0]] || range[0]) : range[0];
      var b = names ? (names[range[1]] || range[1]) : range[1];
      return unit + ' ' + a + ' through ' + b;
    }
    return unit + ' ' + (names ? (names[val] || val) : val);
  }

  function describe() {
    var min = inputs.min.value.trim() || '*';
    var hour = inputs.hour.value.trim() || '*';
    var dom = inputs.dom.value.trim() || '*';
    var mon = inputs.mon.value.trim() || '*';
    var dow = inputs.dow.value.trim() || '*';

    if (min === '*' && hour === '*' && dom === '*' && mon === '*' && dow === '*') {
      return 'Runs every minute.';
    }

    var bits = [];
    if (min !== '*' && hour !== '*' && !/[,\-\/]/.test(min) && !/[,\-\/]/.test(hour)) {
      bits.push('at ' + hour.padStart(2, '0') + ':' + min.padStart(2, '0'));
    } else {
      var minDesc = describeField(min, 'minute', null);
      var hourDesc = describeField(hour, 'hour', null);
      bits.push(minDesc || 'every minute');
      if (hourDesc) bits.push(hourDesc);
    }
    var domDesc = describeField(dom, 'day-of-month', null);
    var monDesc = describeField(mon, 'month', monNames);
    var dowDesc = describeField(dow, 'day-of-week', dowNames);
    // With both day fields restricted, cron runs when either one matches.
    if (domDesc && dowDesc && dom[0] !== '*' && dow[0] !== '*') {
      bits.push('on ' + domDesc + ' or ' + dowDesc);
      dowDesc = null;
    } else if (domDesc) {
      bits.push('on ' + domDesc);
    }
    if (monDesc) bits.push('in ' + monDesc);
    if (dowDesc) bits.push('on ' + dowDesc);

    return 'Runs ' + bits.join(', ') + '.';
  }

  function render() {
    var fields = ['min', 'hour', 'dom', 'mon', 'dow'].map(function (f) {
      var val = inputs[f].value.trim();
      inputs[f].classList.toggle('is-wildcard', val === '*');
      return val || '*';
    });
    lineOut.textContent = fields.join(' ') + '  command';
    descOut.textContent = describe();
  }

  Object.keys(inputs).forEach(function (f) {
    inputs[f].addEventListener('input', render);
  });

  root.querySelectorAll('.rd-cron-presets button').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var parts = btn.getAttribute('data-preset').split(' ');
      inputs.min.value = parts[0];
      inputs.hour.value = parts[1];
      inputs.dom.value = parts[2];
      inputs.mon.value = parts[3];
      inputs.dow.value = parts[4];
      render();
    });
  });

  render();
})();
</script>

{callout type="warning" title="Day-of-month AND day-of-week"}
If **both** day-of-month and day-of-week are restricted (not `*`), most cron implementations treat them as **OR**, not AND — the job runs when *either* matches. `0 0 13 * 5` runs on the 13th of every month **and** every Friday, not just Friday the 13th.
{/callout}

## The 5-field format

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, Sunday=0, 7 also = Sunday)
│ │ │ │ │
* * * * *  command to run
```

## Special characters

| Character | Meaning              | Example                              |
| :-------- | :------------------- | :----------------------------------- |
| `*`       | Any value (wildcard) | `* * * * *` — every minute           |
| `,`       | Value list           | `1,15,30 * * * *` — at :01, :15, :30 |
| `-`       | Range                | `0 9-17 * * *` — hours 9 through 17  |
| `/`       | Step                 | `*/15 * * * *` — every 15 units      |
| `-` + `/` | Range with step      | `0-30/10 * * * *` — 0, 10, 20, 30    |

## Special strings (`@` shorthand)

Supported by most cron implementations as a substitute for the 5-field line (systemd timers use similar words without the `@`, such as `daily`):

| String                  | Equivalent  | Meaning                           |
| :---------------------- | :---------- | :-------------------------------- |
| `@yearly` / `@annually` | `0 0 1 1 *` | Once a year, midnight Jan 1       |
| `@monthly`              | `0 0 1 * *` | Once a month, midnight on the 1st |
| `@weekly`               | `0 0 * * 0` | Once a week, midnight Sunday      |
| `@daily` / `@midnight`  | `0 0 * * *` | Once a day, midnight              |
| `@hourly`               | `0 * * * *` | Once an hour, on the hour         |
| `@reboot`               | *(n/a)*     | Once, at system startup           |

{callout type="note"}
`@reboot` has no field equivalent — it runs the command once each time `cron`/`crond` starts, not on a schedule.
{/callout}

## Common examples

| Schedule                                                       | Cron line                                                        |
| :------------------------------------------------------------- | :--------------------------------------------------------------- |
| Every 5 minutes                                                | `*/5 * * * *`                                                    |
| Every hour at :30                                              | `30 * * * *`                                                     |
| Every weekday at 9am                                           | `0 9 * * 1-5`                                                    |
| Every Saturday at noon                                         | `0 12 * * 6`                                                     |
| 1st and 15th of the month at 3am                               | `0 3 1,15 * *`                                                   |
| Every 6 hours                                                  | `0 */6 * * *`                                                    |
| Last day of the month (macOS; on Linux use `date -d tomorrow`) | `0 0 28-31 * * [ "$(date -v+1d +\%d)" = 01 ] && /path/to/job.sh` |

### Example 1
```sh
# Edit the current user's crontab
crontab -e
```

{copy label="Copy command example 1"}crontab -e{/copy}

### Example 2
```sh
# List the current user's crontab
crontab -l
```

{copy label="Copy command example 2"}crontab -l{/copy}

### Example 3
```txt
# Example line: back up a folder every night at 2:30am
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

{copy label="Copy cron entry example 3"}30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1{/copy}

## Environment gotchas

- Cron jobs run with a minimal environment (often no `$PATH` beyond `/usr/bin:/bin`) — use absolute paths in scripts, or set `PATH` explicitly at the top of the crontab.
- No shell login/profile is sourced — anything your `.zshrc`/`.bash_profile` sets up isn't present unless the script sources it explicitly.
- Redirect output (`>> logfile 2>&1`) or cron mails it to the local user by default (often silently dropped if no mail transport is configured).
- On macOS, `cron` is legacy — Apple's preferred mechanism is `launchd` (`launchctl`/plist files in `~/Library/LaunchAgents`), though `cron`/`crontab` still works: launchd starts `cron` automatically once a crontab exists.
