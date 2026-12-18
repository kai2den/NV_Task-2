# NV ProjectLab Cybersecurity - Task 2

This repository has my screenshots and notes for Task 2 (Network Traffic Analysis), done on CachyOS with Wireshark and a local OWASP Juice Shop Docker container. The goal was to capture real network traffic, spot common protocols, pull an unencrypted login out of HTTP, and compare it with encrypted HTTPS.

## 1. Unencrypted HTTP login (OWASP Juice Shop)

I captured packets on the `docker0` bridge interface while logging into my local Juice Shop container on port `3000`. Frames 1 to 3 show the TCP three-way handshake (`SYN`, `SYN, ACK`, `ACK`) between `172.17.0.1` and `172.17.0.2`.

Right after the handshake, frame 4 contains the `POST /rest/user/login HTTP/1.1` request. Because the app runs over plain HTTP, the entire JSON body is readable inside Wireshark. Both the email (`1234@gmail.com`) and the password (`1234Test@`) show up in plain text in the packet details pane, along with the request headers and cookies.

[NV_Task-2/screenshots/Screenshot_20261218_171800.jpg]

## 2. Protocol check on wlan0

To look at normal network traffic, I captured on `wlan0` while running `ping -c 2 8.8.8.8`, `getent hosts example.com`, and `curl -I https://example.com`. Filtering with `dns || icmp || tls` makes it easy to separate the protocols in the same capture.

Frames 44 to 49 are ICMP echo requests and replies between `192.168.100.125` and `8.8.8.8`. Frames 50 to 53 are DNS queries sent to `192.168.100.1` asking for the `AAAA` and `A` records of `example.com`. After that, frames 58 to 79 show a `TLSv1.3` connection between `192.168.100.125` and `104.28.23.154`, starting with the Client Hello (`SNI=example.com`) and Server Hello before moving into Application Data.

[NV_Task-2/screenshots/Screenshot_20261218_173452.jpg]

## 3. Encrypted HTTPS stream

Opening **Follow -> TCP Stream** (`tcp.stream eq 0`) on the `example.com` connection gives a clear comparison against the Juice Shop login. The domain name appears briefly in the initial handshake, and then the rest of the 6,518-byte conversation turns into unreadable binary data.

[NV_Task-2/screenshots/Screenshot_20261218_173711.jpg]

## Why HTTPS matters

The Juice Shop capture makes the problem with plain HTTP obvious. Passwords, cookies, and JSON payloads cross the network as readable text, so anyone sitting on the same Wi-Fi or router can record them without breaking any encryption.

HTTPS runs HTTP inside TLS instead. Once the handshake finishes, the body, headers, and cookies are encrypted so passive sniffing only catches gibberish. TLS also prevents someone on the path from quietly modifying the response and lets the browser check the server's certificate to confirm it is actually talking to the right site.
