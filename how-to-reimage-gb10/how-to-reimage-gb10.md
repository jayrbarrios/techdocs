# How to Reimage Dell Pro Max with GB10

> Field notes on diagnosing intermittent network symptoms, recovering from a partially-applied OS update, performing a clean reimage of NVIDIA DGX OS 7 on the Dell Pro Max with GB10 (FCM1253), and validating the rebuild end-to-end.

---

## Executive Summary

There's a particular kind of dread that comes with seeing `VFS: Unable to mount root fs on unknown-block(0,0)` on the screen of a GB10 you just inherited from a ticket reading "intermittent network issues."

This is the story of how I traced that ticket back to what looked like a partially-applied OS update, reimaged a Dell Pro Max with GB10 to a known-good baseline using the Dell-supplied DGX OS 7.2.3 A01 Recovery Image, and validated both wired and wireless networking under controlled conditions before returning the unit.

The short version: after observing a kernel panic during a routine OS update on the original install, I made the call to reimage to a known-good baseline. Post-reimage validation showed both wired and wireless interfaces operating within specification. The hardware was healthy all along — the OS had drifted.

If you've ever stared at a kernel panic on a GB10 and wondered whether the unit was dead or just confused, this one's for you.

---

## Issue Background

The Dell Pro Max with GB10 with NVIDIA's Grace Blackwell 10 is an AI Accelerator provides compact design with powerful performance for local AI inferencing, AI development, and versatile Edge use cases. It runs **NVIDIA DGX OS 7** (an NVIDIA-tuned Ubuntu 24.04 LTS for ARM64) with the full CUDA stack, container runtime, and Mellanox/ConnectX networking ready out of the box.

In this case, the unit had been deployed but was showing intermittent network connectivity. Standard remote troubleshooting via the JupyterLab tunnel showed nothing obviously broken — the Wi-Fi was associated, IPs were assigned, ARP was working — yet user-perceived behaviour was unreliable.

What changed my approach: while running a routine update to bring the system current, I hit a **kernel panic** mid-reboot:

```text
KERNEL PANIC!
Please reboot your computer.

VFS: Unable to mount root fs on unknown-block(0,0)
```

This is the kernel telling you it can't find a root filesystem to mount. On DGX OS, the most likely causes are:

- A partial kernel package install (kernel installed, initramfs not regenerated)
- Mismatched NVIDIA driver / kernel module versions
- The dreaded GNOME "Distribution Upgrade" prompt being accepted, pulling stock Ubuntu packages on top of an NVIDIA-customised base

> **Side note for anyone running DGX OS:** never click the GNOME Software Updater's "Distribution Upgrade" prompt. That's a well-known landmine. Always update via terminal with `sudo apt update && sudo apt upgrade -y`.

I also noticed the system clock wasn't synced to local time zone — a small thing, but a tell that the unit hadn't been fully configured post-deployment.

At that point, the calculus was simple: rather than chase ghost states across an OS that may or may not be in a consistent state, **reimage to a known-good baseline** and validate from there.

---

## Diagnostic Approach

Before reaching for the reimage hammer, I worked through the layers in order:

1. Initial assessment of the running OS and current network state
2. OS integrity check (kernel, drivers, packages)
3. Full OS reimage to remove software state as a variable
4. Hardware-level network diagnostics on the rebuilt unit
5. Validation testing against measurable thresholds

The reimage is destructive, so it's not the first move. But once you have evidence of a kernel panic during a routine update, persisting with the existing image means chasing a moving target. A clean baseline + structured validation is faster than chasing software ghosts.

---

## Test Environment and Scope

To remove environmental variables from the post-reimage validation, I deliberately set up a controlled test bench rather than testing in a production network. This matters because Wi-Fi and LAN performance is heavily influenced by surrounding infrastructure — and I wanted to measure the GB10's hardware, not the network around it.

### Wireless Interface Test Conditions

The Wi-Fi radio was associated with a **non-enterprise, non-secured residential Wi-Fi** for functional verification only — driver loaded, radio able to associate, authenticate, transmit, and receive. The objective was *driver and radio functional verification*, not benchmarking against enterprise wireless.

I want to be honest about this: Wi-Fi signal strength and throughput numbers from a residential test bench say nothing about how the GB10 will behave in a production deployment. Wi-Fi performance depends on access point coverage, signal-to-noise ratio, channel utilisation, surrounding interference, and the customer's security framework. None of that is modelled in a home Wi-Fi test.

### Wired Interface Test Conditions

The wired Ethernet test was a deliberate **"clean room" point-to-point setup** — a direct cable between the GB10 and a separate test workstation on an isolated subnet:

- **No upstream switching infrastructure** — single cable, direct connection between two NICs
- **No internet routing** — internet-isolated subnet
- **No IDS/IPS or deep packet inspection** in the path
- **No firewall, proxy, or content-filtering appliances**
- **No competing client load** — only the GB10 and the test peer

The purpose of this isolation was to remove all network infrastructure and security inspection layers from the variable space, producing an environment that exclusively measures the unit's own hardware behaviour.

### Implication for Production Deployment

This test confirms the hardware is healthy and is capable of operating within specification when integrated into a properly designed network. It does **not** predict production performance, because production performance is additionally influenced by the customer's network infrastructure, security stack, and wireless coverage.

If symptoms reproduce in production after a reimage like this, the test data narrows the investigation scope. Hardware and OS have been validated; subsequent investigation should focus on environment-side factors:

- Wireless access point coverage and placement
- Switch port configuration, VLANs, upstream link quality
- Performance characteristics of any security inspection layers (IDS/IPS, DPI, content filtering) in the network path

That's a much smaller search space than "the network is flaky." Controlled testing is how you get there.

---

## Findings (Pre-Remediation)

Before the reimage, the most important observations from the original software state:

| Observation                          | Severity        | Detail                                                                                                |
|--------------------------------------|-----------------|-------------------------------------------------------------------------------------------------------|
| Kernel panic during routine OS update | **High**        | `VFS: Unable to mount root fs` — consistent with a prior software update transaction that didn't complete cleanly. |
| System time zone drift                | Medium          | Clock not synced to local time zone, complicating log correlation across systems.                     |
| Inferred root cause                   | Working theory  | OS likely left in a partially-updated state, producing the symptoms commonly described as "intermittent network issues" — particularly when network drivers or kernel modules are out of alignment. |

None of these indicate a hardware defect. They're consistent with an OS that wasn't fully synchronised — which is exactly what a clean reinstall fixes.

---

## Post-Remediation Validation Results

Following the rebuild, I validated both interfaces with structured hardware diagnostics covering OSI Layer 1 through Layer 4:

| Test                              | Interface                     | Result    | Notes                                              |
|-----------------------------------|-------------------------------|-----------|----------------------------------------------------|
| Driver initialisation             | Realtek RTL8127 (Wired)       | ✅ PASS   | Driver `r8127` loaded cleanly                      |
| Driver initialisation             | Wi-Fi radio                   | ✅ PASS   | Associated with test SSID                          |
| Link establishment & negotiation  | Wired Ethernet                | ✅ PASS   | 2.5 Gbps Full Duplex auto-negotiated               |
| Sustained latency (60 sec)        | Wired Ethernet                | ✅ PASS   | Sub-millisecond, 0% packet loss                    |
| Auto-negotiation symmetry         | Wired Ethernet                | ✅ PASS   | No duplex mismatch                                 |
| Flow control (pause frames)       | Wired Ethernet                | ✅ PASS   | Symmetric, negotiated RX/TX on                     |
| Path MTU verification             | Wired Ethernet                | ✅ PASS   | Standard 1500-byte MTU verified end-to-end         |
| Error counter analysis (15 sec)   | Wired Ethernet                | ✅ PASS   | Zero RX/TX errors, drops, CRC errors               |
| Link stability (carrier flaps)    | Both                          | ✅ PASS   | Zero unexpected carrier transitions                |
| LLDP neighbour discovery          | Wired Ethernet                | ✅ PASS   | Test peer correctly identified                     |
| Wi-Fi association & reachability  | Wi-Fi radio                   | ✅ PASS   | Connected, gateway reachable                       |
| **Overall hardware verdict**      | **Both interfaces**           | ✅ **HEALTHY** | All hardware operating within specification    |

The Realtek RTL8127 auto-negotiated to **2.5 Gbps full duplex** against the test peer (an Intel I226-LM, which tops out at 2.5G — the GB10's NIC actually supports up to 10 GbE on a multi-gig switch port). Zero error counters over the test window, zero unexpected carrier changes, no abnormal entries in the kernel logs.

That's the answer I needed: **the hardware works.** The original symptoms were software state, not a hardware fault.

---

## Remediation Performed

Now for the meat — the actual reimaging procedure.

### Step 1: Obtain and verify the DGX OS recovery image

The Dell DGX OS A01 Recovery Image is gated behind NVIDIA Enterprise Support or Dell Pro Support entitlement. Once you have the ISO:

```bash
# Verify the MD5 before doing anything
md5sum Dell_Pro_Max_with_GB10_FCM1253_*_DGX_OS7_A01_Recovery_Image.iso
```

Compare against the published checksum on the download portal. A corrupted ISO will fail mid-install, which is a bad time to find out.

### Step 2: Create the bootable USB (Windows + Rufus)

**Practitioner recommendation: use Rufus on a Windows machine.** This is the method that worked reliably for me in the field.

I initially attempted to create the bootable USB using `dd` on Linux — the pattern most Linux practitioners default to for install media. **That path did not work reliably.** The first flash appears to succeed and the USB even boots on the target machine, but the moment you need to re-flash the same stick (which happens often when troubleshooting a failed install), Linux's storage stack falls over. GNOME's `udisks2` daemon keeps holding the device open even after `umount`, `wipefs` fails with "device or resource busy," and in the worst case the USB controller enters read-only mode from which Linux cannot recover. I burned considerable time on this before switching to Rufus and never looking back.

Rufus accesses the USB device at a lower level than Linux's `udisks2` stack, sidesteps the auto-mount tug-of-war, and can rescue sticks that Linux has effectively locked out. It also verifies the write on completion, which `dd` does not do by default. For field engineering work on the GB10, **Rufus on Windows is the recommended method**.

**Steps:**

1. Download **Rufus** from [https://rufus.ie](https://rufus.ie) (free, portable, no install required)
2. Plug in your USB stick — **128 GB or larger recommended**. Use a quality branded stick (Samsung BAR/FIT Plus, Kingston DataTraveler Kyson, or SanDisk Extreme Pro). Budget SanDisk Ultras and Cruzer variants have a nasty habit of entering read-only mode after a few flashes.
3. Launch Rufus as Administrator (right-click → **Run as administrator**)
4. Configure Rufus with the following settings:
   - **Device**: your USB stick — double-check the size and label. Do **not** pick your system drive.
   - **Boot selection**: click **SELECT**, then choose the Dell DGX OS recovery ISO
   - **Partition scheme**: `GPT`
   - **Target system**: `UEFI (non CSM)`
   - **File system**: `NTFS` (Rufus's default — this field is mostly cosmetic since Rufus will use DD-mode write internally for hybrid ISOs like this one)
5. Click **START**
6. When Rufus prompts about write mode, choose **"Write in DD Image mode"** — not ISO mode. Default ISO mode mangles hybrid ISOs like the DGX OS recovery image.
7. Wait for it to complete. Typical time is 2–5 minutes for a ~10 GB ISO on USB 3.2 Gen 1.
8. When Rufus shows **READY**, safely eject the USB from Windows.

> **On Linux `dd`:** if you're familiar with the `sudo dd if=... of=/dev/sdX bs=4M` pattern from creating other Linux install media, it is tempting to use it here. Save yourself the pain. The DGX OS recovery ISO's hybrid layout, combined with GNOME's aggressive auto-mount behaviour and `udisks2`'s device locking, makes this pattern unreliable in practice — especially for re-flashes after a failed install attempt. Troubleshooting the USB will consume more time than simply walking over to a Windows machine and running Rufus. This is one of those cases where the "purer" Linux workflow costs more than it delivers.

### Step 3: BIOS pre-flight

Before booting from the USB, enter the BIOS (tap `F2` at the Dell logo) and:

- **Disable Fast Boot.** On AMI/Aptio firmware on this ARM64 platform, Fast Boot can skip USB enumeration entirely, causing the system to silently fall through to the internal drive even when you press `F7`. This will waste a lot of your time if you don't catch it.
- **Check Secure Boot.** If it's enforced and the recovery ISO's bootloader isn't in the trusted DB, disable it temporarily for the install.
- **Verify USB Storage Device** is enabled and present in the boot order.

### Step 4: NIST 800-88 sanitization (the step that fixed my reimage)

This is the step that saved my reimage attempts. After my first reimage failed mid-install in `chroot.sh`, I traced it to leftover state on the internal NVMe — partition table residue or possibly TCG Opal encryption metadata from the previous install that Linux-level wipes (`wipefs`, `sgdisk --zap-all`, `dd if=/dev/zero`) couldn't reach.

The Dell BIOS on this platform exposes **NIST 800-88 Clear** for the internal NVMe directly. From BIOS:

> **Security → Media Sanitization Configuration → Method Type: Clear → Specification: NIST 800-88 → Start**

This issues a firmware-level secure erase across all user-addressable LBAs, which wipes any controller-side state Linux can't touch. On a 2 TB KIOXIA EG6 (which is what this platform ships with), it took roughly 10–15 minutes.

After sanitization, the subsequent install completed cleanly. This is also a nice talking point for customers in compliance-heavy verticals — NIST 800-88 is the U.S. NIST media sanitization standard.

### Step 5: Boot the installer

1. Insert the USB into a port **directly on the unit** (not a hub).
2. Power on and **tap `F7` repeatedly** — start before the Dell logo appears and keep tapping until the boot menu shows. Don't hold the key; tap it 2–3 times per second.
3. Select **`UEFI: USB Hard Drive, Partition 2`** from the boot menu. The "Partition 2" part is normal — hybrid ISOs create multiple partitions on the USB, and the EFI bootloader lives on partition 2.
4. From the installer GRUB, choose **DGX Spark Installation Options**.
5. From the submenu, choose **Install DGX OS 7.x for DGX Spark**.
6. Let it run unattended — about **25–30 minutes**. Installer is fully unattended; no clicks needed.
7. When it reboots, pull the USB.

### Step 6: First-boot setup and patching

Walk through the first-boot wizard (user account, EULA, network). Then bring the system fully current via the terminal:

```bash
sudo apt update && sudo apt upgrade -y && sudo reboot
```

Do **not** click any GNOME "Distribution Upgrade" prompt that may appear. If you want to suppress it permanently:

```bash
sudo sed -i 's/Prompt=.*/Prompt=never/' /etc/update-manager/release-upgrades
```

### Step 7: Set the time zone

```bash
sudo timedatectl set-timezone Asia/Singapore
timedatectl status
```

Substitute your zone as appropriate. This matters more than it seems — log correlation across multiple systems becomes painful when one of them is on UTC and you're chasing intermittent issues across machines.

---

## Recommendation and Next Steps

A clean reimage of a Dell Pro Max with GB10 is a recoverable operation — not a service event, not a return-to-Dell, not a hardware replacement. It takes about an hour end-to-end including the BIOS sanitization step.

A few practitioner notes I'll leave you with:

1. **Always keep a known-good install USB in your kit.** A failing USB at the customer site is the worst time to discover your stick has wear-protected itself. Branded sticks (Samsung BAR/FIT Plus, Kingston DataTraveler Kyson, SanDisk Extreme Pro) survive repeated flash cycles far better than the budget lines.
2. **NIST 800-88 sanitization is your friend** when Linux-level wipes fail to clear state. Most other platforms make you boot a vendor utility for this; on the GB10 it's right there in BIOS. Use it.
3. **DGX OS ≠ stock Ubuntu.** Always update via `apt` from the terminal. Disable the GNOME release-upgrade nag entirely if you can. This is the single most common cause of broken DGX OS installs in the field.
4. **After a reimage, validate before declaring victory.** A clean install with broken networking is still a broken system. Use a structured validation procedure rather than "it pings, ship it."
5. **For intermittent issues, controlled testing isolates the variable space.** Reimage plus clean-room validation is strong evidence that the hardware itself is healthy, narrowing remaining investigation to environment-side factors.

If you've been on the receiving end of a customer ticket reading "the GB10 has network issues," this is the methodology I'd run again. Reimage, validate in a clean room, then hand back with confidence and a structured next-step plan for the environment side.

---

## Appendix A: Technical Reference

| Attribute                          | Value                                                                                  |
|------------------------------------|----------------------------------------------------------------------------------------|
| System                             | Dell Pro Max with GB10 (FCM1253)                                                       |
| BIOS                               | AMI Aptio 5.36_2.1.0 (release 2025-09-23)                                              |
| Operating System                   | NVIDIA DGX OS 7.2.3 (Ubuntu 24.04 LTS — Noble Numbat — ARM64 base)                     |
| Kernel                             | 6.17.0-1018-nvidia                                                                     |
| Onboard Ethernet                   | Realtek RTL8127 5G/10GbE — PCI ID `10ec:8127`, driver `r8127` v11.014.00-NAPI          |
| Internal NVMe                      | KIOXIA EG6 2 TB                                                                        |
| Recovery image                     | `Dell_Pro_Max_with_GB10_FCM1253_*_DGX_OS7_A01_Recovery_Image.iso` (MD5 verified)       |
| Sanitization method                | NIST SP 800-88 Rev. 1 — Clear (firmware-level secure erase)                            |
| Test peer for wired validation     | Intel I226-LM 2.5 GbE NIC (Dell Pro Max 16 mobile workstation)                         |
| Test subnet                        | Isolated, point-to-point, 10.10.0.0/24, no internet routing                            |
| Time zone (post-remediation)       | Asia/Singapore (UTC+8)                                                                 |

---

*Posted on [LABDEMO](https://jayrbarrios.com) — practitioner notes on enterprise AI infrastructure deployment in Southeast Asia.*
