# FFX Projects | Eggdrop TCL Scripts

![FFX Projects](https://img.shields.io/badge/FFX-Projects-orange)
![IRCHistory](https://img.shields.io/badge/IRC-History-cyan)
![Language](https://img.shields.io/badge/Language-Tcl-blue)
![Eggdrop](https://img.shields.io/badge/Eggdrop-1.10.x-green)
![Status](https://img.shields.io/badge/Development-Active-brightgreen)

### Preserving the past, building the future.

A collection of original, modernized and maintained
Tcl scripts for Eggdrop IRC bots.

Developed and maintained by **George (aka FireFoX) — FFX Projects**.

Part of the **IRCHistory.eu** initiative.

---

## About This Project

The FFX Eggdrop TCL Collection is dedicated to preserving
the legacy of IRC scripting while bringing classic scripts
into modern Eggdrop environments.

This repository focuses on:

- Original FFX Projects scripts.
- IRCu and Undernet-related utilities.
- GNUWorld services integration.
- Channel administration tools.
- General-purpose Eggdrop scripts.
- Modernized legacy scripts.
- Security and automation utilities.

Our goal is to preserve IRC history while improving
code quality, security, usability and compatibility.

---

## Script Collection

### IRCu / Undernet / GNUWorld

| Script | Version | Description | Status | License |
|---|---|---|---|---|
| [XLogin Standard](IRCu-Undernet/xlogin.tcl) | 2.0.0 | Automatic GNUWorld X authentication | Stable / Live Tested | MIT |
| [XLogin IRCOp](IRCu-Undernet/xlogin-ircop.tcl) | 2.0.0 | Automatic X and IRC Operator authentication | Stable / Live Tested | MIT |

#### Documentation

- [Installation & Configuration](IRCu-Undernet/README.md)
- [Changelog](IRCu-Undernet/CHANGELOG.md)
- [License](IRCu-Undernet/LICENSE)
- [Official Release](https://github.com/FFXProjects/Eggdrop-TCLs/releases/tag/xlogin-v2.0.0)

---

### Channel Administration

| Script | Version | Description | Required Flag | Status | License |
|---|---|---|---|---|---|
| [FFX GiveOP & TakeOP](Channel-Management/GiveOP/) | 2.0.0 | Multi-channel operator management | +M | Live Tested | Pending |

#### GiveOP & TakeOP

A unified channel operator management tool that allows
authorized users to grant or remove operator status
across multiple IRC channels using a single command.

Features:

- Multi-channel operator management.
- No hardcoded channel count limit.
- Global Eggdrop permission validation.
- Configurable bot control channel.
- Duplicate channel protection.
- Channel and user presence validation.
- Operator status validation.
- Private access denied notifications.
- IRC color-coded responses.
- Native Eggdrop mode queue.
- Partyline activity logging.
- Integrated configuration.
- Rehash-safe command bindings.

#### Available Commands

| Command | Description |
|---|---|
| `!giveop nickname #channel1 #channel2 ...` | Grant operator status (+o) |
| `!takeop nickname #channel1 #channel2 ...` | Remove operator status (-o) |

**Developer:** George (aka FireFoX)

**Acknowledgments:** Desolator

#### Documentation

- [Installation & Configuration](Channel-Management/GiveOP/README.md)
- [Changelog](Channel-Management/GiveOP/CHANGELOG.md)
- [Credits & Acknowledgments](Channel-Management/GiveOP/CREDITS.md)
- [Licensing Status](Channel-Management/GiveOP/LICENSE)

Public release and distribution clearance are pending.

---

### General Eggdrop Scripts

Coming soon.

---

### IRC Network Administration

Coming soon.

---

### Security & Automation

Coming soon.

---

### Modernized Legacy Scripts

Coming soon.

---

## FFX Unified Permission System

FFX Projects uses the native custom user flags
provided by Eggdrop to manage access to selected
administrative commands.

| Global Flag | Description |
|---|---|
| `+M` | Access to designated FFX commands |
| `+N` | Access to designated FFX commands |
| `+MN` | Access to both permission groups |

The two permission flags are independent.

Each script defines its own required permission.

Permissions are managed through the existing
Eggdrop user account system.

No external account database is required.

Only trusted users should receive administrative
permission flags.

---

## IRC Color Standards

FFX Projects scripts use a consistent IRC color
scheme for command responses where applicable.

| Response Type | IRC Color Code | Color |
|---|---|---|
| Success | 09 | Light Green |
| Error | 04 | Red |
| Warning | 07 | Orange |
| Information | 10 | Teal / Cyan |
| Access Denied | 04 | Red |

Bold formatting is used where appropriate to highlight
nicknames, channels and important information.

Actual colors may vary depending on the IRC client.

---

## Development Standards

FFX Projects scripts aim to follow these principles:

- Clean and maintainable Tcl code.
- Namespace-based architecture.
- User-friendly integrated configuration.
- Configurable command triggers.
- Native Eggdrop functionality where possible.
- Centralized account permission management.
- Input and configuration validation.
- Security awareness.
- Rehash-safe event bindings.
- Consistent IRC response formatting.
- Minimal external dependencies.
- Clear installation instructions.
- Consistent version numbering.
- Detailed changelogs.
- Preservation of original author credits.

---

## Compatibility Targets

| Component | Target |
|---|---|
| Eggdrop | 1.10.x |
| Tcl | 8.6+ |
| Operating System | Linux / Unix |
| IRC Networks | Script-dependent |
| IRC Daemons | Script-dependent |

Compatibility information is provided separately
for each script.

---

## Installation

Each script includes its own documentation and
configuration instructions.

In general:

1. Download the required Tcl script where distribution
   is authorized.
2. Place it in your Eggdrop scripts directory.
3. Edit its integrated configuration section.
4. Configure the required user permissions.
5. Add the source command to eggdrop.conf.
6. Restart or rehash Eggdrop as documented.

Always read the individual script documentation
before installation.

---

## Release Status

| Status | Description |
|---|---|
| Development | Currently under development |
| Testing | Functional testing in progress |
| Live Tested | Successfully exercised on a live IRC network |
| Stable | Considered stable within tested environments |
| Released | Official public release available |
| Pending | Licensing or release approval is pending |

Live testing does not guarantee compatibility
with every IRC network or Eggdrop configuration.

---

## Security

Never publish configured scripts containing real
passwords, tokens or other sensitive information.

Use encrypted IRC connections with certificate
verification whenever possible.

Grant bots and users only the permissions they require.

Administrative scripts must be used only by trusted
and authorized users.

Queued IRC mode requests do not necessarily confirm
that the server has applied the requested changes.

Security checks and testing limitations are documented
individually for each script.

---

## Original Authors & Acknowledgments

FFX Projects respects the work of the original
IRC scripting community.

For collaborative and modernized scripts:

- Original author attribution is preserved.
- Previous contributors are acknowledged.
- Original copyright notices are retained.
- Original licensing terms are respected.
- Modifications are documented.
- Redistribution is subject to applicable permissions.

The modernization of a script does not imply
ownership of its original source code.

Historical contributors and collaborators remain
an important part of IRC history.

### Contributors & Acknowledgments

| Name | Contribution |
|---|---|
| George (aka FireFoX) | Development, modernization and maintenance |
| Desolator | Historical acknowledgment — GiveOP project |

Additional developers and contributors will be
listed as the collection expands.

---

## Bug Reports & Suggestions

Feedback, compatibility reports and feature
suggestions are welcome.

Please never include real credentials, authentication
tokens or sensitive server information in submitted reports.

[GitHub Issues](https://github.com/FFXProjects/Eggdrop-TCLs/issues)

---

## About FFX Projects

FFX Projects is an independent development initiative
focused on:

- IRC technologies.
- Software development.
- Eggdrop Tcl scripting.
- Linux systems.
- Networking.
- Web development.
- Experimental infrastructure.

FFX Projects is responsible for the development,
modernization and maintenance of this collection.

Website: https://ffxprojects.site

---

## About IRCHistory.eu

IRCHistory.eu is an initiative dedicated to preserving
the history, technology and community culture of
Internet Relay Chat.

Its purpose is to keep the legacy of IRC alive
while supporting modern IRC-related development.

Website: https://irchistory.eu

*Where it all begun... IRC is still here.*

---

## Official Links

| Platform | Address |
|---|---|
| IRC Project Website | https://irchistory.eu |
| Developer Website | https://ffxprojects.site |
| GitHub Profile | https://github.com/FFXProjects |
| GitHub Repository | https://github.com/FFXProjects/Eggdrop-TCLs |
| Official Releases | https://github.com/FFXProjects/Eggdrop-TCLs/releases |

---

## License

Licensing information is provided individually
for each script or project.

The FFX XLogin Standard and IRCOp scripts
are licensed under the MIT License.

The FFX GiveOP & TakeOP project is currently
pending public distribution clearance.

No repository-wide license is implied.

Third-party scripts remain subject to their
applicable copyright and licensing terms.

See the individual LICENSE files for details.

---

## Developer

**George (aka FireFoX)**

Independent Developer & IRC Enthusiast

Founder of FFX Projects

---

**FFX PROJECTS | IRCHISTORY.EU — 2026**

*Preserving the past, building the future.*

*Where it all begun... IRC is still here.*
