# SPC FlexC for Home Assistant

Connect a **Vanderbilt SPC** intrusion alarm panel straight to Home Assistant, with no extra
hardware. SPC was formerly sold as Siemens SPC; Vanderbilt is now part of ACRE.

The panel talks to Home Assistant over **FlexC**, its own encrypted IP reporting protocol. You
set Home Assistant up on the panel as a FlexC receiver, and the panel connects to it by itself.
Everything stays on your local network.

This is not the same as the built-in [SPC integration](https://www.home-assistant.io/integrations/spc/),
which needs Vanderbilt's *SPC Web Gateway*. This integration does not use or need that gateway.

## Features

- **Alarm panel** per area: arm away (full set), arm home (part set A), arm night (part set B)
  and disarm. Optionally force arming and require a code in Home Assistant.
- **Binary sensors** per zone: door, motion, smoke and so on, from the zone type or name (see
  [docs/zones.md](docs/zones.md)). There is also a problem sensor per zone (disabled by default).
- **Switches** for the panel's outputs (mapping gates). Zone inhibit and isolate switches are
  disabled by default.
- **Locks** for doors: lock, normal mode and open.
- **Sensors:** battery and aux voltage, aux current, mains frequency, door status and the last
  event.
- **Button:** clear alerts.
- **Diagnostics:** whether the panel is connected.
- **Events:** every panel event is fired on the event bus as `spc_flexc_event`, with fields
  such as `ev_desc`, `sia_code`, `zone_id`, `zone_name`, `area_id` and `user_name`, for use in
  automations.

The panel pushes its events as they happen, and the integration also reads the full state every
30 seconds (adjustable).

## Requirements

- A Vanderbilt SPC panel with FlexC (Communications → FlexC in its web interface).
- Engineer access to the panel's web interface, to set up the receiver.
- The panel must be able to reach Home Assistant on a TCP port (52000 by default) on your
  network.

## Installation

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=henrikekblad&repository=spc-flexc-home-assistant&category=integration)

1. In HACS, add this repository as a custom repository (category *Integration*), or use the button
   above.
2. Install **SPC FlexC** and restart Home Assistant.

> [!NOTE]
> Another, independent FlexC integration, [minimicro34/ha-spc-flexc](https://github.com/minimicro34/ha-spc-flexc),
> is in the HACS default list. Both install into `custom_components/spc_flexc`, so only one of
> them can be installed at a time.

## Setup

1. Set up the panel as described in [docs/panel-setup.md](docs/panel-setup.md): a user for Home
   Assistant, an event profile, and a FlexC receiver pointing at Home Assistant with a fixed
   encryption key.
2. In Home Assistant, go to **Settings → Devices & services → Add integration → SPC FlexC** (or use
   the button below) and enter the values you set on the panel:
   - the port,
   - the encryption key,
   - the SPT account code,
   - the RCT ID,
   - the panel user's name and web password (or the command profile's user, see the setup guide).

   [![Open your Home Assistant instance and start setting up SPC FlexC.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=spc_flexc)

3. Home Assistant opens the port and waits for the panel to connect. Once the panel has
   answered, the integration is added.

To change any of these values later, use **Reconfigure**. If the panel stops accepting the user
(for example after its password was changed), Home Assistant asks you to sign in again.

## Compatibility

| Panel | Firmware | Status |
|---|---|---|
| SPC5300 | 3.13.7 | tested |
| Other SPC4000/5000/6000 models | with FlexC | expected to work, not yet tested |

Reports for other models and firmware versions are welcome as issues.

## Security

An alarm panel is security equipment, so it is worth being clear about what this integration does
and how to set it up safely.

**What the integration does on the panel.** It reads the state of areas, zones, doors and
outputs, and receives the events the panel sends. Commands are only the ones a panel user can give
in the panel's own web interface: arm and disarm, outputs, doors, zone inhibit and isolate, and
clear alerts. It never changes the panel's configuration, users or firmware, and every command
runs with the rights of the panel user you set up for Home Assistant.

**Recommended setup:**

- **Think about the panel user's rights.** The setup guide uses the *Manager* user profile, which
  covers everything Home Assistant offers. A profile with fewer rights limits what Home Assistant
  can do on the panel (not every profile has been tested; please report what works). If the
  user may not read outputs, areas, zones or doors, the integration still starts and leaves that
  part out (an info line in the log says which); a command the user has no rights for fails with
  an error in Home Assistant. The user must be able to read the panel summary.
- **Use a random encryption key** for the FlexC receiver, as long as the panel allows, and don't
  reuse it elsewhere.
- **Keep the panel on its own network segment** (a VLAN or separate network), with no access from
  the internet. Only Home Assistant needs to reach it, and only on the FlexC port.
- **Don't forward the FlexC port** (52000 by default) from the internet, and allow it in your
  firewall from the panel's address only.
- **Protect Home Assistant itself** (strong passwords, two-factor sign-in, a code for arming and
  disarming in the integration's options): anyone who can control Home Assistant can control
  what the panel user is allowed to do.
- **Keep the panel's firmware up to date** from the manufacturer.

**Reporting a vulnerability:** see [SECURITY.md](SECURITY.md).

## How it works

FlexC is the IP reporting protocol SPC panels use to send events to, and take commands from, a
receiving station. Vanderbilt does not publish a specification for it. This integration
implements the receiving side of the protocol from scratch, in Python, so that Home Assistant
can work with panels its users own. It contains no code, keys or certificates from any other
product. The only fixed value it shares with other FlexC implementations is the protocol's
initialization vector, which every receiver must use to talk to a panel. The encryption key is
the one you choose and enter on the panel.

## Disclaimer

This is an independent project, not affiliated with or endorsed by Vanderbilt, ACRE or Siemens.
It was written for interoperability with equipment the author owns. An alarm system protects
people and property: test the integration carefully, and do not rely on it as your only way of
being alerted.

## License

MIT
