# Community Mesh Settings

Connect your phone or computer to a radio running MeshCore companion
firmware. Open the custom radio settings in your app and enter these values.

| Radio setting | Tehachapi value |
| --- | --- |
| Frequency | 910.525 MHz |
| Bandwidth | 62.5 kHz |
| Spreading factor | 7 (SF7) |
| Coding rate | 4/5 (5 in the CLI) |

If you're configuring a repeater, room server, or sensor through its CLI, use
the command below and reboot the node to apply the change.
[MeshCore CLI reference](https://docs.meshcore.io/cli_commands/)

```text
set radio 910.525,62.5,7,5
```

## Maps (externally hosted and manged)

> [!WARNING]
> These are externally hosted and managed services.

- [waev - tehachapi](https://waev.app/#/live-map/@35.09605,-118.59436,10.41z)
- [wcmesh - central valley](https://livemap.wcmesh.com/centralvalley/)

**More details about the local network are coming soon.**
