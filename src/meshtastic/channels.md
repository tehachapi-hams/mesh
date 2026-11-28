# Channels

> [!WARNING]
> These Meshtastic notes may be out of date. Most local mesh activity is now
> on [MeshCore](../meshcore.md).

These are the channel settings we used on the Tehachapi Meshtastic network.

## QR Code

We used this QR code to import the settings into the Meshtastic app.

![Meshtastic channel setup QR code](../images/tehachapi-meshtastic-qrcode-20240821.png)

## Configuration Reference

- [Meshtastic channel documentation](https://meshtastic.org/docs/configuration/radio/channels/)

## Tehachapi Meshtastic Channels (Strongly Suggested To Start)

We suggested starting with these channels.

| Index | Channel | Default Role  |  Name        | Purpose                                    | Encryption Setting        | Last Change |
| :---: | :-----: | :-----------: | :----------: | :----------------------------------------: | :-----------------------: | :---------: |
|   0   |    1    |  `PRIMARY`    | `tm-pri`     | (telemetry) Open Network Channel           | `default` (aka `0x01`)    | 2024-08-21  |
|   1   |    2    |  `SECONDARY`  | `tm-gen`     | (chat) Open General Chat Channel           | `default` (aka `0x01`)    | 2024-08-21  |
|   2   |    3    |  User Defined | User defined | User Defined                               |                           |             |
|   3   |    4    |  User Defined | User defined | User Defined                               |                           |             |
|   4   |    5    |  User Defined | User defined | User Defined                               |                           |             |
|   5   |    6    |  User Defined | User defined | User Defined                               |                           |             |
|   6   |    7    |  User Defined | User defined | User Defined                               |                           |             |
|   7   |    8    |  User Defined | User defined | User Defined                               |                           | 2024-08-07  |

Use whatever primary channel suits you. We suggested starting with low
precision for shared positions. The
[Meshtastic guide to location sharing][location-sharing] explains how
to use a private primary channel. Nodes using `LONG_FAST` generally
relayed traffic even when their channel settings differed.

We used automatic replies on `tm-pri`, traceroute, and range tests to
check connectivity. We wanted to make it easy to join, so we used
Meshtastic's default key (`0x01`). The key was public. At the time,
we hadn't heard from an FCC regional director under §97.309(b).
The settings are recorded in this repository.

Set up channels in order. For example, you need channels 1 through 7 before
you can add channel 8.

## Carried Tehachapi Meshtastic Channels (Optional)

Nodes could also carry optional channels or channels from neighboring meshes.
We didn't expect amateur stations on the mesh to carry encrypted channels
whose keys weren't published.

| Index | Channel | Default Role  |  Name        | Purpose                                    | Encryption Setting  | Last Change |
| :---: | :-----: | :-----------: | :----------: | :----------------------------------------: | :-----------------: | :---------: |

[location-sharing]:
  <https://meshtastic.org/docs/configuration/tips/#not-sharing-your-location>
