# FFX Projects | Eggdrop TCL Scripts

![FFX Projects](https://img.shields.io/badge/FFX-Projects-orange)
![IRCHistory](https://img.shields.io/badge/IRC-History-cyan)
![Language](https://img.shields.io/badge/Language-Tcl-blue)
![Eggdrop](https://img.shields.io/badge/Eggdrop-1.10.x-green)
![mIRC](https://img.shields.io/badge/mIRC-Addon-orange)
![Status](https://img.shields.io/badge/Development-Active-brightgreen)

### Preserving the past, building the future.

A collection of original, modernized and maintained
Tcl scripts for Eggdrop IRC bots and companion
mIRC administration utilities.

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
- Global and Channel Ban management.
- Native mIRC administration addons.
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
| [FFX Ban System](Channel-Management/Ban-System/) | 2.0.0 | Unified Global and Channel Ban management | +M | Live Tested / Source Present | Pending |
| [FFX mIRC Ban System](Channel-Management/Ban-System/) | 1.0.0 | Native mIRC Ban administration addon | +M via Eggdrop | Basic Live Integration Tested | Copyright Notice |

---

#### FFX GiveOP & TakeOP

![Version](https://img.shields.io/badge/Version-2.0.0-blue)
![Status](https://img.shields.io/badge/Status-Live_Tested-brightgreen)
![Permission](https://img.shields.io/badge/Global_Flag-%2BM-orange)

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

#### FFX Ban System

![TCL Version](https://img.shields.io/badge/TCL-v2.0.0-blue)
![mIRC Addon](https://img.shields.io/badge/mIRC-v1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Live_Tested-brightgreen)
![Permission](https://img.shields.io/badge/Global_Flag-%2BM-orange)
![Commands](https://img.shields.io/badge/Commands-19-blue)

A unified Global and Channel Ban Management System
for Eggdrop IRC bots, accompanied by a native mIRC
administration addon.

FFX Ban System combines the historical GlobalBan,
ChannelBan and ChannelUnban functionality into
a single modern Tcl implementation.

Global bans apply to channels managed by the
Eggdrop bot. They are not IRC network-wide
G-Lines or K-Lines.

##### Components

| Component | Version | File |
|---|---|---|
| FFX Ban System — Eggdrop Tcl | 2.0.0 | [bansystem.tcl](Channel-Management/Ban-System/bansystem.tcl) |
| FFX mIRC Ban System | 1.0.0 | [mIRC Addon](Channel-Management/Ban-System/FFX%20Ban%20System-mIRC%20Addon.mrc) |

The Tcl implementation provides the core
Ban System functionality.

The companion mIRC addon is optional and
provides a native graphical administration
interface.

##### Project History

The original GlobalBan and ChannelBan scripts were
created by **rmm**, circa 2002-2003.

The GlobalBan script was subsequently modified
and enhanced by **Desolator**.

Further development and modifications were
introduced by **FireFoX** from 2005 onwards.

In 2026, George (aka FireFoX) modernized and
integrated the legacy implementations under
FFX Projects.

The historical dates and attribution of
individual features are based on the recollection
of the project maintainer.

##### Global Ban Management

- Temporary and permanent host bans.
- Temporary and permanent nickname bans.
- Exact-mask ban removal.
- Global Banlist display and pagination.
- Global Banlist search.
- Detailed ban information.
- Automatic expiration through Eggdrop.

##### Channel Ban Management

- Channel-specific host bans.
- Channel-specific nickname bans.
- Temporary and permanent bans.
- Channel Banlist display and pagination.
- Channel Banlist search.
- Detailed ban information.
- Manual IRC channel ban removal.
- Managed channel validation.
- Bot operator status validation.

##### Shared Core

- Unified integrated configuration.
- Shared asynchronous WHOIS engine.
- WHOIS timeout and quarantine management.
- Global Eggdrop permission flag +M.
- Hostmask and input validation.
- Duplicate ban prevention.
- Global and Channel Ban conflict protection.
- Bot and staff protection.
- Broad hostmask protection.
- Private access denied notifications.
- IRC color-coded responses.
- Partyline activity logging.
- Automatic saving of banlist changes.
- Native Eggdrop ban enforcement.

##### Available Commands

| Global Command | Channel Command | Description |
|---|---|---|
| `!agban` | `!acban` | Temporary host ban |
| `!pgban` | `!pcban` | Permanent host ban |
| `!anban` | `!cnban` | Temporary nickname ban |
| `!pnban` | `!pcnban` | Permanent nickname ban |
| `!aguban` | `!acuban` | Remove ban |
| `!gbanlist` | `!cbanlist` | Display banlist |
| `!gbansearch` | `!cbansearch` | Search banlist |
| `!banreason` | `!cbanreason` | Display ban information |
| `!gbanhelp` | `!cbanhelp` | Command help |

Combined help command: `!banhelp`

**Total available commands: 19.**

##### Default Configuration

| Setting | Default |
|---|---|
| Control channel | #rmmbotlot |
| Required global flag | +M |
| Global Ban duration | 24 hours |
| Channel Ban duration | 4 hours |
| Maximum temporary ban | 30 days |
| WHOIS timeout | 15 seconds |
| Banlist entries per page | 8 |

##### Credits

| Contributor | Role |
|---|---|
| rmm | Original GlobalBan and ChannelBan creator |
| Desolator | Subsequent GlobalBan contributions |
| FireFoX | Historical development and modifications |
| George (aka FireFoX) | Modern 2026 revision |
| FFX Projects | Project maintenance |

##### Testing

Live IRC testing was performed on the
IRCHistory IRC network in December 2026.

| Integration Test | Result |
|---|---|
| Global and Channel conflict protection | PASS |
| Channel Ban information and search | PASS |
| Manual channel ban removal | PASS |
| Global Ban regression | PASS |
| Combined and Channel help commands | PASS |
| Permission validation | PASS |

The standalone Global Ban help command was
verified indirectly through the combined help.

Compatibility with all IRC networks and
third-party WHOIS scripts is not guaranteed.

##### Documentation

- [Project Overview & Installation](Channel-Management/Ban-System/README.md)
- [Command Reference](Channel-Management/Ban-System/README.md#available-commands)
- [Changelog](Channel-Management/Ban-System/CHANGELOG.md)
- [Credits & Acknowledgments](Channel-Management/Ban-System/CREDITS.md)
- [Licensing Status](Channel-Management/Ban-System/LICENSE)

##### Source Availability

Both the Eggdrop Tcl implementation and the
companion mIRC addon are present in this
repository.

- [Eggdrop Tcl — bansystem.tcl](Channel-Management/Ban-System/bansystem.tcl)
- [Companion mIRC Addon](Channel-Management/Ban-System/FFX%20Ban%20System-mIRC%20Addon.mrc)
- [Complete Project Directory](Channel-Management/Ban-System/)

Public distribution clearance for the historical
Tcl source code remains subject to clarification.

Source availability does not constitute a grant
of redistribution or modification rights.

See the individual copyright and distribution
notice for further information.

---

#### FFX mIRC Ban System

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Platform](https://img.shields.io/badge/Platform-mIRC-orange)
![Interface](https://img.shields.io/badge/Interface-Native_Dialog-green)
![Status](https://img.shields.io/badge/Status-Basic_Live_Tested-brightgreen)

A native graphical administration addon for
FFX Ban System v2.0.0.

Developed by **George (aka FireFoX)** in 2026
under FFX Projects.

The addon provides convenient access to Global
and Channel Ban operations through a unified
native mIRC dialog.

##### Screenshots

| Global Ban Mode | Channel Ban Mode |
|:---:|:---:|
| <img src="Channel-Management/Ban-System/screenshots/global-ban-dialog.png" width="420"> | <img src="Channel-Management/Ban-System/screenshots/channel-ban-dialog.png" width="420"> |

The interface automatically switches between
Global and Channel scope depending on the
optional Channel field.

Additional screenshots and context menu
illustrations are available in the individual
project documentation.

##### Features

- Native mIRC administration dialog.
- Nicklist context menu integration.
- Channel context menu integration.
- Automatic nickname selection.
- Unified Global and Channel Ban management.
- Dynamic Global Ban and Channel Ban button.
- Temporary and permanent bans.
- Custom ban duration support.
- Exact hostmask ban removal.
- Global and Channel Banlist display.
- Configurable IRC connection profile.
- Configurable control channel.
- Live and Preview modes.
- Scope-dependent default durations.
- Input and connection validation.

##### Scope Management

| Action | Global Scope | Channel Scope |
|---|---|---|
| Temporary Host Ban | `!agban` | `!acban` |
| Permanent Host Ban | `!pgban` | `!pcban` |
| Temporary Nickname Ban | `!anban` | `!cnban` |
| Permanent Nickname Ban | `!pnban` | `!pcnban` |
| Remove Ban | `!aguban` | `!acuban` |
| Show Banlist | `!gbanlist` | `!cbanlist` |

##### Download & Documentation

- [View or download the mIRC addon](Channel-Management/Ban-System/FFX%20Ban%20System-mIRC%20Addon.mrc)
- [Installation Instructions](Channel-Management/Ban-System/README.md#ffx-mirc-ban-system-v100)
- [Screenshots & User Interface](Channel-Management/Ban-System/README.md#screenshots--user-interface)
- [Changelog](Channel-Management/Ban-System/CHANGELOG.md)
- [Licensing Status](Channel-Management/Ban-System/LICENSE)

##### Requirements

- mIRC for Windows.
- FFX Ban System v2.0.0 installed on Eggdrop.
- Access to the configured control channel.
- Appropriate Eggdrop administrative permissions.

The addon does not replace the Eggdrop Tcl
implementation and cannot independently
perform Ban System operations without it.

The addon is present in this repository,
but no open-source redistribution license
is currently granted.

Basic live integration testing has been completed.
Not every combination of scope, duration and
action has been individually verified.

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

| Project | Original Creator | Modern Revision | Status |
|---|---|---|---|
| [FFX Ban System](Channel-Management/Ban-System/) | rmm | 2026 — FireFoX | Live Tested / Source Present |

Additional modernized legacy scripts will
be introduced as the collection expands.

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

### Current Permission Requirements

| Project | Required Global Flag |
|---|---|
| FFX GiveOP & TakeOP | +M |
| FFX Ban System | +M |
| FFX mIRC Ban System | +M through Eggdrop |

The companion mIRC addon does not bypass
server-side Eggdrop permission validation.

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
- Native administration interfaces where appropriate.
- Simulated and live integration testing.

---

## Compatibility Targets

| Component | Target |
|---|---|
| Eggdrop | 1.10.x |
| Tcl | 8.6+ |
| Eggdrop Operating System | Linux / Unix |
| Companion Administration Client | mIRC for Windows |
| IRC Networks | Script-dependent |
| IRC Daemons | Script-dependent |

Compatibility information is provided separately
for each script.

---

## Installation

Each script includes its own documentation and
configuration instructions.

### Eggdrop Tcl Scripts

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

### mIRC Addons

In general:

1. Obtain the appropriate mIRC addon.
2. Place it in your mIRC scripts directory.
3. Load the addon using the mIRC Remote Script system.
4. Configure the intended IRC connection.
5. Configure the bot control channel.
6. Test the addon in Preview Mode where supported.
7. Enable Live Mode only when ready.

Companion addons require their corresponding
Eggdrop scripts to be installed and operational.

---

## Release Status

| Status | Description |
|---|---|
| Development | Currently under development |
| Testing | Functional testing in progress |
| Live Tested | Successfully exercised on a live IRC network |
| Basic Live Integration Tested | Initial live integration successfully exercised |
| Stable | Considered stable within tested environments |
| Released | Official public release available |
| Pending | Licensing or release approval is pending |
| Source Present | Source file is present in the repository |

Source availability, testing status and licensing
status are independent.

Live testing does not guarantee compatibility
with every IRC network or Eggdrop configuration.

### Current Project Status

| Project | Version | Testing Status | Availability |
|---|---|---|---|
| XLogin Standard | 2.0.0 | Stable / Live Tested | Public Release |
| XLogin IRCOp | 2.0.0 | Stable / Live Tested | Public Release |
| FFX GiveOP & TakeOP | 2.0.0 | Live Tested | Distribution Clearance Pending |
| FFX Ban System | 2.0.0 | Live Tested | Source Present / Distribution Clearance Pending |
| FFX mIRC Ban System | 1.0.0 | Basic Live Integration Tested | Addon Present |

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

Host bans may affect multiple users sharing
the same hostname or IP address.

Always verify the intended ban scope before
performing administrative actions.

Avoid loading legacy scripts with conflicting
command bindings or incompatible WHOIS handlers.

Use Preview Mode when testing mIRC administration
addons and their connection settings.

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
| George (aka FireFoX) | Development, modernization, maintenance and mIRC addon development |
| rmm | Original GlobalBan and ChannelBan creator, circa 2002-2003 |
| Desolator | Historical GlobalBan contributions and GiveOP acknowledgment |

The historical scripts and their original authors
are recognized in the individual project
documentation and credits files.

Additional developers and contributors will be
listed as the collection expands.

---

## Bug Reports & Suggestions

Feedback, compatibility reports and feature
suggestions are welcome.

Please never include real credentials, authentication
tokens or sensitive server information in submitted reports.

When reporting an issue, include where possible:

- Script or addon name.
- Installed version.
- Eggdrop version.
- Tcl version.
- IRC network or IRC daemon type.
- Relevant error messages.
- Steps required to reproduce the issue.

[GitHub Issues](https://github.com/FFXProjects/Eggdrop-TCLs/issues)

---

## About FFX Projects

FFX Projects is an independent development initiative
focused on:

- IRC technologies.
- Software development.
- Eggdrop Tcl scripting.
- mIRC scripting and administration addons.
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

The FFX Ban System Tcl implementation and
companion mIRC addon are present in this repository.

Public distribution clearance for the historical
FFX Ban System Tcl implementation remains pending.

The availability of source files does not establish
that all historical copyright permissions have
been secured.

No open-source license is currently granted
for the FFX Ban System under its copyright notice.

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
