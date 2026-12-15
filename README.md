# tigr_ntp

Sans-IO NTP/SNTPv4 packet codec with RFC 5905 clock-offset and round-trip
delay estimates. It does not open sockets or read the local clock.

## Install

```powershell
daomai install tigr_ntp
```

## Quick start

```tigr
from ntp import ntp_request, parse_response

request = ntp_request()
result = parse_response(response, sent_seconds, sent_fraction, recv_seconds, recv_fraction)
if result.ok:
    print(result.offset_seconds)
```

See [the documentation](ntp/docs/README.md).

## Install

```sh
daomai install tigr_ntp
```

## Import

```python
import ntp
```

## Origin

github.com/beevik/ntp (BSD-2-Clause) and vpetrigo/sntpc (MIT/Apache-2.0)
