# Network Segmentation and Firewall Logging Lab

I built a small office network in VMware Workstation to answer a practical question: can a staff client reach an internal web server while a guest client is blocked from the same service? I used OPNsense to route traffic between three private networks and verified the guest block in its firewall log.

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

I matched VMware adapter MAC addresses with the interface list in the OPNsense console before assigning ports. The three internal networks use separate VMware LAN segments. Each Ubuntu endpoint uses the firewall address on its own segment as its gateway. I administered OPNsense from the staff network at `https://10.10.10.1`.

[OPNsense interface overview](screenshots/11-interface-overview.webp)

## Firewall policy and test method

The staff test used OPNsense’s existing IPv4 LAN allow rule. For the guest test, I added an inbound IPv4/TCP block rule on **GUEST** from **GUEST network** to **`10.10.30.10:8080`**, with **Quick** and **Log** enabled. This experiment evaluates access to one service on the server network.

On VM3, I served a small HTML page from a dedicated directory:

```sh
mkdir -p ~/lab-web
cd ~/lab-web
printf '<h1>Office network lab</h1><p>Served by VM3 on the server network.</p>\n' > index.html
python3 -m http.server 8080 --bind 10.10.30.10
```

I first checked the page locally on VM3. Then I used the same client VM in two roles, changing its VMware segment and its static IPv4 settings while keeping the server and destination port the same. For the guest verification, I recorded the UTC time alongside the request so I could correlate it with the firewall log:

```sh
date -u
curl -v --connect-timeout 5 http://10.10.30.10:8080/
```

## Verified results

| Test | Observation | Evidence |
| --- | --- | --- |
| Staff → web server | The page loaded. VM3 logged a request from `10.10.10.10` and returned HTTP `304 Not Modified` to the browser’s conditional request. | [Server access log](screenshots/15-staff-web-access.webp) |
| Guest → same web server | The TCP connection timed out after about five seconds. | [Guest terminal test](screenshots/17-guest-web-test.webp) |
| Guest rule verification | OPNsense logged inbound TCP from `10.10.20.10:47908` to `10.10.30.10:8080` as **block**, under **Block guest access to test web server**. | [Matching firewall entry](screenshots/18-guest-block-firewall-log.webp) |

![OPNsense Live View with the matching guest TCP block highlighted](screenshots/18-guest-block-firewall-log.webp)

## Troubleshooting

**Verifying the firewall’s HTTPS certificate.** Firefox warned about the local dashboard’s self-signed certificate. Before entering my administrator password, I compared the full SHA-256 fingerprint in Firefox with the HTTPS fingerprint on the OPNsense VM console. They matched, which confirmed that Firefox had received the certificate shown by my firewall. A mismatch could indicate a changed certificate or an unexpected endpoint. In that case, I would stop and investigate before signing in, since submitting credentials to an unexpected endpoint could expose them even over HTTPS.

**Recovering the staff client’s IPv4 connection.** VM1 reported `Network is unreachable` when I tried to ping its gateway, and Ubuntu’s wired profile was reverting to Automatic. I restored the static address and gateway using NetworkManager’s `nmtui` and reactivated the connection. I verified that `ens33` had `10.10.10.10/24` and that the gateway answered all three pings before retrying HTTP. [Before-and-after terminal output](screenshots/14-staff-network-recovery.webp)

**Finding the exact firewall rule match.** My first guest request timed out, but logging was unchecked on the custom rule. I enabled logging, applied the change, and issued a fresh request with a UTC timestamp. Live View showed the expected source, destination, action, and rule label. This let me distinguish a firewall decision from a timeout caused by a client or server configuration problem.

The main lesson was to verify each layer in order. Checking the client address and gateway, confirming the service locally, and correlating a remote request with a firewall log gave me a way to explain the result from both ends of the connection.

## Screenshot walkthrough

| Stage | Screenshot |
| --- | --- |
| 01 | [VM1 network before setup](screenshots/01-vm1-network-before.webp) |
| 02 | [VMware LAN segments](screenshots/02-vmware-lan-segments.webp) |
| 03 | [Firewall network adapters](screenshots/03-firewall-network-adapters.webp) |
| 04 | [OPNsense first boot](screenshots/04-opnsense-first-boot.png) |
| 05 | [Installed console](screenshots/05-opnsense-installed-console.png) |
| 06 | [Interface inventory](screenshots/06-opnsense-interface-list.png) |
| 07 | [Interface assignments](screenshots/07-opnsense-interface-assignment.webp) |
| 08 | [Staff gateway](screenshots/08-staff-gateway.webp) |
| 09 | [Web login from VM1](screenshots/09-opnsense-web-login.webp) |
| 10 | [Initial configuration complete](screenshots/10-opnsense-dashboard.webp) |
| 11 | [Final interface overview](screenshots/11-interface-overview.webp) |
| 12 | [Server VM network adapter](screenshots/12-server-vm-network.webp) |
| 13 | [Local web server test](screenshots/13-web-server-local-test.webp) |
| 14 | [Staff network recovery](screenshots/14-staff-network-recovery.webp) |
| 15 | [Successful staff request in the server log](screenshots/15-staff-web-access.webp) |
| 16 | [Guest block rule before applying](screenshots/16-guest-block-rule.webp) |
| 17 | [Guest request timeout](screenshots/17-guest-web-test.webp) |
| 18 | [Matching firewall log entry](screenshots/18-guest-block-firewall-log.webp) |
| TLS check | [Firefox certificate fingerprint](screenshots/https-certificate-fingerprint.webp) |
