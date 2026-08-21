# Building a WPA3-Enterprise Test Lab with Ubuntu and a Consumer Router

If you need to validate how a client device behaves on **WPA3-Enterprise**, you quickly run into a problem: you can't borrow one. Public hotspots don't advertise it, and corporate WLANs aren't yours to reconfigure. So you build your own.

This post walks through a small, repeatable lab: a consumer Wi-Fi 7 router as the access point, an Ubuntu mini-PC running FreeRADIUS as the authentication server, and an upstream connection so lab clients still reach the internet. Everything here runs on hardware you can carry in a backpack.

The important part isn't the build — it's the **validation**. Half this post is about proving, from the Ubuntu side, that the network you just built really is WPA3-Enterprise and not WPA2 wearing a nicer label.

---

## Architecture

```mermaid
flowchart TB
    NET(["🌐 Internet"])
    UP["Upstream router / ONT<br/><i>existing network</i>"]
    AP["ASUS Wi-Fi 7 Router<br/><b>Wireless Router mode</b><br/>LAN 192.168.50.1<br/>SSID: LabDemo — WPA3-Enterprise"]
    RAD["Ubuntu 26.04 LTS<br/><b>FreeRADIUS 3.x</b><br/>192.168.50.2:1812"]
    C1["Client under test<br/><i>thin client / laptop</i>"]
    C2["Reference client<br/><i>Windows 11</i>"]

    NET --- UP
    UP -->|"Ethernet → WAN"| AP
    AP ---|"Ethernet → LAN<br/>RADIUS"| RAD
    AP -.->|"802.11 · WPA3-Enterprise<br/>5 / 6 GHz"| C1
    AP -.->|"802.11 · WPA3-Enterprise"| C2

    classDef net fill:#e8f4fd,stroke:#3b82f6,color:#1e3a5f
    classDef box fill:#f5f5f5,stroke:#666,color:#222
    classDef srv fill:#fff4e6,stroke:#f59e0b,color:#7c2d12
    class NET,UP net
    class AP,C1,C2 box
    class RAD srv
```

**Traffic flow at a glance**

| Path | Purpose |
|---|---|
| Client → AP | 802.11 association + EAPOL (WPA3-Enterprise, PMF required) |
| AP → Ubuntu | RADIUS Access-Request over UDP/1812 |
| Ubuntu → AP | Access-Accept + MPPE keys for the 4-way handshake |
| AP → Upstream → Internet | Normal NAT for client traffic |

The RADIUS server sits on the router's LAN — no WAN exposure, no dependency on anything upstream. If the internet drops, authentication still works.

---

## What you need

- A router whose spec sheet **explicitly lists WPA3-Enterprise**. This is the trap: plenty of consumer routers advertise "WPA3" but only mean WPA3-*Personal*, paired with WPA2-Enterprise. Read the encryption line on the box before you buy.
- A small x86 machine for the RADIUS server. Anything that runs Ubuntu is fine — this is a handful of UDP packets, not a workload.
- Two Ethernet cables and a client you actually want to test.

A note on operating mode: keep the router in **Wireless Router mode**. Repeater and Media Bridge modes take away the ability to define your own SSID with Enterprise authentication, which is the whole point of the exercise.

---

## Part 1 — The RADIUS server

### Install

```bash
sudo apt update
sudo apt install freeradius freeradius-utils
```

The packaged unit starts automatically. Stop and disable it, because we want to run the server in the foreground where we can watch it work:

```bash
sudo systemctl stop freeradius
sudo systemctl disable freeradius
```

### Generate the server certificates

**This is the step most guides skip.** Recent Debian/Ubuntu packages generate DH parameters at install time but *not* the server certificates. Worse, the EAP module ships pointed at Ubuntu's generic "snakeoil" certificate rather than the FreeRADIUS ones.

Check where your EAP module is actually looking:

```bash
grep -E "certificate_file|private_key_file" /etc/freeradius/3.0/mods-enabled/eap
```

If it points at `/etc/ssl/certs/ssl-cert-snakeoil.pem`, you have two choices. The quick one — regenerate the snakeoil pair so it has a sane validity window:

```bash
sudo make-ssl-cert generate-default-snakeoil --force-overwrite
```

The better one — build a proper CA and server certificate and point EAP at them:

```bash
sudo make -C /etc/freeradius/3.0/certs
sudo chown -R freerad:freerad /etc/freeradius/3.0/certs
```

Then edit `/etc/freeradius/3.0/mods-enabled/eap` so `tls-config tls-common` uses `certs/server.pem`, `certs/server.key` and `certs/ca.pem`.

> **Check your clock before generating anything.** Certificates are validated in UTC. If the machine's clock is wrong when you mint them, every client will reject the server with a `certificate_expired` TLS alert — even a client whose own clock is perfect. Run `timedatectl` and confirm the *Universal time* line is correct, not just the local one.

Keep a copy of the CA certificate somewhere you can reach it later — you'll want to import it into clients when you test certificate validation:

```bash
sudo cp /etc/freeradius/3.0/certs/ca.pem ~/ca.pem
sudo chown $USER:$USER ~/ca.pem
```

### Register the access point

The AP is a RADIUS *client*. Add it to `/etc/freeradius/3.0/clients.conf`:

```conf
client lab-ap {
    ipaddr = 192.168.50.1
    secret = <shared-secret>
}
```

### Add a test user

At the top of `/etc/freeradius/3.0/mods-config/files/authorize`:

```conf
labuser  Cleartext-Password := "<test-password>"
```

Cleartext storage is deliberate here — MSCHAPv2 needs the password in a reversible form. Fine for a lab; use a directory backend for anything real.

### Give the wired interface a static address

```bash
nmcli con show                      # find the wired connection name
nmcli con mod "<connection>" ipv4.method manual ipv4.addresses 192.168.50.2/24
nmcli con up "<connection>"
```

Leave the gateway empty. The wired side is lab-only; if the machine also has Wi-Fi, that interface keeps its own default route and the two won't fight.

### Start it in debug mode

```bash
sudo freeradius -X
```

Wait for `Ready to process requests`. Leave this terminal open — it is your test console for everything that follows.

> If it dies with `Address already in use`, the packaged daemon is still holding the port. Find and kill it: `sudo ss -lunp | grep 1812`, then `sudo kill -9 <pid>`.

---

## Part 2 — The access point

Cable the Ubuntu box into one of the router's **LAN** ports (not WAN), and the upstream network into the **WAN** port.

In the router's web interface:

1. **LAN → LAN IP** — confirm it matches what you put in `clients.conf`.
2. **Wireless / Network → your SSID:**
   - Authentication Method: **WPA3-Enterprise**
   - Encryption: **AES**
   - RADIUS Server IP: the Ubuntu box's address
   - RADIUS Port: `1812`
   - Shared secret: whatever you set in `clients.conf`
3. Apply, and give the radios a minute to come back.

Two things worth checking while you're in there:

- **Protected Management Frames** should read *Required*. WPA3-Enterprise mandates PMF; if the UI lets you set it to *Capable*, you're not testing what you think you are.
- If your router splits bands into separate SSIDs, decide deliberately whether you want one SSID spanning 5 and 6 GHz or separate ones. **6 GHz is WPA3-mandatory by specification** — no WPA2 fallback is permitted there — which makes it a useful extra test case.

---

## Part 3 — Validating from the Ubuntu side

This is the part that matters. Four levels of proof, from cheapest to most conclusive.

### Level 1 — Is the server answering at all?

`radtest` ships with `freeradius-utils` and speaks plain PAP against the local server. It doesn't exercise EAP, but it confirms the user database and the server loop are alive:

```bash
radtest labuser <test-password> 127.0.0.1 0 testing123
```

You want `Received Access-Accept`. If this fails, nothing downstream will work — fix it here first.

### Level 2 — Does EAP-PEAP actually complete?

`eapol_test` is the tool nobody knows about and everybody should. It's a synthetic supplicant: it performs the full EAP conversation against your RADIUS server over the wire, with no access point and no wireless client involved. That isolates the authentication stack completely.

```bash
sudo apt install wpasupplicant
```

Create `peap-test.conf`:

```conf
network={
    ssid="LabDemo"
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="labuser"
    password="<test-password>"
    phase2="auth=MSCHAPV2"
}
```

Run it against the server:

```bash
eapol_test -c peap-test.conf -a 127.0.0.1 -p 1812 -s testing123
```

The line you're looking for at the end is `SUCCESS`. If `eapol_test` succeeds but a real client fails, the problem is between the AP and the client — not in your RADIUS configuration. That single fact saves hours.

> `eapol_test` isn't built into every distribution's `wpasupplicant` package. If it's missing, it's a short build from the wpa_supplicant source with `CONFIG_EAPOL_TEST=y` in `.config`.

### Level 3 — Read the live exchange

With `freeradius -X` running, connect a client and watch. A successful WPA3-Enterprise authentication scrolls past in a recognisable shape:

```
Received Access-Request Id 0 from 192.168.50.1
  User-Name = "labuser"
  Called-Station-Id = "<bssid>:LabDemo"
  NAS-Port-Type = Wireless-802.11
  WLAN-Pairwise-Cipher = 1027076
  WLAN-Group-Cipher = 1027076
  WLAN-AKM-Suite = 1027077
  WLAN-Group-Mgmt-Cipher = 1027078
...
eap_peap: (TLS) PEAP - Connection Established
eap_peap:   TLS-Session-Cipher-Suite = "ECDHE-RSA-AES256-GCM-SHA384"
...
Sent Access-Accept Id 0 to 192.168.50.1
  MS-MPPE-Recv-Key = 0x...
  MS-MPPE-Send-Key = 0x...
```

**The single most valuable line is `WLAN-AKM-Suite`.** The AP reports the negotiated authentication key management suite in every Access-Request, and it tells you what security the association actually used — not what the UI claims:

| Decimal value | Hex / OUI form | Meaning |
|---|---|---|
| 1027073 | `00-0F-AC:1` | 802.1X — **WPA2-Enterprise** |
| 1027077 | `00-0F-AC:5` | 802.1X-SHA256 — **WPA3-Enterprise** |
| 1027084 | `00-0F-AC:12` | Suite-B-192 — **WPA3-Enterprise 192-bit** |

The decimal is just the OUI `00-0F-AC` (0x000FAC = 1027072) plus the suite type. So `1027077` means suite type 5 — the SHA-256 AKM that defines WPA3-Enterprise. Seeing that value, plus a `WLAN-Group-Mgmt-Cipher` attribute (which only appears when PMF is active), is your proof that the network is genuinely WPA3-Enterprise.

If you see `1027073` instead, your router negotiated WPA2-Enterprise and any conclusions you draw about WPA3 behaviour are wrong.

### Level 4 — Connect Ubuntu itself as a client

The most direct validation of all: if the Ubuntu machine has a Wi-Fi radio, make it join the network it's authenticating.

```bash
nmcli con add type wifi ifname <wifi-iface> con-name labdemo ssid LabDemo \
  wifi-sec.key-mgmt wpa-eap \
  802-1x.eap peap \
  802-1x.phase2-auth mschapv2 \
  802-1x.identity labuser \
  802-1x.password '<test-password>' \
  802-1x.ca-cert ~/ca.pem

nmcli con up labdemo
```

Then confirm what was negotiated at the driver level:

```bash
iw dev <wifi-iface> link
sudo wpa_cli -i <wifi-iface> status | grep -E "key_mgmt|pairwise|group|pmf"
```

`key_mgmt=WPA2-EAP-SHA256` in `wpa_cli` output is the same AKM as `00-0F-AC:5` — the naming is a historical artefact, not a downgrade. Together with `pmf=2` (required), that's an independent confirmation from the supplicant's own point of view.

Dropping `802-1x.ca-cert` gives you the "don't validate the server certificate" variant, which is worth running as a separate case: a client that connects *only* when validation is disabled is telling you something about its certificate handling.

### Optional — capture the beacons

If you want proof of what the AP advertised, independent of how anything parsed it:

```bash
sudo tcpdump -i <wifi-iface> -w lab.pcap
```

Open in Wireshark and look at the RSN Information Element in the beacon frames. The AKM suite list and the "Management Frame Protection Required" bit are right there. This is the evidence to attach when you're telling a vendor their client misread your network.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Address already in use` on port 1812 | Packaged daemon still running | `sudo ss -lunp \| grep 1812` then kill the PID |
| Debug console stays completely silent during a connect attempt | AP can't reach the RADIUS server | Ping the AP from the server; re-check the RADIUS IP and shared secret on the router |
| `Alert read:fatal:certificate expired` | Server certificate outside its validity window — usually a clock problem, not an expiry | Fix the clock (verify UTC, not just local), regenerate the certificate, restart |
| `Access-Reject` right after the TLS tunnel establishes | Wrong username or password in the inner authentication | Check the identity string carefully — a one-character typo looks identical to a real failure |
| Client sees the SSID but can't associate | PMF or AKM mismatch on the client side | Check `WLAN-AKM-Suite`; test the same credentials from a known-good client |
| Everything works, then stops after a reboot | `freeradius -X` doesn't survive reboots by design | Re-run it, or re-enable the systemd service once you're done debugging |

---

## Why the reference client matters

One habit worth adopting: before you test the device you actually care about, **prove the lab with a mainstream client**. A current Windows or macOS laptop that authenticates successfully turns your rig from "probably configured right" into documented, defensible infrastructure.

It changes the conversation entirely. Without it, a failure is ambiguous — maybe the client is broken, maybe your lab is. With it, the environment is eliminated as a variable, and whatever the device under test does next is a finding about the device. If you're ever filing a defect report against someone else's firmware, that baseline is the difference between "we'll look into it" and an actual bug number.

---

## Tearing down

```bash
# stop the foreground server
Ctrl-C

# restore the wired interface to DHCP
nmcli con mod "<connection>" ipv4.method auto ipv4.addresses ""
nmcli con up "<connection>"

# re-enable the packaged service if you want it running normally
sudo systemctl enable --now freeradius
```

The router keeps its configuration, so the lab comes back in about a minute the next time you need it — which, if you're testing pre-release firmware, is usually sooner than you expect.

---

*Built and tested on Ubuntu 26.04 LTS with FreeRADIUS 3.x and a consumer Wi-Fi 7 router. Substitute your own addresses, SSID, and secrets throughout.*
