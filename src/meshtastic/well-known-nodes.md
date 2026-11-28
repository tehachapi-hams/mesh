# Well Known Nodes

> [!WARNING]
> These Meshtastic notes may be out of date. Most local mesh activity is now
> on [MeshCore](../meshcore.md).

![Meshtastic node map, September 18, 2024](../images/tehachapi-meshtastic-map-20240918.jpg)

These are notes from the original deployment. We periodically updated
`dt01`, `av01`, and `rs04` from the beta channel. The firmware versions
below are what we recorded for this guide.

## Downtown Tehachapi

### `dt01` / `downtown-01`

A UPS backed up the downtown node. It usually reached about a mile
from a less-than-ideal antenna location.

- **Hardware:** [2019 LILYGO T-Beam T22 v1.1](https://meshtastic.org/docs/hardware/devices/tbeam/?t-beam=1.1)
- **Software:** [Meshtastic Firmware v2.4.2.5b45303](https://github.com/meshtastic/firmware/releases/tag/v2.4.2.5b45303)
- **Mode:** `CLIENT`

## Alpine Forest

### `av01` / `alpine-village-01`

The Alpine Village node ran near Indian Hills Campground on the southeast
side of Alpine Forest. It was generally stable with UPS backup. The
antenna sat low in a small valley, which limited coverage.

- **Hardware:** [2019 LILYGO T-Beam T22 v1.1](https://meshtastic.org/docs/hardware/devices/tbeam/?t-beam=1.1)
- **Software:** [Meshtastic Firmware v2.4.2.5b45303](https://github.com/meshtastic/firmware/releases/tag/v2.4.2.5b45303)
- **Mode:** `CLIENT`

### `rs04` / `rak-solar-04`

We ran `rs04` near Indian Hills Campground, also on the southeast side
of Alpine Forest.

- **Hardware:** [2024 RAK4631](https://meshtastic.org/docs/hardware/devices/rak/)
  - **Power:** Solar + 5 Ah battery
  - **Antenna:** External fiberglass
- **Software:** Close to [Meshtastic Firmware v2.4.2.5b45303](https://github.com/meshtastic/firmware/releases/tag/v2.4.2.5b45303).
- **Mode:** `CLIENT` (we considered using it as a `ROUTER` for the area)

### `rs01` / `rak-solar-01`

A few hundred feet above `rs04`, this node had a clear view of the west
side of Tehachapi Mountain.
I wanted to see how it did over the winter before making the installation
permanent.

- **Hardware:** [2024 RAK4631](https://meshtastic.org/docs/hardware/devices/rak/)
  - **Power:** Solar + 3 Ah battery
  - **Antenna:** Internal
- **Software:** Close to [Meshtastic Firmware v2.4.2.5b45303](https://github.com/meshtastic/firmware/releases/tag/v2.4.2.5b45303).
- **Mode:** `CLIENT`

## ~~Jury Ranch~~

### ~~`jr01` / `jury-ranch-01`~~ **Currently Offline** (replacements ready for deployment)

When it was online, this Jury Ranch node bridged the ridgelines between
the east and west sides of Tehachapi Valley. The valley relied on it for
that connection.

- **Hardware:** [2024 RAK4631](https://meshtastic.org/docs/hardware/devices/rak/)
  - **Power:** Solar + 3 Ah battery
  - **Antenna:** Internal
- **Software:** Close to [Meshtastic Firmware v2.4.2.5b45303](https://github.com/meshtastic/firmware/releases/tag/v2.4.2.5b45303).
- **Mode:** `CLIENT` (we planned to switch it to `ROUTER` or `REPEATER`)
- **Formerly Known As:** `rs03` / `rak-solar-03`
