# pfSense Allow & Reject Rules Lab (VirtualBox + Windows VMs)

A local VirtualBox networking and firewall lab using **pfSense 2.9.2-RELEASE** and **two Windows virtual machines** on a `lab-lan` virtual network to practice access control, rule order, and `Allow` vs. `Reject` traffic behavior.

## Lab Setup
* **Hypervisor:** VirtualBox (`lab-lan` virtual network)
* **Firewall:** pfSense 2.9.2-RELEASE
  * **WAN (`em0`):** `10.0.2.15/24` (DHCP)
  * **LAN (`em1`):** `192.168.1.1/24`
* **Windows VM 1 (Restricted Host):** `192.168.1.11`
* **Windows VM 2 (Permitted Host):** `192.168.1.12`

## Firewall Rules (LAN Interface)
Firewall rules are evaluated top-to-bottom on the LAN interface:

| Order | Action | Protocol | Source | Destination | Destination Port | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Pass / Allow | IPv4 TCP/UDP | `192.168.1.12` (Windows VM 2) | `*` (Any) | `80 - 443` | Allow HTTP (80) and HTTPS (443) web traffic from Windows VM 2 |
| 2 | Reject | IPv4 TCP | `192.168.1.11` (Windows VM 1) | `*` (Any) | `80 - 443` | Explicitly reject HTTP (80) and HTTPS (443) web requests from Windows VM 1 |

## Testing & Verification
* **Allowed traffic (`192.168.1.12`):** Opened a browser on Windows VM 2 and navigated to `google.com`—the page loaded successfully over HTTPS (`14.45 MiB` of traffic matched the Pass rule in pfSense).
* **Rejected traffic (`192.168.1.11`):** Opened a browser on Windows VM 1 and attempted to access `google.com`—the connection was immediately rejected (`Unable to connect`), confirming the `Reject` rule blocked outbound web ports (`80 - 443`).
* **DNS & rule behavior:** Both VMs resolved domain names while pfSense enforced per-host port filtering on web traffic.

## Key Takeaways (Security+ & Support Relevance)
* **Host-based firewall policy:** Different endpoints on the same subnet (`192.168.1.0/24`) can be given distinct outbound web permissions based on source IP.
* **Reject vs. Block:** Using `Reject` actively notifies the client that the connection is refused so the browser fails immediately rather than hanging until a timeout.
* **Port-range nuance:** Setting destination ports to `80 - 443` covers HTTP (`80`) and HTTPS (`443`) as well as any ports in between; in production, an alias containing only ports `80` and `443` enforces tighter least-privilege control.

## Screenshots
* `<img width="1006" height="729" alt="image" src="https://github.com/user-attachments/assets/cb001c2e-3e85-455c-82b7-c083a6e7e1c4" />
` — pfSense LAN firewall rules showing Pass (`192.168.1.12`) and Reject (`192.168.1.11`).
* `<img width="773" height="517" alt="image" src="https://github.com/user-attachments/assets/0b6a9f25-2bdb-4f29-bc22-dea2a81f5122" />
` — Side-by-side browser test showing `google.com` loading on VM 2 and failing on VM 1.
