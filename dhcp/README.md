[← Network servers](../README.md) · Cisco Packet Tracer

# DHCP · From an unconfigured PC to an IPv4 lease

Build a small LAN, follow the four messages of an initial DHCP exchange and check the address assigned to PC0. Then test local connectivity separately.

## 1 · Cable the LAN

![Server0, PC0 and PC1 connected to a 2960-24TT switch](images/01-topology.webp)

Place one **Server-PT**, one **2960-24TT** and two **PC-PT** devices. Use three copper straight-through cables. Connect FastEthernet0 on Server0, PC0 and PC1 to Switch0 ports Fa0/1, Fa0/2 and Fa0/3 respectively. Leave the ports in VLAN 1 and wait for green links.

## 2 · Give Server0 a fixed address

Open **Server0 → Desktop → IP Configuration → Static**. Enter `192.168.1.2` and mask `255.255.255.0`. Leave gateway and DNS at `0.0.0.0`. The server sits outside the lease range, so clients cannot receive its address from this pool.

![Server0 configured with static IPv4 address 192.168.1.2](images/02-server.webp)

## 3 · Configure the address pool

Open **Server0 → Services → DHCP**, select **FastEthernet0**, turn the service **On** and edit the existing **serverPool**. Use the settings below and click **Save**.

| Field | Value for this build |
|---|---|
| Start IP Address | 192.168.1.10 |
| Subnet Mask | 255.255.255.0 |
| Maximum Number of Users | 245 |
| Default Gateway | 192.168.1.1 |
| DNS Server | 0.0.0.0 |

![Original serverPool settings with start address .10 and maximum users shown as 246](images/03-pool.webp)

**Why 245?** The capture displays 246. In this /24, .255 is the broadcast address. The usable range from .10 through .254 contains 254 − 10 + 1 = **245** addresses.

The pool advertises .1 as a gateway, but there is no router in the diagram. Local hosts can communicate without one. This exercise does not test internet access or DNS.

## 4 · Enable DHCP on the clients

Open **PC0 → Desktop → IP Configuration → FastEthernet0** and select **DHCP** under IPv4. Repeat on PC1. Check that each PC has a different address in the pool.

![PC0 in DHCP mode with an initial address of 192.168.1.10](images/04-client.webp)

## 5 · Follow DORA in Simulation mode

To capture a fresh exchange, switch PC0 to **Static**, leave its address unset, then select **Simulation → Edit Filters → DHCP**. Return to PC0 and select **DHCP**. Use **Capture/Forward** until the acknowledgement reaches the client.

![DHCP event list and outbound PDU details at PC0](images/05-dora.webp)

| Message | Sender | What to inspect |
|---|---|---|
| Discover | PC0 | The client broadcasts to find a server before it has an address. |
| Offer | Server0 | The server proposes an available IPv4 address. |
| Request | PC0 | The client identifies the selected server and requested address. |
| ACK | Server0 | The server confirms the lease and configuration. |

Open the events at PC0 and Server0. Compare **DHCP Message Type** (option 53) and the transaction ID where displayed. The switch can generate several event rows for one message. The screenshot shows the event list and one outbound packet, so use the packet details to identify each stage.

## 6 · Verify the lease

![PC0 showing DHCP address 192.168.1.12, mask 255.255.255.0 and gateway 192.168.1.1](images/06-lease.webp)

The final PC0 panel shows **192.168.1.12/24** and gateway **192.168.1.1**. The earlier panel showed .10. Both are in range. Your address can differ. Confirm it under **Desktop → Command Prompt** with `ipconfig /all`.

## 7 · Test local connectivity

Check PC1’s address first. On PC0, return to **Realtime** and run the following, replacing .11 with PC1’s current address if needed.

```text
ping 192.168.1.2
ping 192.168.1.11
arp -a
```

![PC0 testing 192.168.1.11 after clearing its ARP cache](images/07-connectivity.webp)

The capture includes an optional `arp -d` experiment. Clearing the ARP cache removes learned IP-to-MAC mappings. An initial timeout followed by replies can occur while the mapping is learned again. Check ARP and ICMP in Simulation mode to investigate. A timeout alone does not establish a DHCP failure.

**Finish:** Save the project as `DHCP-Server.pkt`. If either PC lacks a lease, check its link, DHCP selection, server service and available pool addresses before testing ping.
