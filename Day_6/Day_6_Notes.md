# Day 6 — Lab Build: Kali + Metasploitable 2, Network Verification, Splunk Baselines

## Goal for the day
1. Import Kali and Metasploitable 2 into VirtualBox on one isolated network.
2. Confirm the two VMs can reach each other and that `nmap` works from Kali.
3. Snapshot every VM.
4. Write 3 baseline Splunk searches against the Windows Sysmon data already flowing in.

Kali already had Splunk (Universal Forwarder) installed from a previous day, so today's Kali work was just networking and tool checks, not a fresh install.

---

## 1. Metasploitable 2 — create and attach the VM

Reference: metasploitable2.com/virtualbox

1. **New VM in VirtualBox**
   - Name: `Metasploitable2` (any name works, but a clear name helps later)
   - Type: **Linux**
   - Version: **Ubuntu (64-bit)**
   - Memory: 512–1024 MB is enough — this is a deliberately old, lightweight target.
2. **Don't create a new disk.** When asked about a hard disk, choose **"Do not add a virtual hard disk."** You're attaching the pre-built one instead.
3. **Attach the existing disk:** Settings → Storage → select the controller → Add Hard Disk → **"Choose an existing disk"** → select the `.vmdk` from the extracted Metasploitable 2 folder.
4. **Host-only networking (the step that actually matters):** Settings → Network → Adapter 1 → **Host-Only Adapter**. If no host-only network exists yet, create one first in VirtualBox's global Tools menu.
   > This is the one setting that determines whether the lab is actually safe to run. Skipping it, or picking Bridged/NAT by mistake, would put a deliberately vulnerable VM on a real network.
5. **Log in** with the default Metasploitable credentials (`msfadmin` / `msfadmin`).
6. **Verify the IP address** with `ifconfig`. Confirmed result for this build:

   ```
   eth0  inet addr:192.168.56.101  Bcast:192.168.56.255  Mask:255.255.255.0
   ```

   → **Metasploitable 2 = `192.168.56.101`** on the `192.168.56.0/24` host-only network.

---

## 2. Kali — confirm it's on the same network

Reference: metasploitable2.com/kali-linux

1. **Install or confirm Kali.** If you already have a Kali VM (this lab did), reuse it instead of importing a second one.
2. **Attach the identical host-only network** that Metasploitable 2 uses. This is a common trap worth repeating: *two VMs set to "Host-Only" on two different host-only networks cannot see each other, even though the label looks the same.* Both adapters must point at the same named host-only network in VirtualBox.
3. **Verify connectivity** from a Kali terminal:

   ```bash
   ping -c 4 192.168.56.101
   ```

   Four replies confirm the network path works before moving on to scanning.

   > **If you get no replies:** it is almost always a network-adapter mismatch (see step 2), not a firewall — Metasploitable 2 ships with no firewall enabled by default.

4. **Confirm tooling:**

   ```bash
   nmap --version
   ```

   `nmap` ships with Kali by default, so this should succeed immediately with no install step.

5. **Run the first real scan:**

   ```bash
   nmap -sV 192.168.56.101
   ```

### Actual scan result (for the record)

```
Nmap scan report for 192.168.56.101
Host is up (0.0015s latency).
Not shown: 977 closed tcp ports (reset)
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login
514/tcp  open  shell       Netkit rshd
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp open  vnc         VNC (protocol 3.3)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
```

**Why this scan result matters, beyond "it worked":**
- A version-detection scan (`-sV`) returning open ports *and* named service versions (not just "open/closed") is the sign the lab is fully wired up — this is the baseline reconnaissance step before any vulnerability scanning or exploitation.
- `vsftpd 2.3.4` on port 21 is the classic Metasploitable backdoor (CVE-2011-2523) used later in the 40-day plan (the vsftpd scan/exploit/remediate/verify exercise). Seeing it confirmed here on Day 6 means that exercise's target is already live and correctly scoped.
- `1524/tcp bindshell "Metasploitable root shell"` and the old, unpatched versions across the board (Samba 3.x, ProFTPD 1.3.1, UnrealIRCd, Tomcat) are what make this box deliberately exploitable — useful to recognize at a glance later when a vulnerability scanner reports CVEs against these same services.

Full walkthrough of reading these results (external reference): metasploitable2.com/tutorials/nmap

---

## 3. Snapshot every VM

Before doing anything further (scanning, exploiting, installing agents), snapshot Kali, Metasploitable 2, and the Windows VM. This is the "clean" checkpoint to roll back to if a later exercise (hardening, exploitation) breaks something.

---

## 4. Splunk — 3 baseline searches

These run against the Sysmon data already being forwarded from the Windows VM. All three were run and verified; actual results are included below.

### a) Top processes (Sysmon EventCode 1 — process creation)

```spl
index="win" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 | top Image
```

**Result (top entries, by count):** `svchost.exe` (255), `splunk-powershell.exe` (215), `cmd.exe` (178), `splunkd.exe` (171), `btool.exe` (131), plus several more `SplunkUniversalForwarder` helper processes, and `taskhostw.exe`.

→ As expected, the Splunk Universal Forwarder's own helper binaries dominate the top of the list on a lightly-used lab VM — worth remembering so they aren't mistaken for suspicious activity later when hunting for genuinely unusual processes.

### b) Logons

**As planned:** Windows Security event 4624 (successful logon), grouped by account:

```spl
index="win" EventCode=4624 | stats count by Account_Name
```

**As actually run this session** (a Sysmon-based variant, grouping unique logon sessions by user instead of the raw Security event):

```spl
index="win" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" LogonGuid="*" | top limit=20 User
```

**Result:** `NT AUTHORITY\SYSTEM` (981, 44.6%), `NT SERVICE\SplunkForwarder` (562, 25.5%), `DESKTOP-XXXXXXX\Ankita` (553, 25.1%), `NT AUTHORITY\LOCAL SERVICE` (90, 4.1%), `NT AUTHORITY\NETWORK SERVICE` (13, 0.6%), `Window Manager\DWM-1` (3, 0.1%).

> **Note for next time:** both searches are valid "logon baseline" approaches but answer slightly different questions. `EventCode=4624` against the Windows Security log is the standard interview-ready answer for "how do you baseline logons in Splunk" — it's the authoritative Windows logon-success event. The Sysmon/`LogonGuid` version instead counts *processes* tied to each logon session, which is really a process-ownership view, not a pure logon-event count. Worth running both side by side on a future day and writing one line on when you'd reach for each.

### c) Network connections (Sysmon EventCode 3)

```spl
index="win" source="WinEventLog:Microsoft-Windows-Sysmon/Operational" | where EventCode=3 | table Image, DestinationIp, DestinationPort
```

**Result:** 24 events, almost entirely `OneDrive.exe`, `OneDriveStandaloneUpdater.exe`, and `Microsoft.SharePoint.exe` connecting outbound to Microsoft IP ranges (`74.144.159.195`, `52.123.128.14`, `204.79.197.203`, etc.) on ports `443` and `80`.

→ This is a clean, quiet baseline: normal cloud-sync traffic from stock Windows/Office components, with no unexpected destinations or ports. This is exactly the kind of "known-good" baseline worth keeping, so that an unfamiliar destination IP or an unexpected process making outbound connections stands out clearly in a later detection exercise.

---

## Key takeaway

By the end of Day 6: Kali and Metasploitable 2 are on the same isolated `192.168.56.0/24` host-only network, confirmed reachable (`ping`, `nmap -sV`), both snapshotted, and three Splunk baselines (processes, logons, network connections) are documented with real output — not just the commands. The baselines matter as much as the scan: without knowing what "normal" looks like on this Windows VM, a later detection exercise has nothing to compare against.
