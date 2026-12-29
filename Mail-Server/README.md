[← Network servers](../) · Cisco Packet Tracer · Lab 05

# Mail Server with SMTP and POP3

**Can a message reach the server while the recipient cannot retrieve it?** Build a two-user mail system, trace the TCP connections behind **Send** and **Receive**, then interrupt POP3 and check what arrives after recovery.

## 1. Build the LAN

Connect a Server-PT and two PC-PT devices to separate FastEthernet ports on a 2950-24 switch using copper straight-through cables. Label the clients **Ayush** and **Admin**.

![Mail server and two clients connected to Switch0](images/01-mail-server-setup.webp)

## 2. Configure addresses and mailboxes

Open **Desktop → IP Configuration → Static** on each endpoint. Use the addresses observed in the packet captures below. A mask of `255.255.255.0` works for this single LAN. Both clients use the server IP directly, so this exercise needs no gateway or DNS server.

| Device | IPv4 address | Mailbox |
|---|---|---|
| MAIL SERVER | 192.168.10.2 | Hosts nullphantom.test |
| Ayush | 192.168.10.10 | ayush@nullphantom.test |
| Admin | 192.168.10.11 | admin@nullphantom.test |

On **MAIL SERVER → Services → EMAIL**, turn on **SMTP** and **POP3**. Enter `nullphantom.test` under **Domain Name** and click **Set**.

![EMAIL panel showing both services enabled and the local domain](images/02-mail-server-ip.webp)

Under **User Setup**, create each user with a separate lab password and click **+**. Use consistent spelling and case on both ends. The server screenshot shows **Ayush** while the client shows **ayush**. For a fresh build, use lowercase logins throughout.

![Mail accounts with the selected user's password concealed](images/03-mail-server-configuration.webp)

## 3. Configure the clients

On each PC, open **Desktop → Email → Configure Mail**. Enter the mailbox from the table, set both **Incoming Mail Server** and **Outgoing Mail Server** to `192.168.10.2`, enter the matching username and password, then click **Save**.

| Ayush · login `ayush` | Admin · login `admin` |
|---|---|
| ![Ayush account on PC2](images/04-sender-configuration.webp) | ![Admin account](images/05-receiver-configuration.webp) |

## 4. Verify delivery in both directions

On Ayush, click **Compose**, address the message to `admin@nullphantom.test`, use the subject **Mail Server Connectivity Test** and click **Send**. SMTP submits the message to the server.

![Ayush composing the connectivity test](images/06-smtp-email-compose.webp)

On Admin, click **Receive**. POP3 retrieves the message. Open it and compare the sender, subject and body with the original.

![Admin reading the test message](images/07-pop3-email-received.webp)

Click **Reply** on Admin, send a confirmation, then click **Receive** on Ayush. The reply appears under **RE: Mail Server Connectivity Test**, confirming that both accounts can send and retrieve mail.

![Admin composing the reply above and Ayush receiving it below](images/08-email-reply-verification.webp)

## 5. Compare Send and Receive in Simulation mode

Select **Simulation → Edit Filters** and include TCP, SMTP and POP3. Send a new message from Ayush, then retrieve it on Admin. Use **Capture/Forward** to inspect each client's first outbound TCP event under **Outbound PDU Details**.

| Action | Client IP and source port | Server IP and destination port |
|---|---|---|
| Send via SMTP | `192.168.10.10:1027` | `192.168.10.2:25` |
| Receive via POP3 | `192.168.10.11:1029` | `192.168.10.2:110` |

Both captures show a TCP SYN opening a connection. The destination port identifies the requested service in this lab. Client source ports can change between runs. The inboxes above confirm delivery.

![Ayush opening a TCP connection to port 25](images/09-smtp-packet-analysis.webp)

![Admin opening a TCP connection to port 110](images/10-pop3-packet-analysis.webp)

## 6. Interrupt POP3 and recover the message

Return to **Realtime**. On the server, turn **POP3 Off** and leave **SMTP On**. Send a message titled **testing** from Ayush. On Admin, click **Receive**. The client reports **Connection error** and still shows two earlier messages.

![Admin receives a connection error while checking mail](images/11-pop3-service-failure.webp)

Turn **POP3 On** and click **Receive** again on Admin without resending the message. The inbox grows from two messages to three, with **testing** at the top.

![Admin inbox after recovery with testing as the newest message](images/12-mail-service-recovery.webp)

**Result:** The server held the message until Admin could retrieve it. If sending works but retrieval fails, check the incoming server address and POP3 service before changing the outgoing settings.

[← FTP](../FTP-Server/) · [All practicals](../)
