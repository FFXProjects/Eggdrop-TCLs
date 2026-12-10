
# FFX GiveOP v2.0.0

![Version](https://img.shields.io/badge/Version-2.0.0-orange)
![Eggdrop](https://img.shields.io/badge/Eggdrop-1.10.x-blue)
![Tcl](https://img.shields.io/badge/Tcl-8.6%2B-blue)
![Status](https://img.shields.io/badge/Status-Live%20Tested-brightgreen)
![Permission](https://img.shields.io/badge/Required%20Flag-%2BM-orange)
![License](https://img.shields.io/badge/License-Pending-yellow)

## Multi-Channel Operator Management

FFX GiveOP is an Eggdrop Tcl script designed to simplify
operator management across multiple IRC channels through
a single command.

Developed by **George (aka FireFoX)**.

Maintained by **FFX Projects | IRCHistory.eu**.

Acknowledgments: **Desolator**.

> Preserving the past, building the future.

---

## Features

- Multi-channel operator management.
- No hardcoded limit on target channel count.
- Configurable bot control channel.
- Configurable global Eggdrop permission flag.
- Support for FFX permission flags M and N.
- Private access denied notifications.
- Duplicate channel detection using IRC case mapping.
- Configured channel validation.
- Bot channel presence validation.
- Bot operator status validation.
- Target user presence validation.
- Existing operator status detection.
- Optional target user notifications.
- Input and configuration validation.
- Native Eggdrop mode queue.
- IRC color-coded responses.
- Bold nickname and channel formatting.
- Operation result summary.
- Optional partyline activity logging.
- Rehash-safe command bindings.
- Migration support for known legacy GiveOP bindings.
- No additional Tcl package dependencies.

---

## Requirements

- Eggdrop 1.10.x (target version).
- Tcl 8.6 or newer (target version).
- An IRC connection.
- Configured Eggdrop channels.
- Operator status for the bot in the target channels.
- An authorized Eggdrop user account.

---

## Installation

1. Place giveop.tcl in your Eggdrop scripts directory.
2. Open the file using a text editor.
3. Locate the START CONFIGURATION section.
4. Configure the control channel and permission flag.
5. Save the file.
6. Add the following line to eggdrop.conf:

```tcl
source scripts/giveop.tcl
```

7. Rehash or restart your Eggdrop bot.

Expected partyline output:

```text
FFX Projects: GiveOP v2.0.0 Loaded.
FFX GiveOP: Control channel: #rmmbotlot
FFX GiveOP: Required flag: +M
```

---

## Configuration

All configuration options are integrated into the script.

```tcl
variable settings [dict create \
    control_channel {#rmmbotlot} \
    trigger {!giveop} \
    permission M \
    notify_denied 1 \
    notify_target 1 \
    logging 1]
```

### Configuration Reference

| Parameter | Default | Description |
|---|---|---|
| control_channel | #rmmbotlot | Channel where commands are accepted |
| trigger | !giveop | Public command trigger |
| permission | M | Required global Eggdrop flag |
| notify_denied | 1 | Send private access denied notices |
| notify_target | 1 | Notify absent target users |
| logging | 1 | Enable partyline activity logging |

Boolean options accept 1 (enabled) or 0 (disabled).

The permission option accepts uppercase M or N.

---

## FFX Unified Permission System

FFX Projects uses the native custom user flags
provided by Eggdrop.

| Global Flag | Description |
|---|---|
| +M | Access to designated FFX commands |
| +N | Access to designated FFX commands |
| +MN | Access to both permission groups |

The two flags are independent.

Each FFX script defines its required permission
in its configuration section.

GiveOP requires global flag +M by default.

### Grant Permission

From the Eggdrop partyline:

```text
.chattr username +M
```

### Revoke Permission

```text
.chattr username -M
```

### View User Flags

```text
.chattr username
```

Use the Eggdrop account handle, not necessarily
the current IRC nickname.

No external account database is required.

---

## Command Syntax

```text
!giveop nickname #channel1 #channel2 ...
```

### Single Channel

```text
!giveop George #IRC
```

### Multiple Channels

```text
!giveop George #IRC #Lobby #Help
```

### Extended Channel List

```text
!giveop George #chan1 #chan2 #chan3 #chan4 #chan5
```

The script does not impose a fixed channel count.

Normal IRC message length, Eggdrop queue behavior
and server restrictions still apply.

Commands are accepted only in the configured
bot control channel.

---

## Example Responses

### Successful Request

```text
[GiveOP] +o queued for George in #IRC.
[GiveOP] +o queued for George in #Lobby.
[GiveOP] Completed: 2 queued, 0 skipped.
```

### Already an Operator

```text
[GiveOP] George is already an operator in #IRC.
[GiveOP] Completed: 0 queued, 1 skipped.
```

### Unknown Channel

```text
[GiveOP] #Unknown is not a configured channel.
[GiveOP] Completed: 0 queued, 1 skipped.
```

### Missing Bot Operator Status

```text
[GiveOP] I do not have operator status in #Help.
[GiveOP] Completed: 0 queued, 1 skipped.
```

### Target User Not Present

```text
[GiveOP] George is not in #Lobby.
[GiveOP] Completed: 0 queued, 1 skipped.
```

### Access Denied

Sent privately through IRC NOTICE when enabled:

```text
[GiveOP] Access denied. You do not have permission to use this command.
```

Commands issued outside the configured control
channel are silently ignored.

---

## IRC Color Standards

| Response Type | IRC Color Code | Color |
|---|---|---|
| Success | 09 | Light Green |
| Error | 04 | Red |
| Warning | 07 | Orange |
| Information | 10 | Cyan |
| Access Denied | 04 | Red |

Successful mode requests also highlight the target
nickname and channel using IRC bold formatting.

Actual colors may vary depending on the IRC client.

---

## Security

GiveOP checks the recognized Eggdrop account and
its required global user flag before processing
operator requests.

Only trusted users should receive the required flag.

Permission is based on Eggdrop account recognition,
including its configured hostmask matching.

The script validates channel names and target nicknames
before requesting mode changes.

The bot must already have operator status in every
target channel.

GiveOP does not bypass IRC server or channel restrictions.

---

## Testing

Testing date: December 10, 2026.

Live environment:

- Network: IRCHistory.
- IRC daemon: IRCu.
- Bot: Nemesis.
- Platform: Eggdrop.

The development versions were successfully tested for:

- Script loading.
- Single-channel requests.
- Multiple-channel requests.
- Duplicate channel detection.
- Existing operator status detection.
- Invalid channel handling.
- Missing target handling.
- Missing bot operator status.
- Global permission protection.
- Private access denied notices.
- Control channel restriction.
- Rehash behavior.

The final implementation was successfully exercised
with three target channels on IRCHistory.

IRC color formatting was also verified by the operator.

The earlier local mock testing included five target
channels.

Not every earlier live test was independently repeated
against the final color-formatted implementation.

---

## Known Limitations

- Queued mode requests are not confirmation that the
  IRC server has applied the requested modes.
- Live testing with more than three channels has not
  been performed.
- Target notifications are not delivery-confirmed.
- Compatibility outside tested environments is not
  guaranteed.
- Large requests may produce multiple IRC responses.

---

## Version History

See [CHANGELOG.md](CHANGELOG.md).

---

## Credits

**Developer:** George (aka FireFoX)

**Acknowledgments:** Desolator

**Maintainer:** FFX Projects

See [CREDITS.md](CREDITS.md) for additional information.

---

## Official Websites

- Project: https://irchistory.eu
- Development: https://ffxprojects.site
- GitHub: https://github.com/FFXProjects/Eggdrop-TCLs

---

## License

Licensing is pending.

This version has not yet been cleared for public
distribution.

See [LICENSE](LICENSE) for the current licensing status.

---

**FFX PROJECTS | IRCHISTORY.EU — 2026**

*Preserving the past, building the future.*

*Where it all begun... IRC is still here.*
