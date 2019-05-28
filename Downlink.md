## Telemetry

| Information                               | Length (Bytes) |
|:------------------------------------------|:--:|
| Packet ID code: 0x10                      | 1  |
| Satellite callsign: "0PY0EFS"             | 7  |
| Packet flags                              | 2  |
| OBDH time                                 | 4  |
| OBDH status                               | 4  |
| IMU data                                  | 12 |
| OBDH misc                                 | 2  |
| Solar panels sensors                      | 12 |
| EPS misc                                  | 8  |
| Battery monitor                           | 21 |
| Temperatures                              | 21 |
| Energy level                              | 1  |

## Ping Answer

| Information                               | Length (Bytes) |
|:------------------------------------------|:-:|
| Packet ID code: 0x11                      | 1 |
| Satellite callsign: "0PY0EFS"             | 7 |
| Requester callsign (ASCII)                | 7 |

## Data Request Answer

| Information                               | Length (Bytes) |
|:------------------------------------------|:--:|
| Packet ID code: 0x12                      | 1  |
| Satellite callsign: "0PY0EFS"             | 7  |

## Message Broadcast

| Information                               | Length (Bytes) |
|:------------------------------------------|:--:|
| Packet ID code: 0x15                      | 1        |
| Satellite callsign: "0PY0EFS"             | 7        |
| Requester callsign (ASCII)                | 7        |
| Destination callsign (ASCII)              | 7        |
| Message (up to 38 ASCII characters)       | up to 38 |