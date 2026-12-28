# Wireshark Website-Traffic Analysis

## Objective
Inspect an authorised website visit and identify DNS resolution, TCP connection establishment, and web application traffic.

## Display filters
- `dns` — DNS queries and responses.
- `tcp.flags.syn == 1 && tcp.flags.ack == 0` — initial TCP SYN packets.
- `tcp.flags.syn == 1 && tcp.flags.ack == 1` — SYN-ACK packets.
- `tcp` — TCP packets.
- `http.request` — readable HTTP requests when plaintext HTTP is present.
- `tls` — TLS traffic.
- `tcp.port == 443` — TCP traffic using HTTPS port 443.

## Explanation
1. DNS: the client asks a configured resolver to resolve a hostname. The response may contain an IPv4 A record or IPv6 AAAA record.
2. TCP three-way handshake: the client sends SYN, the server replies SYN-ACK, and the client sends ACK. This establishes a TCP connection.
3. HTTP: for plaintext HTTP, the request may expose the method, host, URI and headers.
4. HTTPS: HTTP content is encrypted inside TLS, so readable HTTP request details normally do not appear in an ordinary capture. A TLS connection can still reveal network-level metadata.

## Evidence handling
Place the original, genuine `.pcap` or `.pcapng` capture in this folder. Do not create a substitute capture and present it as the original practical evidence. Add screenshots showing the relevant filters and selected packets in `../evidence/`.
