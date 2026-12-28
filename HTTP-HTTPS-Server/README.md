[← Network servers](../README.md) · [Previous practical · DNS](../dns/) · [Page source](index.html)

# HTTP and HTTPS in Cisco Packet Tracer

**Can a browser reach a server even when the page fails to load?** Host a custom page, follow one TCP handshake and then turn off just the HTTP service to isolate the fault.

[Setup](#setup) · [TCP handshake](#tcp-handshake) · [Web traffic](#web-traffic) · [Service failure](#service-failure)

## Setup

### 01 · Connect the web server

![Two servers and two PCs connected to a Cisco 2960-24TT](images/01-web-server-setup.webp)

**Packet Tracer → Connections → Copper Straight-Through.** Connect FastEthernet0 on each Server-PT and PC-PT to a separate port on Switch0. Reuse the [DNS lab](../dns/) or enter the following example plan under **Desktop → IP Configuration → Static**.

| Device | Switch port | IPv4 address |
|---|---|---|
| DNS SERVER | Fa0/1 | 192.168.10.2 |
| WEB SERVER | Fa0/2 | 192.168.10.3 |
| PC0 | Fa0/3 | 192.168.10.10 |
| PC1 | Fa0/4 | 192.168.10.11 |

Use mask `255.255.255.0` and DNS server `192.168.10.2` on all four devices. No gateway is needed on this single LAN. On **DNS SERVER → Services → DNS**, turn DNS on and add an A record for `www.nullphantom.test` pointing to `192.168.10.3`.

### 02 · Enable both services

![HTTP and HTTPS are both on in the server’s HTTP panel](images/02-http-https-configuration.webp)

**WEB SERVER → Services → HTTP.** Set both **HTTP** and **HTTPS** to **On**. Locate the existing index.html in File Manager.

### 03 · Replace the default page

![The custom NullPhantom HTML in the Packet Tracer editor](images/03-custom-webpage.webp)

**File Manager → index.html → Edit.** Copy the contents of [index.html](index.html) into the editor, save and confirm the replacement. The NullPhantom heading makes it easy to distinguish your page from the default site.

### 04 · Check HTTP by name

![The web server’s own browser displays the NullPhantom page over HTTP](images/04-http-access.webp)

**WEB SERVER → Desktop → Web Browser.** Open `http://www.nullphantom.test`. Repeat on PC0 to test access over the LAN. If only the numeric URL works, check the DNS answer from **PC0 → Desktop → Command Prompt**.

```text
nslookup www.nullphantom.test
```

The answer should be the web server at .3. The DNS server itself is .2.

### 05 · Check HTTPS from PC1

![PC1 displays the same page at the HTTPS hostname](images/05-https-access.webp)

**PC1 → Desktop → Web Browser.** Open `https://www.nullphantom.test`. Check the URL and the page heading. The background color varies between the screenshots and does not identify the protocol.

## TCP handshake

Select **Simulation → Edit Filters** and enable TCP and HTTP. Open a fresh connection from PC0 to `http://192.168.10.3`. Use **Capture/Forward** and inspect the TCP fields at each endpoint. The numeric URL lets you focus on TCP without a DNS lookup.

### 06 · SYN

![Inbound SYN on WEB SERVER from PC0 port 1111 to TCP port 80](images/06-tcp-syn.webp)

**WEB SERVER → Inbound PDU Details → TCP.** PC0 opens the connection from `192.168.10.10:1111` to `192.168.10.3:80`. The SYN flag is set and the displayed sequence number is 0.

### 07 · SYN-ACK

![PC0 receives a SYN-ACK from server port 80 with acknowledgement 1](images/07-tcp-syn-ack.webp)

**PC0 → Inbound PDU Details → TCP.** The ports reverse to `80 → 1111`. The server acknowledges the client’s SYN with ACK number 1 and sends its own SYN with sequence number 0.

### 08 · ACK

![PC0 sends the final ACK with sequence and acknowledgement numbers both 1](images/08-tcp-ack.webp)

**PC0 → Outbound PDU Details → TCP.** Check `1111 → 80`, SEQ 1 and ACK 1. Each SYN consumes one sequence number. The client has now acknowledged the server’s SYN.

## Web traffic

### 09 · Inspect an HTTP request

![Switch0 forwards an HTTP request with readable Accept-Language and Accept headers](images/09-http-request.webp)

**Switch0 → Outbound PDU Details → HTTP REQUEST.** Scroll below TCP to find `Accept-Language: en-us` and `Accept: */*`. This capture uses client port 1113, a different connection from the handshake above.

### 10 · Follow traffic back to PC0

![PC0 renders the custom page while Switch0 forwards traffic from port 80 to 1114](images/10-http-response.webp)

**Switch0 → Outbound PDU Details → IP and TCP.** Read the return direction from `192.168.10.3:80` to `192.168.10.10:1114`. The page is visible, but the HTTP status line is outside the capture. To pair a response with step 09, find the return packet addressed to port **1113** in that same run.

### 11 · Compare the HTTPS connection

![PC1 sends a TCP SYN from port 1026 to the web server on port 443](images/11-https-traffic.webp)

**PC1 → Web Browser →** `https://192.168.10.3`. In Simulation mode, open **PC1 → Outbound PDU Details → TCP**. Compare destination port **443** with **80** in step 06. This image shows the opening SYN. It does not show a TLS handshake, certificate validation or encrypted application data.

## Service failure

### 12 · Isolate the web service

![PC0 reports Server Reset Connection for the HTTP URL using the server IP](images/12-service-failure.webp)

**WEB SERVER → Services → HTTP.** To reproduce a service outage, turn only HTTP **Off** and leave HTTPS **On**. Return to Realtime mode. On PC0 open a fresh browser session and compare the following checks.

| Check | What it tells you |
|---|---|
| `http://192.168.10.3` | Tests HTTP directly, bypassing DNS. The captured browser reports “Server Reset Connection.” |
| `https://192.168.10.3` | Checks whether the other service still responds. |
| `nslookup www.nullphantom.test` | Checks whether the name still resolves to .3 independently of HTTP. |

A reset alone does not establish which setting caused it. Turn HTTP **On** again and retry the same numeric HTTP URL. If the page returns after that single change, you have isolated the service setting. Save your project as `HTTP-HTTPS-Server.pkt`.
