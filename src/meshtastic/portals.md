# Portals

> [!WARNING]
> These Meshtastic notes may be out of date. Most local mesh activity is now
> on [MeshCore](../meshcore.md).

## MQTT Portals

I kept the MQTT server private. Running a public server would have taken
time, and I would have considered it if enough internet-connected nodes
could use it.

### `downtown-01` <--> `alpine-village-01`

A private MQTT server bridged these two nodes. Each one rebroadcast traffic
heard by the other, connecting Alpine Forest and downtown Tehachapi.

When `jr-01` came online, it provided another route. The MQTT link could
still carry traffic over the high-speed fiber connection between the two areas.
