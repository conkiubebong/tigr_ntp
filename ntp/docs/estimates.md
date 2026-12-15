# Validation and estimates

Responses must be NTP version 3 or 4, server/broadcast mode, stratum 1 through
15, and must contain a non-zero transmit timestamp. The result uses:

`delay = (t4 - t1) - (t3 - t2)`

`offset = ((t2 - t1) + (t3 - t4)) / 2`

where `t1`/`t4` are client send/receive and `t2`/`t3` are server receive/send.
