# Lab 2 -- A Windows guest, and a network between them

Pair: <Surname> / <Partner>  Driver first half: <Surname>
Machine: host laptop (HP OMEN 16), guests `osarch-ubuntu` + `osarch-win11` (Windows 11 Enterprise Evaluation)
Date: 12.12.2026

## What I did

1. Network mode: **NAT Network** `osarch-net`, 10.0.50.0/24, VirtualBox DHCP.

   | Mode | Guest <-> guest | Internet | Why not / why |
   |---|---|---|---|
   | NAT (Lab 1 default) | no -- each VM gets its own private 10.0.2.0/24 behind its own NAT | yes | the two guests cannot see each other |
   | Host-only | yes | no | no `apt`, no Windows Update |
   | Bridged | yes | yes | guests appear on the campus Wi-Fi with their own MACs; the campus network filters unknown MACs, and it exposes the guests to the whole network |
   | Internal | yes | no | no internet |
   | **NAT Network** | **yes** | **yes** | one shared virtual subnet behind one NAT -- exactly the requirement, independent of the physical network |

   ```powershell
   VBoxManage natnetwork add --netname osarch-net --network "10.0.50.0/24" --enable --dhcp on
   VBoxManage natnetwork modify --netname osarch-net --port-forward-4 "ubuntu-ssh:tcp:[127.0.0.1]:2222:[10.0.50.10]:22"
   VBoxManage modifyvm osarch-ubuntu --nic1 natnetwork --nat-network1 osarch-net --natpf1 delete ssh
   # fixed addresses by MAC, so the port forward and the ping targets never move
   VBoxManage dhcpserver modify --network=osarch-net --mac-address=08:00:27:C1:A1:EA --fixed-address=10.0.50.10
   VBoxManage dhcpserver modify --network=osarch-net --mac-address=08:00:27:78:AD:E1 --fixed-address=10.0.50.20
   ```

   Ubuntu moved to the new network: `10.0.50.10/24`, gateway `10.0.50.1`, internet OK.

2. Built the Windows 11 **evaluation** VM -- no licence key, no "activated" builds.
   Windows 11 refuses to install without TPM 2.0 and Secure Boot, so both are on:

   ```powershell
   VBoxManage createvm --name osarch-win11 --ostype Windows11_64 --basefolder D:\VMs --register
   VBoxManage modifyvm osarch-win11 --cpus 2 --memory 4096 --vram 128 --graphicscontroller vboxsvga --firmware efi `
       --nic1 natnetwork --nat-network1 osarch-net --audio-enabled off --usb-xhci on --mouse usbtablet
   VBoxManage modifyvm osarch-win11 --tpm-type=2.0
   VBoxManage modifynvram osarch-win11 inituefivarstore
   VBoxManage modifynvram osarch-win11 enrollmssignatures
   VBoxManage modifynvram osarch-win11 enrollorclpk
   VBoxManage modifynvram osarch-win11 secureboot --enable
   VBoxManage createmedium disk --filename D:\VMs\osarch-win11\osarch-win11.vdi --size 65536 --format VDI
   ```

   Allocation: 2 vCPU, 4 GiB (the Windows 11 minimum), 64 GiB (the Windows 11
   minimum) on D:. Installed with a **local account** ("Sign-in options -> Domain
   join instead"), no Microsoft account.
3. Recorded the addresses. Ubuntu over SSH from the host
   ([ip-addr-linux.txt](evidence/ip-addr-linux.txt)), Windows in an elevated
   PowerShell in the guest ([ipconfig-windows.txt](evidence/ipconfig-windows.txt)):

   ```bash
   ip addr; ip route          # enp0s3 10.0.50.10/24, default via 10.0.50.1
   ```

   ```powershell
   ipconfig /all              # 10.0.50.20, gateway 10.0.50.1
   ```

   The Windows guest has no Guest Additions (no shared clipboard or folders), so
   its output was sent to the host as text over HTTP: a helper on the host listens
   on `127.0.0.1:8000`, and NAT Network relays connections to the gateway
   `10.0.50.1` to the host's loopback. In the guest: `irm http://10.0.50.1:8000/lab2.ps1 | iex`.

4. Ping Linux -> Windows **failed** (part 1 of [ping-both-ways.txt](evidence/ping-both-ways.txt)):
   100% packet loss, but `ip neigh` showed `10.0.50.20 lladdr 08:00:27:78:ad:e1 REACHABLE`.
   So the Windows guest was up and answering ARP on the same network, and only the
   ICMP echo was being dropped. That points to Windows Defender Firewall, which
   blocks inbound ICMPv4 echo by default. Fixed with a rule for the lab subnet
   only; the firewall stays on ([firewall-icmp-rule.txt](evidence/firewall-icmp-rule.txt)):

   ```powershell
   New-NetFirewallRule -DisplayName "OSArch lab2: allow ICMPv4 echo from 10.0.50.0/24" `
       -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow `
       -RemoteAddress 10.0.50.0/24 -Profile Any
   Get-NetFirewallProfile | Format-Table Name, Enabled      # proves firewall is still on
   ```

5. Pinged both ways ([ping-both-ways.txt](evidence/ping-both-ways.txt)):

   ```bash
   ping -c 4 10.0.50.20       # Linux -> Windows, after the rule
   ```

   ```powershell
   ping -n 4 10.0.50.10       # Windows -> Linux
   ```

6. Memory overcommit experiment. Host counters were read through CIM, because
   `Get-Counter '\Memory\Available MBytes'` fails on this ru-RU host: counter
   names are localised. The same counters come from
   `Win32_PerfFormattedData_PerfOS_Memory`:

   ```powershell
   Get-CimInstance Win32_OperatingSystem | Select-Object TotalGiB, FreeGiB
   Get-CimInstance Win32_PerfFormattedData_PerfOS_Memory |
       Select-Object AvailableMBytes, PagesPersec, PageFaultsPersec, CommittedBytes, CommitLimit
   Get-CimInstance Win32_PerfFormattedData_PerfOS_PagingFile | Where-Object Name -eq '_Total'
   Get-Process VirtualBoxVM, VBoxHeadless          # how much of each guest is really in host RAM
   ```

   **Before** ([host-memory-before.txt](evidence/host-memory-before.txt)): both guests
   running as found (Ubuntu 2 GiB, Windows 6845 MiB).
   Then I shut both down cleanly, took the snapshot `lab2-network-ok` of the Windows
   VM, and over-allocated memory:

   ```powershell
   VBoxManage snapshot osarch-win11 take lab2-network-ok
   VBoxManage modifyvm osarch-ubuntu --memory 8192
   VBoxManage modifyvm osarch-win11  --memory 10240     # 8 + 10 = 18 GiB > 15.3 GiB host
   VBoxManage startvm osarch-ubuntu --type headless
   VBoxManage startvm osarch-win11  --type gui
   ```

   **After** ([host-memory-after.txt](evidence/host-memory-after.txt),
   [win-memory-after.txt](evidence/win-memory-after.txt)), plus each guest's own view:

   ```bash
   free -h                    # in Ubuntu: total 7.7Gi, used 454Mi
   ```

   ```powershell
   Get-CimInstance Win32_ComputerSystem   # in Windows: TotalGiB 9.98, FreeGiB 7.52
   ```

   **What the host did.** VirtualBox did **not** refuse: both VMs started with no
   error or warning (`VBox.log`: `RamSize ... 10.0 GiB` and `8.0 GiB`). The host
   took the pressure itself:
   - **Committed memory jumped and the page file grew.** Commit charge rose from
     26.6 to 36.6 GiB, and the commit limit from **28.3 to 37.6 GiB**: Windows
     enlarged `pagefile.sys` on its own so it could promise the extra 10 GiB.
     After the guests were stopped, the limit went back to 28.3 GiB.
   - **Paging bursts.** Peaks of **37 698** and **21 540 pages/s** while the guests
     booted. Before the experiment, at rest, it was 0–35 with one spike of 4 853.
     Available host memory fell to **396 MB** at one point.
   - **The guests did not notice.** Each guest saw its full allocation and plenty
     of it "free". Windows saw 7.5 GiB free out of 10, and Ubuntu 7.3 GiB.
     Neither guest swapped.

   Why it still worked: VirtualBox *reserves* all of a guest's RAM (private bytes
   10 533 MiB for Windows, 8 424 MiB for Ubuntu), but only pages the guest
   actually touches land in physical memory. Ubuntu idled at **266 MiB** resident
   out of 8 GiB. Windows touched far more (5.9 GiB resident) because it zeroes and
   caches memory during boot. There is no ballooning: the Windows guest has no Guest
   Additions, so the host cannot reclaim memory the guest is not using. All of it
   is paid for in host paging. If both guests really used their memory, the host
   would thrash. Overcommit works only until the guests use what they were promised.
7. Shut both down and returned the allocations to **Ubuntu 2 GiB, Windows 2 vCPU /
   4 GiB**, as justified in Lab 1 and above:

   ```powershell
   VBoxManage modifyvm osarch-ubuntu --memory 2048
   VBoxManage modifyvm osarch-win11  --memory 4096 --cpus 2
   ```

## Result

```
  host laptop (Windows 11, 15.3 GiB)  
  +--------------------------------------------------------------+
  |  VirtualBox NAT Network "osarch-net"  10.0.50.0/24, DHCP on  |
  |                                                              |
  |   osarch-ubuntu               osarch-win11                   |
  |   10.0.50.10                  10.0.50.20                     |
  |   08:00:27:C1:A1:EA           08:00:27:78:AD:E1              |
  |        |      ICMP echo both ways   |                        |
  |        +-------------+--------------+                        |
  |                      |                                       |
  |             gateway 10.0.50.1 (NAT engine)                   |
  |    127.0.0.1:2222 -> 10.0.50.10:22  (SSH from host)          |
  +----------------------|---------------------------------------+
                         NAT -> host Wi-Fi -> internet
```

| Ping | Result |
|---|---|
| Linux -> Windows, before the rule | 4 sent, 0 received, 100% loss (ARP: `10.0.50.20` REACHABLE) |
| Windows -> Linux | 4 sent, 4 received, 0% loss, <1 ms, TTL 64 |
| Linux -> Windows, after the rule | 4 sent, 4 received, 0% loss, ~1 ms, TTL 128 |
| Firewall profiles Domain / Private / Public | `Enabled True` before and after the rule |

| Measurement (host) | Before: 2 GiB + 6.7 GiB | After overcommit: 8 GiB + 10 GiB |
|---|---|---|
| Free physical memory | 0.92 GiB | 0.75 GiB (minimum seen: 396 MB) |
| Pages/sec | 0–35, one spike 4 853 | 15–6 003, spikes 21 540 and 37 698 |
| Committed / commit limit | 26.6 / 28.3 GiB | 36.6 / **37.6 GiB** (page file grew) |
| Page file usage | 15 % | 6 % (same data in a larger file) |
| Windows VM in host RAM (working set / private) | 5 933 / 7 083 MiB | 5 909 / 10 533 MiB |
| Ubuntu VM in host RAM (working set / private) | -- | 266 / 8 424 MiB |
| Guest's own view | Windows 6.67 GiB, 3.53 free | Windows 9.98 GiB, 7.52 free; Ubuntu 7.7 GiB, 7.3 available |

## What did not work the first time

**TPM silently not set.** I first passed `--tpm-type 2.0` inside one long
`modifyvm` command. It returned no error, but the `.vbox` file had no
`<TrustedPlatformModule>` element and `showvminfo` showed no TPM -- the Windows 11
installer would have stopped with "This PC can't run Windows 11". Setting it alone
as `--tpm-type=2.0` worked, checked with:
`Select-String TrustedPlatformModule D:\VMs\osarch-win11\osarch-win11.vbox` ->
`<TrustedPlatformModule type="v2_0" .../>`. Lesson: a command that prints nothing
did not necessarily do anything -- verify the setting, not the exit code.

**Fixed address did not apply at first.** The DHCP reservation for Ubuntu failed with
`DHCP server does not exist`: VirtualBox creates the NAT Network's DHCP server only
when the network first starts. Ubuntu took `10.0.50.3`, so the SSH port forward to
`10.0.50.10` led nowhere. After the network had started once, the reservation
worked; I restarted the network and the guest, and it came up on `10.0.50.10`.

**The VM was switched off in the middle of Windows Setup.** The window was closed
twice during installation: first with "Save the machine state" (21:04), then, after
resuming, with "Power off the machine" (21:07) -- a hard power cut. `VBox.log`:

```
00:12:44 ACPI: Reset initiated by ACPI                       <- Setup's own first reboot, normal
00:15:57 GUI: Request for close-action to save VM state.
...
00:02:50 GUI: Request for close-action to power VM off.     <- next run, mid-install
```

I expected "Windows installation cannot proceed", but after starting the VM again
Setup resumed from the disk at "Installing 33%". I also moved the disk first in the
boot order (`--boot1 disk --boot2 dvd`) so that a Setup reboot no longer lands on
"Press any key to boot from CD or DVD", where one stray key restarts the whole
installation. Lesson: during an install, minimise the VM window, never close it.

**The first ping from Linux to Windows timed out.** 100% loss. `ip neigh` still
showed `10.0.50.20 ... 08:00:27:78:ad:e1 REACHABLE`, which matches the Windows MAC
in `ipconfig /all`. So the network was fine and only the echo was being dropped.
`Get-NetFirewallRule` showed why: all the built-in "Echo Request - ICMPv4-In"
rules are `Enabled False`, and the network is in the **Public** profile. I did not
enable the broad built-in rule; I added one limited to `10.0.50.0/24`.

**`Get-Counter` did not work on the host.** It failed with "Указанные объекты не
найдены на этом компьютере": performance counter names are localised on a
Russian Windows, so `\Memory\Available MBytes` does not exist. Switched to
the CIM classes `Win32_PerfFormattedData_PerfOS_*`, which have the same names in
every language.

**The Windows VM was not at the allocation in this report.** When I started the
measurements it was running with **6845 MiB and 4 vCPU** (changed in the VirtualBox
GUI at some point during setup), not 4096 MiB / 2 vCPU. The "before" numbers were
recorded as found, and the allocation was set back to 2 vCPU / 4 GiB in step 7.

**ACPI shutdown was ignored by Windows.** `VBoxManage controlvm osarch-win11
acpipowerbutton` shut Ubuntu down within seconds. Windows was still running after
2 minutes, because a fresh desktop session does not act on the power button
straight away. Ran `Stop-Computer -Force` inside the guest instead.

**Windows Terminal could not start PowerShell after the reboot.** Win+X ->
Terminal opened a tab with `[error 3489660986 (0xd000003a) when launching
'%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe']`, in a new tab as
well. `cmd` started fine from Win+R, and `powershell` started from inside `cmd`,
so PowerShell itself was fine and only the Terminal's way of launching it failed.
The screenshots were taken from that `cmd` -> `powershell` window.

**Typed commands arrived garbled.** Commands sent to the guest as keystrokes
(`VBoxManage controlvm osarch-win11 keyboardputstring ...`) came out as
`CL:G-ate; ping ...` instead of `cls; Get-Date; ping ...`
([win11-typing-garbled.png](evidence/win11-typing-garbled.png)). At the same moment
an Edge first-run window opened in the guest and took focus, so part of the input
went there. The `ping` part still ran: Windows -> Linux 4/4. After Edge was closed, I
sent one command at a time and checked the screen after each.

**No Guest Additions, so no copy-paste out of the guest.** To keep the Windows output
as text and not screenshots, the host ran a small HTTP receiver on
`127.0.0.1:8000`, and the guest sent each command and its output to
`http://10.0.50.1:8000` (NAT Network relays the gateway address to the host's
loopback). `10.0.50.2`, which `natnetwork list` shows as the loopback mapping,
refused the connection from Ubuntu. The gateway address worked.

Also noted: the Windows computer name is the random `DESKTOP-3CKTF0G`, not
`osarch-win11`. That does not matter for this lab. Rename it before Lab 12
(`Rename-Computer osarch-win11 -Restart`) so that logs and evidence carry a
meaningful name.

## Evidence

- [x] [evidence/win11-install-47.png](evidence/win11-install-47.png) -- Windows Setup resumed after the hard power-off ("47% complete")
- [x] [evidence/win11-oobe-network.png](evidence/win11-oobe-network.png) -- out-of-box setup, network step, local account path
- [x] [evidence/win11-desktop-evaluation.png](evidence/win11-desktop-evaluation.png) -- installed desktop: watermark "Windows 11 Enterprise Evaluation, licence valid for 90 days, Build 26100" -- no key used
- [x] [evidence/ipconfig-windows.txt](evidence/ipconfig-windows.txt) -- edition (Enterprise Evaluation), `ipconfig /all`: 10.0.50.20, gateway 10.0.50.1, network profile Public
- [x] [evidence/ip-addr-linux.txt](evidence/ip-addr-linux.txt) -- `ip addr` / `ip route` in Ubuntu: 10.0.50.10/24, default via 10.0.50.1
- [x] [evidence/ping-both-ways.txt](evidence/ping-both-ways.txt) -- part 1 failing ping + ARP, part 2 Windows -> Linux, part 3 Linux -> Windows after the rule
- [x] [evidence/firewall-icmp-rule.txt](evidence/firewall-icmp-rule.txt) -- profiles enabled before, built-in echo rules disabled, the new rule (ICMPv4 type 8, remote 10.0.50.0/24), profiles still enabled after
- [x] [evidence/win11-collector-run.png](evidence/win11-collector-run.png) -- the collector running in the guest's elevated terminal
- [x] [evidence/win11-ipconfig.png](evidence/win11-ipconfig.png) -- guest screen: `ipconfig`, 10.0.50.20 / 255.255.255.0, gateway 10.0.50.1
- [x] [evidence/win11-ipconfig-vbox-window.png](evidence/win11-ipconfig-vbox-window.png) -- the same inside the VirtualBox window: title shows `osarch-win11 (lab2-network-ok)`
- [x] [evidence/win11-ping-linux.png](evidence/win11-ping-linux.png) -- guest screen: `ping -n 4 10.0.50.10`, 4/4 replies, ARP entry 08-00-27-c1-a1-ea
- [x] [evidence/win11-firewall-rule.png](evidence/win11-firewall-rule.png) -- guest screen: all three profiles `Enabled True`, rule `OSArch lab2` inbound allow, remote 10.0.50.0/255.255.255.0, ICMPv4 type 8
- [x] [evidence/ubuntu-ip-addr.png](evidence/ubuntu-ip-addr.png) -- console window, SSH into Ubuntu: `ip -br addr` 10.0.50.10/24, `ip route` default via 10.0.50.1
- [x] [evidence/ubuntu-ping-windows.png](evidence/ubuntu-ping-windows.png) -- console window, SSH into Ubuntu: `ping -c 4 10.0.50.20`, 4/4 replies, TTL 128
- [x] [evidence/win11-typing-garbled.png](evidence/win11-typing-garbled.png) -- typed input lost characters while another window had focus (see "What did not work")
- [x] [evidence/host-memory-before.txt](evidence/host-memory-before.txt) -- host memory with both guests at normal allocation
- [x] [evidence/win-memory-before.txt](evidence/win-memory-before.txt) -- Windows guest's own view before
- [x] [evidence/host-memory-after.txt](evidence/host-memory-after.txt) -- host memory at 18 GiB allocated: commit limit grew, paging bursts, per-VM resident vs reserved, boot-time series, Ubuntu `free -h`
- [x] [evidence/win-memory-after.txt](evidence/win-memory-after.txt) -- Windows guest's own view after: 9.98 GiB total, 7.52 GiB "free"
