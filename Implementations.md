**This wiki tracks known implementations of QUIC**

# Libraries
Name | Language | QUIC version(s) |Description 
--- | --- | --- | --- 
[goquic](https://github.com/devsisters/goquic) | Go | 25 - 34 |Go wrapper around libquic.
[libquic](https://github.com/devsisters/libquic) | C++ |25 - 34 | Library extracted from the Chromium sources.
[proto-quic](https://github.com/google/proto-quic) | C++ | 25 - 34|  Library extracted from the Chromium sources.
[quic-go](https://github.com/lucas-clemente/quic-go) | Go | 30 -32 | Go server library

# Clients
Name | Description 
--- | --- 
[Chrome](https://www.google.com/chrome/) | Web browser from Google
[Toy client](https://www.chromium.org/quic/playing-with-quic) | Toy client available in the Chromium sources
[Opera](http://www.opera.com/) | The Opera web browser

# Servers
Name | Description 
--- | --- 
[Caddy](https://github.com/mholt/caddy/wiki/QUIC) | Go-based server that uses quic-go for QUIC support
[quic-go](https://github.com/lucas-clemente/quic-go) | Example server
[Toy server](https://www.chromium.org/quic/playing-with-quic) | Toy server available in the Chromium sources

# Tools
Name | Description 
--- | --- 
[chrome-quic-log-parser](https://github.com/gstylianou8/chrome-quic-log-parser) | A module for parsing the output of Chrome's QUIC net-internals and turning it into a timeline visualisation
[Wireshark QUIC dissector](https://www.wireshark.org/docs/dfref/q/quic.html) | The Wireshark network traffic analyser	