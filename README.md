# Network Segmentation and Firewall Logging Lab

I built a small office network in VMware Workstation to test whether a staff client could reach an internal web server while a guest client was blocked from the same service. I configured OPNsense to route traffic between three private networks and used its firewall log to verify the guest block.

**Result:** The staff client reached the web server at `10.10.30.10:8080`. The guest request timed out, and OPNsense recorded the block under the rule I created.

## Lab design

```mermaid
flowchart LR
    W["VMware NAT"] --- F["VM2 · OPNsense 26.7"]
    C["VM1 · Ubuntu test client"] -. "staff or guest, one at a time" .- F
    F ---|"servers · 10.10.30.0/24"| S["VM3 · Ubuntu web server"]
```

| VMware network | OPNsense interface | Firewall address | Test endpoint |
| --- | --- | --- | --- |
| NAT | WAN · `em0` | Assigned by DHCP | VMware upstream network |
| `staff` | LAN · `em1` | `10.10.10.1/24` | VM1 at `10.10.10.10` |
| `guest` | GUEST · `em2` | `10.10.20.1/24` | VM1 at `10.10.20.10` |
| `servers` | SERVERS · `em3` | `10.10.30.1/24` | VM3 at `10.10.30.10` |

I matched the VMware adapter MAC addresses with the interface list in the OPNsense console before assigning ports. The three internal networks use separate VMware LAN segments. Each Ubuntu endpoint uses the firewall address on its own segment as its gateway. I administered OPNsense from the staff network at `https://10.10.10.1`.

[OPNsense interface overview](11-interface-overview.webp)

## Firewall policy and test method

The staff test used OPNsense’s existing IPv4 LAN allow rule. For the guest test, I added an inbound IPv4/TCP block rule on **GUEST** from **GUEST network** to **`10.10.30.10:8080`**, with **Quick** and **Log** enabled. The test focuses on access to this one service.

I served a small HTML page from a dedicated directory on VM3.

```sh
mkdir -p ~/lab-web
cd ~/lab-web
printf '<h1>Office network lab</h1><p>Served by VM3 on the server network.</p>\n' > index.html
python3 -m http.server 8080 --bind 10.10.30.10
```

I checked the page locally on VM3 first. Then I used the same client VM for both the staff and guest tests, changing its VMware segment and static IPv4 settings while keeping the server and destination port the same. For the guest verification, I recorded the UTC time alongside the request so I could match it to the firewall log.

```sh
date -u
curl -v --connect-timeout 5 http://10.10.30.10:8080/
```

## Verified results

| Test | Observation | Evidence |
| --- | --- | --- |
| Staff → web server | The page loaded. VM3 logged a request from `10.10.10.10` and returned HTTP `304 Not Modified` to the browser’s conditional request. | [Server access log](15-staff-web-access.webp) |
| Guest → same web server | The TCP connection timed out after about five seconds. | [Guest terminal test](17-guest-web-test.webp) |
| Guest rule verification | OPNsense logged inbound TCP traffic from `10.10.20.10:47908` to `10.10.30.10:8080` as **block**, under **Block guest access to test web server**. | [Matching firewall entry](18-guest-block-firewall-log.webp) |

![OPNsense Live View with the matching guest TCP block highlighted](18-guest-block-firewall-log.webp)

## Troubleshooting

**Verifying the firewall’s HTTPS certificate.** Firefox warned about the local dashboard’s self-signed certificate. Before entering my administrator password, I compared the full SHA-256 fingerprint in Firefox with the HTTPS fingerprint on the OPNsense VM console. They matched, which confirmed that Firefox had received the certificate shown by my firewall. A mismatch could indicate a changed certificate or an unexpected endpoint. In that case, I would investigate before signing in, since entering credentials on an unexpected endpoint could expose them even over HTTPS. [Firefox certificate fingerprint](https-certificate-fingerprint.webp)

**Recovering the staff client’s IPv4 connection.** VM1 reported `Network is unreachable` when I tried to ping its gateway, and Ubuntu’s wired profile was reverting to Automatic. I restored the static address and gateway using NetworkManager’s `nmtui` and reactivated the connection. I verified that `ens33` had `10.10.10.10/24` and that the gateway answered all three pings before retrying HTTP. [Before-and-after terminal output](14-staff-network-recovery.webp)

**Finding the exact firewall rule match.** My first guest request timed out, but logging was unchecked on the custom rule. I enabled logging, applied the change, and issued a fresh request with a UTC timestamp. Live View showed the expected source, destination, action, and rule label. That evidence confirmed why the connection timed out.

The main lesson was to verify each layer in order. Checking the client address and gateway, confirming the service locally, and matching a remote request to a firewall log gave me a way to explain the result from both ends of the connection.

## Screenshot walkthrough

| Stage | Screenshot |
| --- | --- |
| 01 | [VM1 network before setup](01-vm1-network-before.webp) |
| 02 | [VMware LAN segments](02-vmware-lan-segments.webp) |
| 03 | [Firewall network adapters](03-firewall-network-adapters.webp) |
| 04 | [OPNsense first boot](04-opnsense-first-boot.png) |
| 05 | [Installed console](05-opnsense-installed-console.png) |
| 06 | [Interface inventory](06-opnsense-interface-list.png) |
| 07 | [Interface assignments](07-opnsense-interface-assignment.webp) |
| 08 | [Staff gateway](08-staff-gateway.webp) |
| 09 | [Web login from VM1](09-opnsense-web-login.webp) |
| 10 | [Initial configuration complete](10-opnsense-dashboard.webp) |
| 11 | [Final interface overview](11-interface-overview.webp) |
| 12 | [Server VM network adapter](12-server-vm-network.webp) |
| 13 | [Local web server test](13-web-server-local-test.webp) |
| 14 | [Staff network recovery](14-staff-network-recovery.webp) |
| 15 | [Successful staff request in the server log](15-staff-web-access.webp) |
| 16 | [Guest block rule before applying](16-guest-block-rule.webp) |
| 17 | [Guest request timeout](17-guest-web-test.webp) |
| 18 | [Matching firewall log entry](18-guest-block-firewall-log.webp) |
| TLS check | [Firefox certificate fingerprint](https-certificate-fingerprint.webp) |
