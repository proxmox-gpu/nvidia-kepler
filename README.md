# nvidia-kepler

Passthrough of an **NVIDIA GeForce Kepler-generation (GK1xx)** card — GT 710, GT 730, GT 740 and similar — to a Windows Server VM on a clean **Proxmox VE 9.2 (Debian 13)** install with driver **R470 (475.14)**, step by step, with ready-made bash scripts. Result: an OVMF/q35 VM owns the whole card, RDP sessions are rendered on the GPU and encoded to H.264 on the card's NVENC.

The card's model and chip are detected on every run (`lspci`/`pci.ids`); the resource mapping name is derived from the model (`gt710`, `gt740`). The scripts are not tied to a specific model.

> ⚠️ **Kepler + R470 only.** Tested on GT 710 and GT 730 (Windows Server 2022). Cards of other generations (Maxwell and newer) are **not tested**: `01-preflight.sh` rejects them. Windows Server 2025 + R470 is not verified: if it does not work, run the same procedure on Server 2022 (the scripts do not change).

## How it works

- Everything runs **on the PVE host as root**, using the scripts from this repository. The repository gets to the host via `git`.
- Windows is accessed **only through the QEMU Guest Agent** (`qm guest exec`, `agent/file-write`); the scripts do this themselves. No Windows administrator password is needed: the agent runs as SYSTEM.
- The only manual step is installing Windows in the noVNC console.
- Every script prints `[PASS]`/`[FAIL]`, a final `RESULT: PASS|FAIL`, a hint for the next step, and writes a full log to `logs/<script>-<time>.log` (not tracked by git). If something goes wrong, send that log for analysis.
- Windows output in the host console is always readable, including Cyrillic: CP866/UTF-8 are converted automatically (see [Guest output encoding](#guest-output-encoding)).

## Requirements

| What | Why / how to check |
| --- | --- |
| CPU and board with **VT-x + VT-d** (Intel) or **AMD-V + IOMMU** (AMD), enabled in BIOS | `host/01-preflight.sh` |
| Host console on **integrated graphics**, not on the card being passed through | once the card is bound to vfio-pci the console on it disappears (the web UI keeps working) |
| Card in a slot whose IOMMU group does not share devices with anything else | `host/04-verify-host.sh` |
| Proxmox VE 9.x, fresh install | `pveversion` |

**Limitations:** the card is given to a single VM; a VM with the card cannot be live-migrated; snapshots only without RAM. Kepler has no FLR, so every VM start logs `failed to reset PCI device …, but trying to continue` — **this is expected**.

**Pinned versions** (in `.env.example`):

| Component | Version | Verification |
| --- | --- | --- |
| virtio-win | **0.1.271** (`archive-virtio/virtio-win-0.1.271-1`) | SHA256: on first download the script prints the hash → verify → put it into `VIRTIO_SHA256` |
| NVIDIA driver | **475.14** Standard, Win10/11 x64 (R470, the last branch for Kepler) | SHA256 `d1e8401f…6dbd9bac2e` is hardcoded and always checked |

## Host preparation

Connect to the host via ssh, as root:

```bash
cd /root
git clone git@github.com:proxmox-gpu/nvidia-kepler.git     # or the https URL
cd nvidia-kepler
cp .env.example .env
nano .env          # parameters are documented inside the file
```

Run `git pull` before every work session.

## Steps

| # | Script | Where | Reboot | Time |
| --- | --- | --- | --- | --- |
| 1 | `host/01-preflight.sh` | host | — | 1 min |
| 2 | `host/02-iommu.sh` | host | (shared with step 3) | 1 min |
| 3 | `host/03-vfio.sh` → `host/03-vfio-check.sh` → `reboot` | host | **host, once** | 5 min |
| 4 | `host/04-verify-host.sh` | host | — | 1 min |
| 5 | `host/05-mapping.sh` | host | — | 1 min |
| 6 | `host/06-create-vm.sh` | host | — | 2 min |
| — | **Manual Windows installation** | noVNC | — | ~20 min |
| 7 | `host/07-guest-baseline.sh` | host → guest | — | 2 min |
| 8 | `host/08-attach-gpu.sh` | host → guest | VM | 3 min |
| 9 | `host/09-driver-iso.sh` | host | — | 2 min |
| 10 | `host/10-install-driver.sh` | host → guest | VM (at the end) | ~8 min |
| 11 | `host/11-verify-gpu.sh` | host → guest | — | ~7 min |
| 12 | `host/12-finalize.sh` (after the RDP test) | host → guest | — | 1 min |

Always run from the repository root: `./host/NN-name.sh`. `[y/N]` prompts can be skipped with `ASSUME_YES=1 ./host/…`.

---

### 1. Inventory

```bash
./host/01-preflight.sh
```

Checks the PVE version and VT-x/AMD-V, finds the NVIDIA card, its functions (video + HDMI audio), model and chip (must be Kepler, `GK…`), the state of IOMMU and interrupt remapping, and installs missing packages (`genisoimage`, `python3`, `curl`, `pciutils`). Writes `GPU=` and `IDS=` to `.env`.

Example for a GT 710 (your address and model will differ):

```
    08:00.0 VGA compatible controller [0300]: NVIDIA Corporation GK208B [GeForce GT 710] [10de:128b] (rev a1)  driver=nouveau
    08:00.1 Audio device [0403]: NVIDIA Corporation GK208 HDMI/DP Audio Controller [10de:0e0f] (rev a1)  driver=snd_hda_intel
    model: GeForce GT 710  chip: GK208B  resource mapping name: gt710
[PASS] Kepler (GK208B) - covered by this runbook and driver R470 475.14
[PASS] host console is not on the NVIDIA card (boot_vga=0)
```

- `is not Kepler (GK1xx)` — a card of another generation; this runbook does not cover it.
- `chip not recognised` — outdated `pci.ids`: run `update-pciids` and retry.

- `[WARN] … BOOT VGA` — the card is the primary display for the host console. Switch the primary video output to integrated graphics in BIOS; otherwise the local console goes dark after step 3.
- Several NVIDIA cards — put the one you need into `GPU=` (address without `.0`) and rerun.
- **Replacing the card** (another Kepler model) — step 1 (updates `IDS`), replace the `options vfio-pci ids=` line in `/etc/modprobe.d/vfio.conf` with the new `IDS` (step 3 does not touch a foreign list), steps 3–5, then 8–12. Delete the old mapping in Datacenter → Resource Mappings.

### 2. IOMMU

```bash
./host/02-iommu.sh
```

The PVE kernel enables Intel IOMMU by default and AMD-Vi is always on, so the script usually prints `IOMMU already active - nothing to change`. Only if `/sys/class/iommu` is empty on Intel does it add `intel_iommu=on` where the bootloader actually reads parameters from: `/etc/kernel/cmdline` + `proxmox-boot-tool refresh` (ZFS/systemd-boot) or `GRUB_CMDLINE_LINUX_DEFAULT` + `update-grub`. Existing parameters are preserved, with a backup next to the file (`*.bak-<time>`).

> The `dmesg | grep 'DMAR: IOMMU enabled'` check from older guides is not used: when IOMMU is enabled by default the line is absent, so the check falsely reports "disabled".

### 3. vfio-pci

```bash
./host/03-vfio.sh
./host/03-vfio-check.sh
reboot
```

Files are **not overwritten**: missing lines are appended, existing ones are left alone; a backup `<file>.bak-<time>` is made before any change. If `/etc/modprobe.d/` already contains another `options vfio-pci ids=` line, the script changes nothing and stops: merge the lines manually (one `ids=` list per host). Then the initramfs of all kernels is rebuilt.

Appended lines:

| File | Content |
| --- | --- |
| `/etc/modprobe.d/vfio.conf` | `options vfio-pci ids=<IDS>` + `softdep nouveau/nvidiafb/snd_hda_intel pre: vfio-pci` — vfio-pci claims the card before the stock drivers |
| `/etc/modprobe.d/blacklist-gpu.conf` | `blacklist nouveau`, `blacklist nvidiafb` |
| `/etc/modules-load.d/vfio.conf` | `vfio`, `vfio_iommu_type1`, `vfio_pci` (`vfio_virqfd` does not exist in kernels 6.2+) |

`03-vfio-check.sh` is a read-only check; reboot the host only on `RESULT: PASS`:

- `IDS` in `.env` match the card's actual functions;
- all required lines are present in the three files (ids, softdep, blacklist, modules);
- the effective modprobe configuration (`modprobe -c`) and conflicts: other files with `vfio-pci ids=`, `vfio_virqfd`, a vfio blacklist;
- **every** initramfs contains the configuration files and was rebuilt after they changed;
- IOMMU is enabled in the next boot's parameters (if it is not active yet);
- current driver binding: before the reboot `nouveau`/`snd_hda_intel` (expected), after it `vfio-pci`.

This is the **only host reboot**.

### 4. Host verification

```bash
./host/04-verify-host.sh
```

Pass criteria: `IOMMU active`, `only functions of the card in its IOMMU group`, both functions `-> vfio-pci`.

- Foreign devices in the group → move the card to another slot. **Do not use** `pcie_acs_override`: it breaks VM-to-host isolation.
- A function is not on `vfio-pci` → check `IDS` in `.env`, repeat step 3.

### 5. Resource mapping

```bash
./host/05-mapping.sh
```

Creates (or updates) `Datacenter → Resource Mappings → PCI` named `MAP` (empty in `.env` → derived from the model: `gt710`, `gt740`). The path has no function number → both functions go to the VM. The VM refers to the name, and PVE checks vendor/device/subsystem/IOMMU group on every start.

```
gt710
	map id=10de:128b,iommugroup=…,node=…,path=0000:08:00,subsystem-id=…
```

### 6. VM creation

```bash
./host/06-create-vm.sh
```

Downloads `virtio-win-0.1.271.iso` (if not present yet), prints its SHA256, checks that the `vioscsi\2k25` driver is present, and creates the VM:

| Parameter | Why |
| --- | --- |
| `--machine q35` | mandatory: the card sits in a PCIe port (`pcie=1`). On i440fx the driver fails with Code 43 |
| `--bios ovmf` + `efidisk0 … pre-enrolled-keys=1` | UEFI + Secure Boot (MS 2023 keys) |
| `--cpu host`, `--balloon 0` | memory of a VM with passthrough is pinned entirely |
| `virtio-scsi-single` + `iothread=1,discard=on` | PVE recommendation for Windows |
| `--vga virtio` | fallback noVNC console — **keep it**, the card becomes the second adapter |
| `--agent enabled=1` | all further steps go through the agent |
| disk format by `STORAGE` type | steps 7/10/12 take snapshots: on `dir`/`nfs`/`cifs` disks are created as `qcow2` (raw cannot snapshot there), on `lvmthin`/`zfspool`/`rbd`/`btrfs` the native format is used; thick LVM without `snapshot-as-volume-chain` is rejected. After creation the script checks `feature snapshot` |

Do not add: `viommu=…` to `machine` (a VM with the card will not start), `hidden=1`, `x-vga=1`, `romfile` — not needed for Kepler with driver ≥ 465.

### Windows installation (manual, noVNC)

PVE GUI → VM → **Console**:

1. **Start**, then immediately press any key at "Press any key to boot from CD or DVD…" (≈5 s; if you miss it, Reset).
2. Windows Server 2025 → **Desktop Experience** → Custom. The disk list is empty: **Load driver** → CD `virtio-win` → `vioscsi\2k25\amd64` (if step 6 reported that `2k25` is missing, use `vioscsi\2k22\amd64`).
3. Set the Administrator password and log in.
4. From the `virtio-win` CD run **`virtio-win-guest-tools.exe`** — virtio drivers (network, display, balloon) and the **QEMU Guest Agent**.
5. If there is no DHCP on the network, set the IP in the console (Server Manager → Local Server → Ethernet).

There is no need to enable RDP manually — step 7 does it.

> Server 2022 instead of 2025: a different ISO in `WIN_ISO`, driver `vioscsi\2k22\amd64`. Everything else is unchanged.

### 7. Guest baseline

```bash
./host/07-guest-baseline.sh
```

Waits for the agent, shows OS/network/problem devices, enables RDP (firewall rules by name `RemoteDesktop-UserMode-In-TCP/UDP` — independent of the Windows display language), sets `TermService` → Automatic and `CrashDumpEnabled=3` (small dump — fast reboot while debugging), checks port 3389 from the host, and takes the **`clean-os`** snapshot.

Pass criteria: `RDP enabled and listening on 3389`, `TCP <IP>:3389 reachable`. Log in via RDP once manually.

### 8. Attaching the card

```bash
./host/08-attach-gpu.sh
```

- checks that the VM is q35 without vIOMMU and that no other **running** VM holds the card;
- if an NVIDIA driver is already installed in the guest, disables it for one boot (`nvlddmkm Start=4`), otherwise it starts without MSI → BSOD loop;
- `qm shutdown` → `hostpci0: mapping=<MAP>,pcie=1` → `qm start` (a reference to a previous mapping is overwritten);
- shows the NVIDIA functions in the guest.

Expected on VM start (normal, Kepler has no FLR):

```
failed to reset PCI device '0000:01:00.0', but trying to continue as not all devices need a reset
```

In the guest before the driver: video is `Microsoft Basic Display Adapter`, `Error`, `CM_PROB_FAILED_ADD` (code 31) — **expected**. The `InstanceId` is written to the log.

### 9. Driver ISO

```bash
./host/09-driver-iso.sh
```

Downloads `475.14-desktop-win10-win11-64bit-international-whql.exe` **on the host**, checks the SHA256 against the pinned one, builds `local:iso/nvidia-475.14.iso` (label `NV47514`) and inserts it into the VM's CD drive on the fly. Faster and independent of the guest's network.

> After `qm rollback` to a snapshot taken before step 9 the ISO is not in the drive, and step 10 fails with `ISO_NOT_FOUND`. Repeat step 9 (an existing ISO is reused).

`NV_INSTALL_MODE=driver-only` additionally unpacks the package (`7z`) to install only `Display.Driver` (without GeForce Experience/ShadowPlay) — the option for a terminal server.

### 10. Driver installation

```bash
./host/10-install-driver.sh
```

The order is the most important thing in the whole runbook:

1. **`pre-driver`** snapshot;
2. copy the installer from the ISO, check SHA256 + Authenticode signature. If the signature is `UnknownError` because the **Entrust.net (2048)** timestamp root is missing (`TRUST_E_TIME_STAMP`, likely on newer Windows builds), the script downloads the root from `ctldl.windowsupdate.com`, checks SHA1 `503006…3431` and adds it to `LocalMachine\Root`;
3. MSI keys are created in advance, the installer runs **in the background** (`-s -noreboot`), and the host polls the exit code every 30 s (0 and 1 mean success);
4. **MSI again on both functions** (the installer may delete the key), RDP policies, `nvlddmkm Start=3`;
5. only now — VM reboot (with confirmation).

> ⛔ If the script prints `MSI/policies are NOT confirmed - do NOT reboot`, **do not reboot the guest**. Without MSI the Kepler driver in a VM runs on INTx, and Windows crashes with `0x116 VIDEO_TDR_FAILURE` 15–30 s after boot — forever.

If the agent disappeared during installation, the guest crashed: run `./host/rescue-bsod-loop.sh` or roll back with `qm stop <VMID> && qm rollback <VMID> pre-driver`.

### 11. Verification

```bash
./host/11-verify-gpu.sh
```

Pass criteria (all `[PASS]`):

- both functions `OK`, `MSISupported: 1`, IRQ like `4294967xxx(MSI)` (a negative number = MSI; `16(INTx)` means MSI is not enabled → `host/fix-msi.sh`);
- `nvidia-smi : NVIDIA GeForce <model>, 475.14, …, WDDM`;
- no BugCheck within 30 minutes, `nvlddmkm Start=3`, all three RDP policies = 1;
- 5 minutes of observation: the agent responds the whole time, no card resets (`vfio-pci …: resetting`) — the guest does not reboot by itself.

On success it restores `CrashDumpEnabled=7`. Observation length: `WATCH_SECONDS=600 ./host/11-verify-gpu.sh`.

### 12. RDP acceleration and finalization

1. Open a **new** RDP connection (the policies apply to new sessions).
2. Play a video (YouTube in Edge) → Task Manager → Performance → **GPU — NVIDIA GeForce <model>** shows load.
3. ```bash
   ./host/12-finalize.sh
   ```
   Looks for RdpCoreTS event **170** `AVC hardware encoder enabled: 1, encoder name is NVIDIA H.264 Encoder MFT`, takes the **`gpu-ok`** snapshot and ejects the driver ISO.

Operation: guest reboots and `qm shutdown`/`qm start` are safe; snapshots without RAM. After **any** NVIDIA driver update or slot/chipset change, run `./host/fix-msi.sh` before rebooting.

---

## Helper scripts

| Script | When |
| --- | --- |
| `host/gpu-status.sh` | quick status: host driver, VM config, kernel log for the card, NVIDIA functions in the guest |
| `host/diag-gpu.sh [--rom]` | the card is visible in the guest but does not start (code 43/10/31): compares the VM config with the runbook, reset methods, BAR/ROM/MSI, IOMMU group, interrupt remapping, kernel log; in the guest — problem code and status, driver package, `nvlddmkm`/Kernel-PnP events, `setupapi.dev.log`. Changes nothing. `--rom` (VM stopped) dumps the card ROM to `logs/` and checks for UEFI GOP |
| `host/dump-vbios.sh` | full card VBIOS via `nvflash64 --save` in the guest (read-only, the card is not flashed), when `diag-gpu.sh --rom` produces a truncated image. Put the "NVFlash for Windows" zip into `tools/nvflash.zip` (`NVFLASH_ZIP`) and pin its hash in `NVFLASH_SHA256`. Result: `logs/vbios-nvflash-*.rom` with integrity and UEFI GOP checks |
| `lib/rom_check.py FILE` | check any ROM dump: image chain, checksums, UEFI GOP, VBIOS version |
| `host/gx-test.sh` | check that guest output (Cyrillic) is readable in the host console |
| `host/rescue-bsod-loop.sh` | guest in a BSOD loop: catches the agent window and disables the driver (`nvlddmkm Start=4`) |
| `host/fix-msi.sh` | MSI + RDP policies + `Start=3` + reboot (after rescue, a driver update, a slot change) |
| `host/rollback.sh` | rollback: detach the card from the VM / return the card to the host / delete the mapping — interactively |

## Guest output encoding

A Russian-locale Windows returns the output of `cmd`, `reg`, `pnputil`, `certutil` through the agent in **CP866**, and PVE puts the bytes into JSON as latin-1 — without processing the console shows mojibake. Therefore all guest calls go only through the `gx` function (`lib/common.sh`) and the `lib/gx_decode.py` decoder:

- bytes are recovered from latin-1 and decoded **line by line**: strict UTF-8 first, CP866 on error;
- PowerShell scripts from `guest/` switch their output to UTF-8 while native utilities stay in CP866 — both are read correctly within one stream;
- logs in `logs/` are UTF-8;
- if autodetection is wrong, set `GUEST_ENCODING=cp866` (or `utf-8`) in `.env`.

Check: `./host/gx-test.sh` — localized strings such as the `dir` volume header and the local Administrators group name must be readable.

Scripts in `guest/*.ps1` are **ASCII only**: `agent/file-write` does not accept other characters (`Wide character in subroutine entry`).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| After driver installation the guest reboots every 1–2 min, the agent lives 15–30 s, `journalctl -k` shows `vfio-pci …: resetting` on every cycle | MSI not enabled / removed by the installer | `./host/rescue-bsod-loop.sh` → wait for a stable boot → `./host/fix-msi.sh` → `./host/11-verify-gpu.sh` |
| `failed to reset PCI device …, but trying to continue` | Kepler has no FLR | expected |
| `warning: VFIO dma-buf not supported in kernel …` | QEMU 11 + current kernel | harmless |
| `vfio …: group N used in multiple address spaces`, VM does not start | `viommu=…` in `machine` | `qm set <VMID> -machine q35` without `viommu` |
| `PCI device mapping not found for '<name>'` | typo in the mapping name | compare `MAP` with `/etc/pve/mapping/pci.cfg` |
| VM does not start: device busy | another running VM holds the card | stop it or remove its `hostpci` |
| Video `Error`, code 43 (`CM_PROB_FAILED_POST_START`), IRQ `INTx` | VM on i440fx (no PCIe) | switch to q35 + `pcie=1`, then `fix-msi.sh` (new InstanceId) |
| Video `Error`, code 43 (`CM_PROB_FAILED_POST_START`) on q35 + `pcie=1` | dirty card state (no reset method), VM differs from the runbook (`cpu`), no UEFI GOP in ROM | `./host/diag-gpu.sh`, with the VM stopped `./host/diag-gpu.sh --rom`; dirty card — power-cycle the host and `qm start` |
| `diag-gpu.sh --rom`: `ROM dump is TRUNCATED`, kernel log `Invalid PCI ROM header signature … got 0xffff` | the card's ROM BAR is not read completely; the guest gets the same truncated image | `./host/dump-vbios.sh` → on `COMPLETE` attach it via `romfile=` (see the script output); to experiment — `rombar=0` |
| Video — code 31 `Microsoft Basic Display Adapter` | driver not installed yet | steps 9–10 |
| `NVIDIA GeForce …`, code 14 `CM_PROB_NEED_RESTART` | driver waits for a reboot | step 10 (MSI) → reboot |
| Installer: `-2146869243` / signature `UnknownError` | Entrust.net (2048) root missing | step 10 handles it; manually — repeat step 10 |
| Installer refuses to install on Server 2025 / BSOD on boot with correct MSI | Server 2025 is not supported by the R470 branch | roll back to `clean-os` / recreate the VM on **Server 2022** |
| `lspci -nnk` after the host reboot shows `nouveau`, not `vfio-pci` | initramfs not updated / wrong `IDS` | check `IDS`, repeat step 3 and reboot |
| Step 3: `another vfio-pci ids= list exists` | `vfio.conf` has an `ids=` list from a previous card | replace it with `IDS` from `.env`, repeat step 3 |
| Step 10: `ISO_NOT_FOUND: no CD volume labelled NV47514` | driver ISO not in the drive (snapshot rollback, step 9 skipped) | step 9, then 10 |
| GUI: `The current guest configuration does not support taking new snapshots`, `qm snapshot` fails | a VM disk (often `efidisk0`) is raw on file-based storage | with the VM off: `qm disk move <VMID> efidisk0 <STORAGE> --format qcow2 --delete 1`, same for `scsi0` (and `tpmstate0`) |
| Agent does not respond | `virtio-win-guest-tools.exe` not installed / `QEMU-GA` service stopped | install from the virtio-win CD, check `qm config <VMID> \| grep agent` |
| Mojibake in the host console | encoding autodetection | `GUEST_ENCODING=cp866` in `.env`, `./host/gx-test.sh` |
| `nvidia-smi` not found | the Standard driver puts it only into DriverStore | the scripts find it themselves; manually — `C:\Windows\System32\DriverStore\FileRepository\nv_*\nvidia-smi.exe` |
| `utilization.gpu: [N/A]` | low-end Kepler (GK107/GK208) does not report load via nvidia-smi | use Task Manager / `GPU Engine` counters |

Guest BSOD code: `C:\Windows\Minidump\*.dmp`, System event 1001 (`The bugcheck was: 0x00000116 …`).

## Rollback

```bash
./host/rollback.sh
```

Step by step, with prompts: (1) detach the card from the VM — the driver and MSI in the guest are kept, reattach with `./host/08-attach-gpu.sh`; (2) return the card to the host — removes only the lines added by step 3 (the rest of the files is kept; an emptied file is deleted), rebuilds initramfs, reboots the host; (3) delete the mapping. VM snapshot rollback: `qm shutdown <VMID> && qm rollback <VMID> clean-os|pre-driver|gpu-ok`.

## Repository layout

```
.env.example         host/VM parameters and pinned versions (copy -> .env, not tracked by git)
lib/common.sh        shared functions: logging, PASS/FAIL, agent wait, gx, guest_ps, snapshots
lib/gx_decode.py     guest output decoder (CP866/UTF-8 -> UTF-8)
lib/rom_check.py     ROM/VBIOS dump check (images, checksums, UEFI GOP)
host/NN-*.sh         steps 1-12, run on the host in order
host/*.sh            helpers: gpu-status, diag-gpu, dump-vbios, gx-test, rescue-bsod-loop, fix-msi, rollback
guest/*.ps1          PowerShell for the guest (ASCII), copied and run through the agent
logs/                run logs (not tracked by git)
tools/               third-party utilities, e.g. nvflash.zip (not tracked by git)
```

## References

- [Proxmox VE Wiki — PCI(e) Passthrough](https://pve.proxmox.com/wiki/PCI(e)_Passthrough) — IOMMU, vfio-pci `ids`, `softdep`, blacklist, q35/OVMF requirements
- [Proxmox VE Admin Guide — Editing the Kernel Command Line](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#sysboot_edit_kernel_cmdline) — GRUB vs `proxmox-boot-tool`
- [Proxmox VE Admin Guide — Resource Mapping](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#resource_mapping)
- [Proxmox VE Wiki — Windows 2022 guest best practices](https://pve.proxmox.com/wiki/Windows_2022_guest_best_practices), [Windows VirtIO Drivers](https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers)
- [virtio-win archive 0.1.271](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.271-1/)
- [NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx) — GeForce 700/600 Series → your model → Windows 10 64-bit
- [NVIDIA — Support plan for Kepler-series GeForce GPUs](https://nvidia.custhelp.com/app/answers/detail/a_id/5202/) — R470 is the last branch for Kepler
- [Microsoft — Remote Desktop Session Host: Remote Session Environment policies](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-terminalserver) — `bEnumerateHWBeforeSW`, `AVC444ModePreferred`, `AVCHardwareEncodePreferred`
- [Microsoft — Line-Based vs. Message Signaled-Based Interrupts](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/enabling-message-signaled-interrupts-in-the-registry) — `MSISupported` key
