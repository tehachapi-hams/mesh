# Spectrum Management

We expect interference between local stations in Tehachapi Valley to be rare.
When operators agree on a way to limit interference, they can record it here.
These agreements are completely informal.

## 900 MHz

HaLow users should leave as much frequency separation as practical from local
mesh channels. The tables use nominal channel ranges. Channels with a shared
edge count as adjacent. [U.S. HaLow channel plan][halow-plan]

### MeshCore

The local MeshCore channel uses 910.525 MHz with a 62.5 kHz bandwidth.
[Community Mesh Settings][meshcore-settings]

| HaLow width | U.S. channels clear of MeshCore | Overlapping channel |
| --- | --- | --- |
| 1 MHz | Odd channels 1–15 and 19–51 | 17 (910–911 MHz) |
| 2 MHz | 2, 6, 10, 14, 22, 26, 30, 34, 38, 42, 46, 50 | 18 (910–912 MHz) |
| 4 MHz | 8, 24, 32, 40, 48 | 16 (908–912 MHz) |
| 8 MHz | 28 (912–920 MHz), 44 (920–928 MHz) | 12 (904–912 MHz) |
| 16 MHz | — | 20 (904–920 MHz) |

### Meshtastic

Most local mesh activity has moved to MeshCore, so **Meshtastic overlap is a
lower priority for HaLow planning in Tehachapi.**

- [Tehachapi Meshtastic][local-meshtastic] uses U.S. `LONG_FAST` (250 kHz) with
  the `tm-pri` primary channel and automatic slot selection. That puts the
  radio on slot 63 at 917.625 MHz. Secondary channels such as `tm-gen` share
  that frequency.
- Stock U.S. Long Fast uses slot 20 at 906.875 MHz (250 kHz). Long Turbo uses
  slot 14 at 908.750 MHz (500 kHz) and is selected when the U.S. region is first
  set from the device screen on firmware 2.8.
  - [Meshtastic defaults][meshtastic-defaults]
  - [Preset bandwidths][meshtastic-presets]

| HaLow width | Tehachapi Meshtastic overlap | Stock Long Fast overlap | Stock Long Turbo overlap |
| --- | --- | --- | --- |
| 1 MHz | 31 (917–918 MHz) | 9 (906–907 MHz) | 13 (908–909 MHz) |
| 2 MHz | 30 (916–918 MHz) | 10 (906–908 MHz) | 14 (908–910 MHz) |
| 4 MHz | 32 (916–920 MHz) | 8 (904–908 MHz) | 16 (908–912 MHz) |
| 8 MHz | 28 (912–920 MHz) | 12 (904–912 MHz) | 12 (904–912 MHz) |
| 16 MHz | 20 (904–920 MHz) | 20 (904–920 MHz) | 20 (904–920 MHz) |

[halow-plan]: https://wifivitae.com/wp-content/uploads/2024/08/WiCo-IoT.pdf#page=24
[meshcore-settings]: meshcore/community-mesh-settings.md
[local-meshtastic]: meshtastic/channels.md#qr-code
[meshtastic-defaults]: https://meshtastic.org/docs/getting-started/joining-your-local-mesh/
[meshtastic-presets]: https://meshtastic.org/docs/overview/radio-settings/#presets
