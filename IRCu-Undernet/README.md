# FFX XLogin v2.0.0

![Version](https://img.shields.io/badge/Version-2.0.0-orange)
![Eggdrop](https://img.shields.io/badge/Eggdrop-1.10.x-blue)
![Tcl](https://img.shields.io/badge/Tcl-8.6%2B-blue)
![Platform](https://img.shields.io/badge/Platform-IRC-green)
![Status](https://img.shields.io/badge/Status-Testing-yellow)

Automatic GNUWorld X authentication for Eggdrop bots
running on Undernet and compatible IRCu-based networks.

Developed by **FireFoX — FFX Projects**.

> Preserving the past, building the future.

---

## Available Editions

| Feature | Standard | OPER |
|---|---|---|
| Automatic GNUWorld X Login | Yes | Yes |
| Automatic IRC Operator Login | No | Yes |
| Configurable User Modes | Yes | Yes |
| Reconnect Support | Yes | Yes |
| Integrated Configuration | Yes | Yes |
| Network Validation | Yes | Yes |
| Input Validation | Yes | Yes |
| Duplicate Request Protection | Yes | Yes |
| Namespace Isolation | Yes | Yes |
| Rehash-safe Bindings | Yes | Yes |
| OPER Response Detection | No | Yes |
| External Dependencies | None | None |

### Standard Edition

File: [xlogin.tcl](xlogin.tcl)

Designed for regular Eggdrop bots that require automatic
authentication with GNUWorld X services.

### OPER Edition

File: [xlogin-oper.tcl](xlogin-oper.tcl)

Designed for authorized Eggdrop bots with an IRC Operator
account configured on the IRC server.

**Load only one edition per bot.**

---

## Requirements

- Eggdrop 1.10.x (target version)
- Tcl 8.6 or newer (target version)
- An IRC network running compatible GNUWorld X services
- A valid X Service account
- A valid O:Line for the OPER Edition only

No additional Tcl packages are required.

---

## Installation

1. Download your preferred edition.
2. Place the Tcl file inside your Eggdrop scripts directory.
3. Open the Tcl file using a text editor.
4. Locate the START CONFIGURATION section.
5. Enter your network and account credentials.
6. Save the file.
7. Add the appropriate source command to eggdrop.conf.
8. Restart your Eggdrop bot.

### Standard Edition

```tcl
source scripts/xlogin.tcl
```

### OPER Edition

```tcl
source scripts/xlogin-oper.tcl
```

Do not load both editions simultaneously.
Restart the bot when switching between editions.

---

## Configuration

All configuration options are integrated into the Tcl file.

You only need to edit the section located between:

    START CONFIGURATION
    END CONFIGURATION

### Standard Configuration

```tcl
variable network {Undernet}
variable service {x@channels.undernet.org}
variable username {YOUR_USERNAME}
variable password {YOUR_PASSWORD}
variable modes {+wx}
```

### OPER Configuration

```tcl
variable network {Undernet}
variable service {x@channels.undernet.org}
variable username {YOUR_USERNAME}
variable password {YOUR_PASSWORD}
variable modes {+wx}

variable opername {YOUR_OPERNAME}
variable operpassword {YOUR_OPERPASSWORD}
```

### Configuration Reference

| Parameter | Description |
|---|---|
| network | Network name defined in eggdrop.conf |
| service | GNUWorld X Service address |
| username | X Service account username |
| password | X Service account password |
| modes | User modes requested after the login command |
| opername | IRC Operator account name |
| operpassword | IRC Operator account password |

The network name must match the network configured
in Eggdrop.

The OPER parameters are available only in the OPER Edition.

To disable automatic user mode requests, use:

```tcl
variable modes {}
```

User mode availability depends on the IRC network.

Credentials must be valid single IRC parameters without
spaces or control characters. Tcl-special characters may
require appropriate Tcl escaping.

---

## Custom IRC Networks

XLogin is not limited to Undernet.

For example, a compatible private IRC network could use:

```tcl
variable network {ExampleNet}
variable service {x@services.example.net}
```

The configured service must support the GNUWorld
LOGIN command.

Authentication behavior and user modes may differ
between IRC networks and IRC daemon implementations.

---

## How It Works

When Eggdrop establishes an IRC server connection,
XLogin:

1. Validates its configuration.
2. Checks the configured network name.
3. Sends the GNUWorld X LOGIN command.
4. Requests the configured user modes.
5. Requests IRC Operator authentication, if using
   the OPER Edition.
6. Resets its connection state upon disconnection.

Authentication is requested once per connection.

The script automatically handles subsequent reconnects.

X authentication requests are not confirmation of successful
authentication. The script does not wait for an X success
response before requesting user modes or OPER.

---

## IRC Operator Response Detection

The OPER Edition handles the following IRC numerics:

| Numeric | Description |
|---|---|
| 381 | Successful IRC Operator authentication |
| 464 | Password mismatch |
| 491 | No matching O:Line |

These responses are logged when an OPER request is pending.

Other server-specific responses may not be recognized.

---

## Example Partyline Output

### Standard Edition

```text
FFX Projects: XLogin Standard v2.0.0 Loaded.
FFX XLogin: Authentication requested.
FFX XLogin: User modes requested (+wx).
```

### OPER Edition

```text
FFX Projects: XLogin OPER v2.0.0 Loaded.
FFX XLogin: Authentication requested.
FFX XLogin: User modes requested (+wx).
FFX XLogin: IRC Operator authentication requested.
FFX XLogin: IRC Operator authentication successful.
```

---

## Security Recommendations

- Use an encrypted IRC connection (TLS).
- Enable server certificate verification.
- Never publish configured scripts containing passwords.
- Use dedicated bot accounts.
- Apply the principle of least privilege.
- Restrict IRC Operator permissions.
- Avoid raw outgoing IRC logging that may expose passwords.
- Protect your configured Tcl files with restrictive
  filesystem permissions.

Example Linux permissions:

```bash
chmod 600 scripts/xlogin.tcl
```

Or, for the OPER Edition:

```bash
chmod 600 scripts/xlogin-oper.tcl
```

Ensure that the Eggdrop runtime user owns or can read
the configured script.

The script stores credentials as plaintext in its local
configuration section. It does not encrypt passwords
at rest.

Always keep a clean, unconfigured copy for public
distribution.

---

## Compatibility

| Component | Target |
|---|---|
| Eggdrop | 1.10.x |
| Tcl | 8.6+ |
| IRC Services | GNUWorld X |
| IRC Network | Undernet / compatible networks |
| IRC Daemon | IRCu / compatible implementations |

Live compatibility testing is pending for this release.

---

## Version History

### Version 2.0.0 - December 2026

- First GitHub edition.
- Standard and OPER variants.
- Integrated configuration section.
- Namespace-based architecture.
- Network and input validation.
- Automatic reconnect support.
- Duplicate authentication request protection.
- Rehash-safe event bindings.
- IRC Operator response detection.
- Improved documentation and security recommendations.

---

## Author

**FireFoX**

Independent Developer  
FFX Projects

- Website: https://ffxprojects.site
- GitHub: https://github.com/FFXProjects
- IRC History: https://irchistory.eu

---

## Support

Bug reports, compatibility feedback and feature
suggestions are welcome.

Please remove all passwords, authentication tokens
and sensitive information before submitting any logs
or configuration examples.

---

## License

Copyright (c) 2026 FireFoX - FFX Projects.

License selection is pending.

---

**FFX Projects**

*Preserving the past, building the future.*
