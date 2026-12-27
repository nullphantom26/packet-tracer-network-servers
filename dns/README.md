[← Network servers](../README.md) · [Previous practical · DHCP](../dhcp/)

# DNS · From a hostname to a web page

**Why does PC0 ask 192.168.10.2 for a page hosted on 192.168.10.3?** The first server answers a DNS question. The second serves the page. Build both services, inspect a DNS query and test each part independently.

| Local hostname | DNS server | A record answer |
|---|---|---|
| `www.nullphantom.test` | `192.168.10.2` | `192.168.10.3` |

## 1 · Build the LAN

![A DNS server, a web server and two PCs connect to Switch0](images/01-topology.webp)

Start a new Packet Tracer project. Place two **Server-PT** devices, two **PC-PT** clients and one **2960-24TT** switch. Label the servers **DNS SERVER** and **WEB SERVER**. Use four copper straight-through cables to connect each device’s FastEthernet0 to a separate switch port. Wait for green links.

## 2 · Configure the servers

Open **Desktop → IP Configuration → Static** on each device. Use this wiring and addressing plan. All devices share the mask `255.255.255.0`. Leave the gateway at `0.0.0.0` because this LAN has no router.

| Device | Suggested switch port | IPv4 address | DNS server |
|---|---|---|---|
| DNS SERVER | Fa0/1 | 192.168.10.2 | 192.168.10.2 |
| WEB SERVER | Fa0/2 | 192.168.10.3 | 192.168.10.2 |
| PC0 | Fa0/3 | 192.168.10.10 | 192.168.10.2 |
| PC1 | Fa0/4 | 192.168.10.11 | 192.168.10.2 |

![DNS SERVER uses a fixed address of 192.168.10.2 with a 24-bit mask](images/02-server.webp)

On **WEB SERVER → Services → HTTP**, turn HTTP **On** and keep the default index page. The DNS record will point to this machine.

## 3 · Point the clients to the DNS server

Enter the PC0 and PC1 settings from the table. Each PC needs a unique address. Both use **192.168.10.2** in the DNS Server field.

![PC0 uses 192.168.10.10 and sends DNS requests to 192.168.10.2](images/03-client.webp)

## 4 · Add the A record

On **DNS SERVER → Services → DNS**, switch the service **On**. Enter `www.nullphantom.test` as the name, select **A Record**, enter `192.168.10.3` as the address and click **Add**. Check that the row appears. Enter only the hostname here. The browser uses the full URL later.

![A record mapping www.nullphantom.test to the web server at 192.168.10.3](images/04-record.webp)

## 5 · Separate name resolution from reachability

Open **PC0 → Desktop → Command Prompt**.

```text
nslookup www.nullphantom.test
ping www.nullphantom.test
```

![PC0 asks the DNS server at .2 and gets .3 as the answer before pinging the host](images/05-lookup.webp)

Read the two addresses in the lookup separately. The server line identifies **who answered** (.2). The address below the hostname identifies **where to connect** (.3). The ping checks whether that host answers ICMP.

## 6 · Open the website

In **Desktop → Web Browser**, enter `http://www.nullphantom.test` and click **Go**.

![The browser on WEB SERVER displays the Packet Tracer default page using the hostname](images/06-browser.webp)

This capture shows the browser on WEB SERVER itself. Repeat the test on PC0 to check HTTP access across the LAN. If the page fails, try `http://192.168.10.3` and compare the result with the lookup.

## 7 · Inspect the outbound DNS question

Select **Simulation → Edit Filters** and keep DNS visible. On PC1 run `nslookup www.nullphantom.test`. Step through **Capture/Forward**, open PC1’s outgoing event and select **Outbound PDU Details**.

![PC1 sends a DNS A query from UDP port 1025 to port 53](images/07-query.webp)

| Field | Captured value | Interpretation |
|---|---|---|
| UDP ports | 1025 → 53 | PC1 contacts the DNS service |
| QDCOUNT / ANCOUNT | 1 / 0 | One question and no answers yet |
| Type / Class | 1 / 1 | IPv4 A record, Internet class |
| Name | www.nullphantom.test | Hostname requested by PC1 |

## 8 · Trace the response

Advance to an incoming DNS event at PC1. Open **OSI Model → In Layers** and inspect layers 3 and 4.

![PC1 receives a DNS response from 192.168.10.2 on UDP destination port 1026](images/08-reply.webp)

The reply travels from `192.168.10.2:53` to `192.168.10.11:1026`. Notice that the previous query used port **1025**. These images illustrate separate lookups. To pair a request and response in your own run, check that the ports reverse and the DNS transaction ID matches.

## 9 · Diagnose an interrupted test

![PC0 interrupts a direct IP ping with Ctrl+C after one probe](images/09-interrupted.webp)

The direct IP test was stopped with Ctrl+C. One unanswered probe is inconclusive. Return to Realtime mode and let each check finish.

```text
ping 192.168.10.3
nslookup www.nullphantom.test
ping www.nullphantom.test
```

## 10 · Verify the final result

![PC0 resolves www.nullphantom.test to 192.168.10.3 and receives replies](images/10-retest.webp)

The final hostname test resolves to **192.168.10.3** and receives replies. Use the first failing check to decide what to inspect next.

| Symptom | Check next |
|---|---|
| Direct IP ping fails repeatedly | Link indicators, web server IP and subnet masks |
| IP works but lookup fails | Client DNS address, DNS service and record spelling |
| Lookup returns the wrong IP | A record address on DNS SERVER |
| Lookup works but the page fails by IP too | HTTP service and default page on WEB SERVER |

Save the working project as `DNS-Server.pkt`.
