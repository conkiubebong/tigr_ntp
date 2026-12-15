# Quick start

Build a request with `ntp_request`. Send it over UDP using the networking
module, record the four local/server timestamps, then call `parse_response`.
The parser is sans-IO and safe to use with arbitrary received byte buffers.
