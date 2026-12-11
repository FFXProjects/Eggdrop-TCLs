
# Changelog

All notable changes to the FFX Ban System project
will be documented in this file.

The Eggdrop Tcl script and the companion mIRC addon
maintain independent version numbers.

---

## Eggdrop — v2.0.0

**Date:** 2026-12-12  
**Status:** Live Tested  
**Distribution:** Pending clearance

### Added

- Unified Global and Channel Ban Management System.
- Single integrated configuration.
- Independent activation of Global and Channel Ban functionality.
- Global Eggdrop permission flag +M.
- Temporary and permanent global host bans.
- Temporary and permanent global nickname bans.
- Temporary and permanent channel host bans.
- Temporary and permanent channel nickname bans.
- Configurable ban durations.
- Global and Channel Banlist pagination.
- Global and Channel Banlist search.
- Detailed ban information.
- Manual channel ban removal.
- Shared asynchronous WHOIS engine.
- WHOIS timeout management.
- Nickname-specific WHOIS quarantine.
- Protected hostmask configuration.
- Bot and staff protection.
- Broad hostmask protection.
- Exact-mask Global and Channel Ban conflict protection.
- Private access denied notifications.
- Automatic saving of banlist changes.
- Partyline activity logging.
- Native mIRC addon integration.
- Combined command help through !banhelp.

### Changed

- Renamed globalban.tcl to bansystem.tcl.
- Integrated legacy ChannelBan and ChannelUnban functionality.
- Replaced hostmask-based authorization with Eggdrop user flags.
- Replaced hardcoded control channels with configurable settings.
- Replaced manual kick and ban enforcement with native
  Eggdrop functionality where applicable.
- Preserved the original !acban command.
- Standardized Channel Ban removal through !acuban.
- Standardized all responses using the [BanSystem] prefix.
- Improved nickname and channel case handling.
- Improved input validation.
- Improved IRC response formatting.
- Reduced unnecessary public messages.
- Moved technical enforcement information to partyline logging.
- Preserved the default Global Ban duration of 1440 minutes.
- Preserved the default Channel Ban duration of 240 minutes.
- Centralized shared functionality to reduce code duplication.

### Fixed

- Incorrect authorization logic in legacy unban commands.
- Undefined channel variable in the legacy ChannelUnban script.
- Incomplete channel validation.
- Incomplete hostmask validation.
- Uncontrolled manual ban removal.
- Conflicting identical Global and Channel Ban entries.
- Incorrect staff protection matching against Telnet hostmasks.
- WHOIS requests remaining in a blocking quarantine state
  for unrelated nicknames.
- Ambiguous messages for empty banlists.
- Missing Remaining label for temporary bans.
- Missing Duration label for permanent bans.
- Incomplete handling of legacy command bindings.

### Removed

- Hardcoded IRC staff hostmask permissions.
- Redundant global variables.
- Unused date and time variables.
- Repetitive nickname conversion routines.
- Unnecessary manual kick commands.
- Unnecessary public enforcement summaries.
- Dependency on separate legacy GlobalBan, ChannelBan
  and ChannelUnban scripts.

### Testing

- 106 successful simulated Tcl tests reported during development.
- Live Global Ban regression testing.
- Live Channel Ban creation and removal.
- Temporary and permanent Channel Ban testing.
- Native ban and kick enforcement.
- Global to Channel conflict protection.
- Channel to Global conflict protection.
- Manual channel ban removal.
- Banlist display and search.
- Ban information and remaining duration.
- Permission validation and private NOTICE responses.
- Initial mIRC integration testing.

The planned integration tests were completed on the
IRCHistory IRC network in December 2026.

### Known Limitations

- Conflict protection applies to identical banmasks
  and does not guarantee detection of every overlapping mask.
- Channel Banlist commands display internally stored
  channel bans, not global bans or manual IRC modes.
- Queued IRC mode changes do not guarantee server acceptance.
- Host bans may affect multiple users sharing a hostname or IP.
- Compatibility with third-party WHOIS scripts requires testing.
- Compatibility with every IRC network is not guaranteed.

---

## mIRC Addon — v1.0.0

**Date:** 2026-12-12  
**Status:** Live Tested — Basic Integration

### Added

- Native mIRC Ban System dialog.
- Unified Global and Channel Ban management.
- Automatic nickname selection from the Nicklist.
- Optional Channel field for scope selection.
- Ban reason input.
- Configurable ban duration selection.
- Custom ban duration support.
- Permanent ban selection.
- Exact hostmask input for ban removal.
- Dynamic Global Ban and Channel Ban button.
- Nickname Ban button.
- Remove Ban button.
- Show Banlist button.
- Live ON/OFF toggle.
- Preview Mode.
- Configurable IRC connection profile.
- Configurable control channel.
- Connection and input validation.
- Dynamic channel menu labels.

### Nicklist Menu

- FFX Ban System

### Channel Menu

- Show Banlist (configured control channel)
- Show Ban System Dialog

### Changed During Development

- Replaced multiple administration popups with a
  unified native dialog.
- Removed individual action confirmation dialogs.
- Added direct Live/Preview switching inside the dialog.
- Extended channel menu availability to eligible channels
  on the configured IRC connection.
- Separated Banlist display from dialog activation.
- Enabled ban removal without a selected nickname.
- Integrated all Global and Channel Ban operations
  into the same interface.
- Added scope-dependent command routing.

### Fixed

- Incorrect duration validation.
- Invalid duration handling for predefined selections.
- Dialog behavior when no nickname is selected.
- Channel scope validation.
- Prevention of unintended Global Ban fallback.

### Testing

- Native dialog loading confirmed in mIRC.
- Nickname Ban creation and removal confirmed.
- Global Banlist display confirmed.
- Live Channel Host Ban confirmed.
- Native channel ban and kick enforcement confirmed.
- Channel Unban and MODE -b confirmed.
- Unified dialog buttons exercised in the live environment.

Not every combination of scope, duration and action
has been individually documented or verified.

---

## Historical Development

### 2005 Onwards

Further development and expansion by FireFoX.

The original GlobalBan and ChannelBan scripts continued
to evolve through modifications and additional features.

### Subsequent Legacy Development

GlobalBan modifications and enhancements by Desolator.

The exact dates and attribution of individual historical
features are not fully documented.

### Circa 2002-2003 — Original Implementation

Original GlobalBan and ChannelBan scripts created by rmm,
according to the historical recollection of the project
maintainer.

The original implementations provided basic IRC ban
management functionality and formed the foundation
of the modern FFX Ban System.

No verified historical version numbers are available.

---

## Contributors

- rmm — Original Creator and Coder
- Desolator — Historical GlobalBan Contributor
- FireFoX — Historical Development and Modifications
- George (aka FireFoX) — Modern Revision and mIRC Addon
- FFX Projects — Maintenance

---

## License and Distribution

Public distribution clearance remains pending.

See LICENSE and CREDITS.md for further information.

---

**FFX PROJECTS | IRCHISTORY.EU — 2026**

*Preserving the past, building the future.*

*Where it all begun... IRC is still here.*
