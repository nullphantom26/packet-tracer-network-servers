**CISCO PACKET TRACER** · [NULLPHANTOM](https://github.com/nullphantom26)

# Network servers

Build a service, follow a client request and verify what the client receives. Each practical has its own illustrated guide.

| Practical | Build | Check |
|---|---|---|
| [01 · DHCP](dhcp/) | One server, one switch and two clients | How does PC0 get an IPv4 address before it can send a ping? |
| [02 · DNS](dns/) | Separate DNS and web servers with two clients | Why does PC0 ask .2 for a website hosted on .3? |
| [03 · HTTP and HTTPS](HTTP-HTTPS-Server/) | Host a custom page and trace TCP connections | What changes between ports 80 and 443, and what happens when HTTP stops? |
| [04 · FTP](FTP-Server/) | Transfer a file between two clients through a server | Why can a student download a file but not upload it? |

[Start with DHCP →](dhcp/)

![Server0 and two clients connected through Switch0](dhcp/images/01-topology.webp)

## Learning path

[DHCP](dhcp/) → [DNS](dns/) → [HTTP/HTTPS](HTTP-HTTPS-Server/) → [FTP](FTP-Server/) → Mail Server → Integrated Server Network

### Remaining practicals

- [ ] **05 · Mail Server** — Send mail with SMTP and retrieve it with POP3.
- [ ] **06 · Integrated Server Network** — Connect clients through a router and verify DHCP, DNS, HTTP/HTTPS, FTP and mail services together.

**Ayush Jakhmola** · [GitHub](https://github.com/nullphantom26)
