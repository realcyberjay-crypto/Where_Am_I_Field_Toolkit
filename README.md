# Where Am I — Field Toolkit

A single-file, offline web tool for engineers who join troubleshooting calls on networks they've never seen.

**Live:** https://realcyberjay-crypto.github.io/Where_Am_I_Field_Toolkit/

Pick the device you're logged into (FortiGate, Palo Alto, Cisco IOS / IOS-XE, Cisco ASA, Cisco FTD, F5, Check Point, or a Windows/Linux host), run the read-only commands it lists, and paste the output.

## What it does

- **Where am I** — turns ARP, routing-table and interface output into an interactive topology: ports, subnets, neighbours identified by MAC vendor (IEEE OUI database), gateway VIPs, next hops and the networks behind them. Drag devices, click links and devices for details, search by IP/MAC/vendor, and trace an IP or subnet through the box.
- **Ping & traceroute** — loss, latency, jitter and MOS from ping; hop-by-hop traceroute analysis that separates real loss from ICMP rate limiting, spots latency steps, routing loops and geographic detours, and says where the problem is and whose network it's in. Optional RDAP/RIPEstat lookups add carrier and location for public hops.
- **IPsec / VPN** — reads IKE debug and VPN logs, shows which negotiation stage failed and the likely root cause, compares both sides' proposals, and drafts a note for the peer's engineer. Recognises a tunnel that is administratively down (FortiGate "ignoring request to establish IPsec SA") and says there is nothing to change on the peer's side.
- **Interface speed** — read from FortiGate `get system interface physical`, Palo Alto `show interface all`, Check Point clish, Cisco `show interfaces` / `show interfaces status`, ASA / FTD `show interface`, F5 `tmsh show net interface` with `tmsh list net vlan`, and Linux sysfs / `ethtool`. VLAN and sub-interfaces show their parent port's speed.
- **Packet capture** — lists the device's interfaces first (`tcpdump -D` or the platform equivalent; paste the list and click one to use it), then builds the capture command (filter by host, second host, port, protocol, network, direction and VLAN ID), then reads the output: tcpdump (`-n`, `-e`, `-v`, `-i any`), FortiGate `diagnose sniffer packet`, Palo Alto `view-pcap`, Check Point `fw monitor`, Cisco ASA / FTD `show capture` (including ASP drop reasons) and IOS-XE `show monitor capture buffer brief`. Each conversation gets a result (SYN with no answer, refused, reset, ICMP rejected, one-way, retransmissions, zero window), plus ARP, DNS and ping checks, the next-hop MAC (HSRP / VRRP virtual MACs recognised), where `fw monitor` shows a packet stopping inside the gateway, and NAT before / after. A packet ladder draws any conversation packet by packet (click a row to switch), and the timeline shows key packets or every packet with time gaps marked. Samples cover tcpdump, FortiGate, fw monitor, ASA / FTD, IOS-XE and a `tcpdump -D` list.

- **LLDP / CDP neighbours** — paste `show cdp/lldp neighbors detail`, `diagnose lldprx neighbor summary`, `show lldp neighbors all` or `lldpctl` and the map names the switch, AP or phone behind each port, with their port, model and management IP. Native VLAN and duplex mismatches are flagged.
- **Ticket notes** — one click builds an editable note for ServiceNow or email: checklist, interfaces, neighbours, findings, path and VPN verdicts, next steps.
- **Redact** — masks public IPs, MACs and hostnames on screen before you share it with a customer.
- **Map export** — save the topology as PNG or SVG (opens in Visio / draw.io), or copy it to the clipboard.
- **Search** — press ⌘K / Ctrl K (or /) to jump to any interface, finding or vendor and copy any command.
- **Saved session** — pasted output and the map layout are kept in this browser so a refresh doesn't lose your work (Discard clears it).

Each analysis ends with the exact next commands to run on that platform.

## Privacy

Everything runs in your browser. Pasted output is never uploaded; the saved session lives only in this browser's local storage. The only network calls are optional and opt-in: public traceroute hop IPs for WHOIS/location lookups, and the vendor-list update (downloads the public OUI file).

## Use it offline

Download `index.html` and open it in any modern browser — no install, no server.

---
Part of **CyberJay Field Notes** · [@Real_CyberJay](https://x.com/Real_CyberJay)

For saved `.pcap` / `.pcapng` files, use the companion tool **[Capture Studio](https://realcyberjay-crypto.github.io/Capture_Studio/)** (also linked under Field tools).
