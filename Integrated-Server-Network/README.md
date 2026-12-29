[← Network servers](../) · Cisco Packet Tracer · Lab 06

# Integrated Server Network

Four PCs start without static addresses. Their DHCP server sits across a router, on the same LAN as DNS, web, FTP and mail. This lab follows a client from its first lease to a working application, then takes the server link down to isolate a routing failure.

## 01 · Build two LANs

Use copper straight-through cables. Connect PC0–PC3 to Switch0 and five Server-PT devices to Switch1. Connect the two 2950-24 switches to separate interfaces on a Cisco 2911. The router links start red.

![Initial topology with the router interfaces down](images/01-integrated-server-setup.webp)

## 02 · Bring up the router

On Router0, open **CLI**. The hostname in the console will change to R1.

```text
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
end
write memory
show ip interface brief
show ip route
```

Check that both interfaces are **up/up**. R1 learns both directly connected networks when the interfaces come up.

![R1 interfaces and their gateway addresses](images/02-router-configuration.webp)

## 03 · Assign static server addresses

On each server, open **Desktop → IP Configuration → Static**. Use mask `255.255.255.0`, gateway `192.168.20.1` and DNS `192.168.20.3`. The gateway gives servers a return path to the client LAN.

| Server | IPv4 | Role |
|---|---|---|
| DHCP | 192.168.20.2 | Lease addresses to the client LAN |
| DNS | 192.168.20.3 | Resolve local names |
| Web | 192.168.20.4 | Serve HTTP and HTTPS |
| FTP | 192.168.20.5 | Provide file access |
| Mail | 192.168.20.6 | Accept and retrieve mail |

![Static configuration on the DHCP server](images/03-server-ip-configuration.webp)

## 04–06 · Relay DHCP across R1

**04.** On DHCP-SERVER, enable **Services → DHCP**. Add a pool named `CLIENT-LAN` with gateway `192.168.10.1`, DNS `192.168.20.3`, mask `255.255.255.0` and 100 users. For this build, start at `192.168.10.10` to allocate through `192.168.10.109`.

![CLIENT-LAN pool with a 100-client limit](images/04-dhcp-pool.webp)

**05.** A new client broadcasts its initial request. Configure the relay on the interface that receives that broadcast. R1 forwards the request to the DHCP server and identifies the client subnet so the server can select the right pool.

```text
enable
configure terminal
interface GigabitEthernet0/0
 ip helper-address 192.168.20.2
end
write memory
show ip interface GigabitEthernet0/0
```

![Helper address configured on the client-facing interface](images/05-dhcp-relay.webp)

**06.** Select **Desktop → IP Configuration → DHCP** on each PC. PC3 received `192.168.10.13/24` with gateway `192.168.10.1` and DNS `192.168.20.3`. Lease order may vary.

![PC3 receives its address and DNS settings](images/06-dhcp-client-allocation.webp)

## 07–09 · Test routing before DNS

**07.** On PC0, run `ping 192.168.20.4`. A reply confirms the web server is reachable by IP before any hostname is involved.

![PC0 reaches the web server across R1](images/07-inter-network-connectivity.webp)

**08.** Enable **Services → DNS** and add these A records. Use the FTP spelling below, which matches the successful client lookup.

| Name | Address |
|---|---|
| www.nullphantom.test | 192.168.20.4 |
| ftp.nullphantom.test | 192.168.20.5 |
| mail.nullphantom.test | 192.168.20.6 |

![Server records for web, FTP and mail](images/08-dns-records.webp)

**09.** In the PC0 command prompt, compare each answer with the table. The resolver should be `192.168.20.3`.

```text
nslookup www.nullphantom.test
nslookup ftp.nullphantom.test
nslookup mail.nullphantom.test
```

![PC0 queries the local DNS server](images/09-dns-resolution.webp)

## 10–11 · Serve the same page over HTTP and HTTPS

**10.** On WEB-SERVER, turn on HTTP and HTTPS under **Services → HTTP**. Edit the default page, paste the contents of [index.html](index.html) and save.

![NullPhantom page in the Packet Tracer editor](images/10-web-server-configuration.webp)

**11.** Open **Desktop → Web Browser**. Visit `http://www.nullphantom.test` on PC0 and `https://www.nullphantom.test` on PC1. Both browsers display the Integrated Server Network heading.

![PC0 and PC1 display the same page over different protocols](images/11-web-access-verification.webp)

![Mail server domain confirmed for the later email test](images/11b-mail-domain-confirmation.webp)

## 12–13 · Access FTP by name

**12.** On FTP-SERVER, enable **Services → FTP**. Create an `admin` account with a lab password and grant **List** for the directory test. On PC2, run `ftp ftp.nullphantom.test` and enter the credentials when prompted. The login detail below shows the server accepting the account.

![Detail from the PC2 session showing the FTP login response](images/12-ftp-configuration.webp)

**13.** At the FTP prompt, run `dir`. Check that the remote directory appears, then enter `quit`. This verifies login and listing. File transfers are covered in the [FTP lab](../FTP-Server/).

![PC2 lists the remote FTP directory](images/13-ftp-access-verification.webp)

## 14–16 · Deliver mail from PC0 to PC3

**14.** Enable SMTP and POP3 under **MAIL-SERVER → Services → EMAIL**. Enter `nullphantom.test` and click **Set**. Add `ayush` and `admin` with separate lab passwords.

![SMTP and POP3 with two local accounts](images/14-mail-server-configuration.webp)

**15.** Open **Desktop → Email** on each client. Use `mail.nullphantom.test` for both incoming and outgoing servers. Save the matching account password.

| PC | Email | Login |
|---|---|---|
| PC0 | ayush@nullphantom.test | ayush |
| PC3 | admin@nullphantom.test | admin |

![Both mail clients use the DNS hostname](images/15-mail-client-configuration.webp)

<details>
<summary>Troubleshooting “Server not found”</summary>

Check that the mail hostname resolves to `192.168.20.6`. Then confirm the server has applied the mailbox domain `nullphantom.test`. The hostname identifies the machine. The domain matches the part after @ in each email address.

</details>

**16.** Send **Integrated Network Test** from PC0 to `admin@nullphantom.test`. Click **Receive** on PC3. The subject appears in Admin’s inbox.

![PC3 receives the test message from Ayush](images/16-mail-delivery-verification.webp)

## 17–18 · Follow one ICMP request through R1

In **Simulation** mode, filter for ICMP. Ping `192.168.20.4` from the client holding `192.168.10.11`. Use **Capture/Forward** and open the router event. Compare the IPv4 TTL fields in the inbound and outbound tabs.

| 17 · Inbound | 18 · Outbound |
|---|---|
| ![Inbound TTL 128](images/17-router-inbound-packet.webp) | ![Outbound TTL 127](images/18-router-outbound-packet.webp) |

The ICMP identifier `0x0007` and sequence number `21` match. R1 forwards the same echo request, reducing TTL from **128 to 127**. Source `192.168.10.11` and destination `192.168.20.4` stay unchanged.

## 19 · Isolate a server-side link failure

In this simulation, return to **Realtime**. From R1’s privileged prompt (`R1#`), disable the server-facing interface.

```text
configure terminal
interface GigabitEthernet0/1
 shutdown
end
```

Repeat `ping 192.168.20.4` on PC0. The gateway at `192.168.10.1` reports **Destination host unreachable**. PC0 can still reach R1, but R1 has lost its directly connected path to the server LAN. Using an IP address rules out DNS as the cause of this test failure.

![R1 shuts down G0/1 and reports the destination unreachable](images/19-network-failure-testing.webp)

### Restore the lab

Run these commands from `R1#`, wait for **up/up**, then repeat the IP test and reload the website to verify recovery.

```text
configure terminal
interface GigabitEthernet0/1
 no shutdown
end
show ip interface brief
show ip route
```

[← Mail Server](../Mail-Server/) · [All six labs](../)
