# Where Am I — Field Toolkit

A single-file, offline web tool for engineers who join troubleshooting calls on networks they've never seen.

**Live:** https://realcyberjay-crypto.github.io/Where_Am_I_Field_Toolkit/

Pick the device you're logged into (FortiGate, Palo Alto, Cisco, F5, Check Point, or a Windows/Linux host), run the read-only commands it lists, and paste the output.

## What it does

- **Where am I** — turns ARP, routing-table and interface output into an interactive topology: ports, subnets, neighbours identified by MAC vendor (IEEE OUI database), gateway VIPs, next hops and the networks behind them. Drag devices, click links and devices for details, search by IP/MAC/vendor, and trace an IP or subnet through the box.
- **Ping & traceroute** — loss, latency, jitter and MOS from ping; hop-by-hop traceroute analysis that separates real loss from ICMP rate limiting, spots latency steps, routing loops and geographic detours, and says where the problem is and whose network it's in. Optional RDAP/RIPEstat lookups add carrier and location for public hops.
- **IPsec / VPN** — reads IKE debug and VPN logs, shows which negotiation stage failed and the likely root cause, compares both sides' proposals, and drafts a note for the peer's engineer.

Each analysis ends with the exact next commands to run on that platform.

## Privacy

Everything runs in your browser. Pasted output is never uploaded. The only network calls are optional and opt-in: public traceroute hop IPs for WHOIS/location lookups, and the vendor-list update (downloads the public OUI file).

## Use it offline

Download `index.html` and open it in any modern browser — no install, no server.

---
Part of **CyberJay Field Notes** · [@Real_CyberJay](https://x.com/Real_CyberJay)
