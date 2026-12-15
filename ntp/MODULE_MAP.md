# Module map

## Capabilities

| Capability | Public API | Verified target |
| --- | --- | --- |
| SNTPv4 request encoding | `ntp_request` | windows-x64 |
| Response validation and offset | `parse_response` | windows-x64 |

Public import: `ntp`; install with `daomai install tigr_ntp`. Direct
dependencies: none.

## Scope

The module implements the NTP/SNTPv4 wire packet and the four-timestamp
calculation from RFC 5905. Networking and clock sampling remain with callers.

## Upstream references

- `beevik/ntp`, BSD-2-Clause: packet fields, response validation and client
  timestamp conventions.
- `vpetrigo/sntpc`, dual MIT/Apache-2.0: network-agnostic SNTP result shape
  and RFC 5905 offset/delay behavior.
- RFC 5905, normative protocol specification.

No upstream source was copied; the Tigr implementation uses integer byte lists.
