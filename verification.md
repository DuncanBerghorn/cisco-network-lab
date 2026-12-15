# Cisco routing and access control in Packet Tracer — verification

| Check | Observed result |
|---|---|
| Internal traffic | Six out of six hosts reached the home office. |
| Return path | Traffic flowed back to the internal side. |
| Outside test | The ping timed out. |
| Matching deny counter | 1 before the repeat, 2 afterward. |

For a repeat test, isolate the traffic and record the same rule on the same router both times. A successful test here only verifies the tested paths.
