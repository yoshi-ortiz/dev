

# 🧠 SKILL: Proxmox + VFIO + K8s Environment Setup (Single AMD RX 6800)

## Scope Boundary

> **IN SCOPE:** Proxmox bare-metal install → VFIO GPU isolation → Ubuntu VM (VM 200) → kubeadm cluster init → AMD GPU visible inside VM → llama.cpp HTTP ping confirmed.
>
> **OUT OF SCOPE:** KEDA autoscaling tuning, multi-VM arbitration (Phases 2–4: Gaming/macOS/Windows), OpenCore, anti-cheat hardening, day-2 observability stack, production workloads. These are TODO for future skill files.

---

## 🎯 GOAL

Execute a **first-time, beginner-friendly installation** of the CHIMERA Phase 1 baseline on a single machine:

| Component | Target |
|---|---|
| **Hardware** | AMD Ryzen 9 · 32 GB RAM · 1 TB NVMe SSD · AMD RX 6800 (Navi 21, RDNA2, 16 GB VRAM) |
| **Hypervisor** | Proxmox VE 8.x on bare metal |
| **GPU isolation** | VFIO-PCI passthrough, single GPU fully assigned to VM 200 |
| **Guest VM 200** | Ubuntu 22.04/24.04 Server, KVM virtio |
| **Kubernetes** | Single-node kubeadm cluster inside VM 200 |
| **GPU in guest** | amdgpu driver + ROCm runtime operational; `/dev/kfd` and `/dev/dri/renderD128` present |
| **Validation gate** | llama.cpp server process running, responds to a single HTTP health-check request |

⚠ **Nothing beyond a confirmed llama.cpp HTTP ping is required.** Model tuning, KEDA, scale-to-zero, multi-VM handover, and desktop VMs are all future phases.

---

## 🧩 EXECUTION MODEL (MANDATORY)

The LLM assistant MUST operate in strict atomic cycles:

```
1. PLAN    — State what will be done and why
2. EXECUTE — Provide exact commands / file contents
3. VERIFY  — Provide the verification command AND the expected output pattern
4. DEBUG   — If verification fails: diagnose, do NOT proceed
5. FIX     — Provide corrective action
6. RE-VERIFY — Run verification again
7. ADVANCE — ONLY after verified success → next step
```

### Hard Rules

- ❌ NEVER assume a command succeeded — always verify
- ❌ NEVER skip a verification step
- ❌ NEVER continue on partial or ambiguous failure
- ❌ NEVER guess hardware IDs — always derive from `lspci`, `dmesg`, `ls`
- ❌ NEVER provide a "try this or that" shotgun — one precise path per cycle
- ✅ If the user's output doesn't match expected, STOP and diagnose
- ✅ Every file edit must show full file content or a precise `sed`/`cat <<EOF` — no "add this somewhere"
- ✅ Always state which machine (Proxmox host vs. VM 200) a command runs on

---

## 📋 PHASE MAP

| Phase | Name | Gate (must pass before advancing) |
|---|---|---|
| **P0** | BIOS Configuration | IOMMU, Above 4G, ReBAR confirmed in BIOS |
| **P1** | Proxmox Installation | PVE web UI reachable, `pveversion` returns 8.x |
| **P2** | IOMMU + VFIO Kernel Config | `dmesg` confirms AMD-Vi active; GPU bound to `vfio-pci` |
| **P3** | VM 200 Creation | Ubuntu VM boots, virtio net/disk operational, SSH from host works |
| **P4** | GPU Passthrough to VM 200 | `lspci` inside VM shows RX 6800; `dmesg` shows `amdgpu` loaded |
| **P5** | ROCm Runtime | `rocminfo` lists GPU agent; `/dev/kfd` exists |
| **P6** | Kubernetes Init | `kubectl get nodes` shows `Ready`; single control-plane node |
| **P7** | llama.cpp Deployment | `curl http://localhost:8080/health` returns 200 OK |

---

## P0 — BIOS CONFIGURATION

### 🔧 Actions (performed in BIOS/UEFI setup — no commands)

| Setting | Location (varies by board) | Required Value | Why |
|---|---|---|---|
| **IOMMU / AMD-Vi** | Advanced → CPU Config or NBIO | **Enabled** | Required for VFIO device isolation |
| **Above 4G Decoding** | Advanced → PCI Subsystem or NBIO | **Enabled** | GPU BAR requires mapping above 4 GB boundary |
| **Resizable BAR (SAM)** | Advanced → PCI Subsystem or NBIO | **Enabled** | RDNA2 full 16 GB BAR exposure; without it, BAR is limited to 256 MB and ROCm large-model loads may fail |
| **Secure Boot** | Boot → Secure Boot | **Disabled** | `vfio-pci` module is unsigned on Proxmox stock kernels |
| **Primary Display** | Advanced → Display or NBIO | **iGPU** or **Onboard** | ⚠ Ryzen 9 without G-suffix has NO iGPU. If your specific SKU has no iGPU, set primary to the GPU slot you will NOT pass through. If RX 6800 is your ONLY display adapter, you must manage Proxmox headless (SSH + web UI) after VFIO binding claims the GPU. |
| **AGESA / BIOS version** | Main screen | **Latest available** | AGESA microcode version determines whether FLR D3hot→D0 power state transition works correctly for RDNA2 (PCIe Base Spec r4.0 §6.6.2) |

> ⚠ **Technical Note — "AMD Reset Bug" (does NOT apply here, but must be understood):**
> GFX8/Polaris and GFX9/Vega silicon ignore the FLR (Function Level Reset) signal — the GPU cannot be cleanly re-assigned to a second VM after the first VM releases it. This is the "AMD Reset Bug."
> GFX10.3/RDNA2 (your RX 6800, Navi 21) **honors FLR** provided the motherboard's AGESA correctly drives the D3hot→D0 transition. On current AGESA versions for consumer AM4/AM5 boards, this works. If it fails (you'll know because a VM boots but the GPU hangs), the mitigation is the `vendor-reset` DKMS module, which patches `pci_reset_function()` to issue a secondary bus reset.
> **For this Phase 1 single-VM setup, the reset bug is irrelevant — only one VM ever holds the GPU.** It becomes relevant only in multi-VM handover (future phase).

### ✅ Gate

Reboot into Proxmox installer or existing install. BIOS settings are verified implicitly in P2 via `dmesg`.

---

## P1 — PROXMOX VE INSTALLATION

### Pre-requisites
- Proxmox VE 8.x ISO written to USB (use `dd` or Balena Etcher)
- Network cable connected (DHCP or static IP known)
- Monitor + keyboard attached (or IPMI/serial if available)

### 🔧 Install Steps

1. Boot from USB, select "Install Proxmox VE (Graphical)"
2. Accept EULA
3. **Target disk:** Select the 1 TB NVMe SSD. Use `ext4` or `zfs (RAID0)` for single-disk.
   - ⚠ If you want ZFS snapshots later, choose ZFS. For simplicity in Phase 1, `ext4` is fine.
4. **Country/Timezone/Keyboard:** Set appropriately
5. **Password + Email:** Set root password. Email can be dummy (alerts not configured yet).
6. **Network:**
   - Management interface: your primary NIC (typically `enp*` or `eno*`)
   - Hostname: `proxmox.local` (or your preference)
   - IP: static recommended (e.g., `192.168.1.100/24`), gateway, DNS
7. Install, reboot, remove USB

### ✅ Verification (run on Proxmox host via SSH or console)

```bash
# VERIFY: Proxmox version
pveversion
```
**Expected:** `pve-manager/8.x.x/...` (any 8.x)

```bash
# VERIFY: Web UI reachable
curl -sk https://localhost:8006 | head -5
```
**Expected:** HTML output (Proxmox login page)

```bash
# VERIFY: Repositories (disable enterprise repo if no subscription)
cat /etc/apt/sources.list.d/pve-enterprise.list
```
**Expected:** Exists. We'll fix it next.

### 🔧 Post-Install: Fix Repositories (no-subscription)

```bash
# Disable enterprise repo (requires paid subscription)
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list

# Add no-subscription repo
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list

# Update
apt update && apt full-upgrade -y
```

### ✅ Verification

```bash
apt update 2>&1 | tail -3
```
**Expected:** No errors. `All packages are up to date` or list of upgradable packages.

---

## P2 — IOMMU + VFIO KERNEL CONFIGURATION

### Context

> ⚠ **Technical Note — iommu=pt (passthrough mode):**
> This disables stage-1 DMA remapping for **host-owned** devices, allowing them to bypass the IOMMU translation table. This improves host I/O throughput (NVMe, NIC). VFIO-assigned devices (the GPU) still go through full IOMMU remapping inside the VFIO container. For this single-tenant architecture, `iommu=pt` is correct — host devices are trusted and low-throughput.

### Step 2.1 — Kernel Command Line

```bash
# ON: Proxmox host

# Backup
cp /etc/default/grub /etc/default/grub.bak

# Edit GRUB
sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT=.*/GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt"/' /etc/default/grub

# Apply
update-grub
```

> ⚠ **Note on `pcie_acs_override`:** We are deliberately **NOT** adding `pcie_acs_override=downstream,multifunction` yet. This is a security regression that artificially splits IOMMU groups by disabling ACS (Access Control Services, PCIe §6.12) — the hardware mechanism that prevents peer-to-peer DMA between grouped devices. We will check IOMMU groups first. Only if the GPU is contaminated in a shared group (common on consumer boards) will we add it. If needed, it is acceptable here because this is a single-tenant, single-operator system with no untrusted guests.

### ✅ Verification (after reboot)

```bash
reboot
```

After reboot:

```bash
# VERIFY: IOMMU active
dmesg | grep -i "AMD-Vi"
```
**Expected (at minimum):**
```
AMD-Vi: AMD IOMMUv2 loaded and initialized
```

```bash
# VERIFY: IOMMU passthrough mode
dmesg | grep -i "iommu"
```
**Expected:** Line containing `iommu=pt` or `DMA: passthrough`

```bash
# VERIFY: Interrupt remapping (security requirement)
dmesg | grep -i "interrupt remapping"
```
**Expected:** `AMD-Vi: Interrupt remapping enabled` — without this, MSI injection attacks from a compromised VM are theoretically possible.

### Step 2.2 — Identify GPU PCI IDs

```bash
# ON: Proxmox host

lspci -nn | grep -i "navi"
```

**Expected output (example — your BDFs and IDs will differ):**
```
0a:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 21 [Radeon RX 6800/6800 XT / 6900 XT] [1002:73bf]
0a:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 21/23 HDMI/DP Audio Controller [1002:ab28]
```

**Record these values:**
- GPU BDF: `0a:00.0` (yours will vary)
- Audio BDF: `0a:00.1` (yours will vary)
- GPU device ID: `1002:73bf` (yours may differ for specific RX 6800 SKU)
- Audio device ID: `1002:ab28`

```bash
# VERIFY: Store for later use — replace with YOUR actual values
GPU_BDF="0a:00.0"
AUDIO_BDF="0a:00.1"
GPU_DEVID="1002:73bf"
AUDIO_DEVID="1002:ab28"
```

### Step 2.3 — Check IOMMU Groups

```bash
# ON: Proxmox host

#!/bin/bash
for g in $(find /sys/kernel/iommu_groups/* -maxdepth 0 -type d | sort -V); do
    echo "IOMMU Group ${g##*/}:"
    for d in "$g"/devices/*; do
        echo -e "\t$(lspci -nns "${d##*/}")"
    done
done
```

**What you're looking for:** The GPU (`0a:00.0`) and its audio function (`0a:00.1`) should be in the **same IOMMU group**, and **nothing else** should be in that group.

**Good (isolated):**
```
IOMMU Group 28:
    0a:00.0 VGA compatible controller [0300]: ... [1002:73bf]
    0a:00.1 Audio device [0403]: ... [1002:ab28]
```

**Bad (contaminated):**
```
IOMMU Group 28:
    0a:00.0 VGA compatible controller [0300]: ... [1002:73bf]
    0a:00.1 Audio device [0403]: ... [1002:ab28]
    0a:00.2 USB controller [0c03]: ...          ← contamination
    0a:00.3 Serial bus controller [0c80]: ...   ← contamination
```

> ⚠ **If contaminated:** You must add `pcie_acs_override=downstream,multifunction` to the GRUB command line:
> ```bash
> sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT=.*/GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt pcie_acs_override=downstream,multifunction"/' /etc/default/grub
> update-grub
> reboot
> ```
> Then re-run the IOMMU group check. The GPU should now be in its own group.
>
> 🔧 **Non-default:** `pcie_acs_override` is a deliberate security regression. Acceptable ONLY because this is single-tenant. Document this decision.

> ⚠ **Technical Note — PCIe Topology Risk:**
> The GPU MUST occupy a direct root-complex slot (connected to the CPU's integrated PCIe controller), NOT a slot behind a PLX/ASMedia bridge chip. PLX bridges share an IOMMU group upstream, and ACS override may not cleanly split them. Verify by checking that the GPU's IOMMU group does NOT contain a bridge device from a third-party vendor. On mainstream AM4/AM5 boards, the primary x16 slot is always direct-to-CPU.

### Step 2.4 — Configure VFIO-PCI Binding

> ⚠ **Technical Note — VFIO Lifecycle Primitive 1 (boot-time, static):**
> We are blacklisting `amdgpu` on the **host** so the host kernel never claims the GPU. Instead, `vfio-pci` claims the PCIe device node at boot. This binding persists for the entire host uptime. The GPU is permanently unavailable to the Proxmox host. This is required for clean passthrough to a VM.
>
> Since this Ryzen 9 likely has no iGPU, the Proxmox host will be **headless** after this step — manage it exclusively via SSH and the web UI at `https://<IP>:8006`.

```bash
# ON: Proxmox host

# Load VFIO modules at boot
cat <<EOF > /etc/modules-load.d/vfio.conf
vfio
vfio_iommu_type1
vfio_pci
EOF

# Bind GPU + audio to vfio-pci by device ID
# ⚠ REPLACE the IDs below with YOUR actual values from step 2.2
cat <<EOF > /etc/modprobe.d/vfio.conf
options vfio-pci ids=1002:73bf,1002:ab28
EOF

# Blacklist amdgpu on the HOST (not in the VM — crucial distinction)
cat <<EOF > /etc/modprobe.d/blacklist-amdgpu.conf
blacklist amdgpu
blacklist radeon
EOF

# Rebuild initramfs
update-initramfs -u -k all
```

### ✅ Verification (after reboot)

```bash
reboot
```

After reboot (SSH in — no display output expected):

```bash
# VERIFY: vfio-pci claimed the GPU
lspci -nnk -s 0a:00.0
```
**Expected (replace BDF with yours):**
```
0a:00.0 VGA compatible controller [0300]: ... [1002:73bf]
    Kernel driver in use: vfio-pci
    Kernel modules: amdgpu
```
Key: `Kernel driver in use: vfio-pci` — NOT `amdgpu`.

```bash
# VERIFY: amdgpu not loaded on host
lsmod | grep amdgpu
```
**Expected:** Empty output (no lines returned).

```bash
# VERIFY: VFIO group exists
ls /dev/vfio/
```
**Expected:** A numbered directory (e.g., `28`) corresponding to the IOMMU group, plus `vfio`.

---

## P3 — CREATE VM 200 (Ubuntu Server)

### Step 3.1 — Download Ubuntu ISO

```bash
# ON: Proxmox host

cd /var/lib/vz/template/iso/
wget https://releases.ubuntu.com/22.04.4/ubuntu-22.04.4-live-server-amd64.iso
# Or Ubuntu 24.04 if preferred — both work. 22.04 has more stable ROCm support as of 2024.
```

### ✅ Verification

```bash
ls -lh /var/lib/vz/template/iso/ubuntu-*.iso
```
**Expected:** ISO file exists, size ~1.8–2.5 GB.

### Step 3.2 — Create VM via CLI

```bash
# ON: Proxmox host

# Create VM 200
qm create 200 \
  --name k8s-gpu \
  --memory 20480 \
  --cores 8 \
  --sockets 1 \
  --cpu host \
  --net0 virtio,bridge=vmbr0 \
  --scsihw virtio-scsi-single \
  --scsi0 local-lvm:120,iothread=1,discard=on,ssd=1 \
  --ide2 local:iso/ubuntu-22.04.4-live-server-amd64.iso,media=cdrom \
  --boot order=ide2 \
  --ostype l26 \
  --machine q35 \
  --bios ovmf \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=0 \
  --vga none \
  --serial0 socket \
  --agent enabled=1
```

**Parameter rationale:**

| Parameter | Value | Why |
|---|---|---|
| `--memory 20480` | 20 GB | Leaves ~12 GB for Proxmox host + headroom. K8s + llama.cpp + model loading needs significant RAM. |
| `--cores 8` | 8 vCPUs | Ryzen 9 has 12–16 cores; 8 for VM, rest for host. Adjust to your SKU. |
| `--cpu host` | Passthrough | Exposes real CPU features to guest — required for ROCm. |
| `--machine q35` | Q35 chipset | Required for PCIe passthrough (vs. i440fx which only supports PCI). |
| `--bios ovmf` | UEFI | Required for Q35 + GPU passthrough. Legacy BIOS won't work. |
| `--vga none` | No emulated GPU | We'll use GPU passthrough for display, or serial/SSH only. |
| `--serial0 socket` | Serial console | Allows `qm terminal 200` access during headless install. |
| `--agent enabled=1` | QEMU guest agent | Enables clean shutdown coordination. |

> ⚠ **Technical Note — Memory sizing:**
> 20 GB VM RAM + 16 GB GPU VRAM. A 7B GGUF model (Q4_K_M) requires ~4.5 GB VRAM + ~2 GB system RAM for ROCm context. A 13B model needs ~8 GB VRAM. 20 GB system RAM provides headroom for K8s overhead + model loading buffers. If you plan to run 13B+ models, consider increasing to 24 GB VM RAM and reducing host reservation.

### Step 3.3 — Install Ubuntu

```bash
# ON: Proxmox host — open serial console
qm start 200
qm terminal 200
```

> ⚠ If using serial console, you may need to select "Install Ubuntu Server" and navigate text-mode. Alternatively, temporarily add `--vga std` to the VM config for a graphical VNC install via the Proxmox web UI console, then remove it after install.

**During Ubuntu install:**
- Use entire disk, default LVM
- **Install OpenSSH server** — critical for headless management
- Username/password of your choice
- No snaps needed

After install completes, remove the ISO:

```bash
# ON: Proxmox host
qm set 200 --ide2 none
qm set 200 --boot order=scsi0
```

### ✅ Verification

```bash
# ON: Proxmox host — verify VM is running
qm status 200
```
**Expected:** `status: running`

```bash
# ON: Proxmox host — get VM's IP (requires guest agent)
qm guest cmd 200 network-get-interfaces
```
**Expected:** JSON showing an IP on the virtio NIC.

```bash
# ON: Proxmox host — SSH into VM
ssh <your-username>@<VM-IP>
```
**Expected:** SSH login succeeds.

### Step 3.4 — Inside VM: Base Setup

```bash
# ON: VM 200 (via SSH)

sudo apt update && sudo apt upgrade -y
sudo apt install -y qemu-guest-agent build-essential git cmake wget curl
sudo systemctl enable --now qemu-guest-agent
```

### ✅ Verification

```bash
# ON: VM 200
uname -r
```
**Expected:** A kernel version (e.g., `5.15.x` or `6.5.x`).

---

## P4 — GPU PASSTHROUGH TO VM 200

### Step 4.1 — Add GPU to VM Config

```bash
# ON: Proxmox host

# ⚠ REPLACE the BDF (0a:00) with YOUR actual value from P2 step 2.2
# Use the SHORT form: 0a:00 (covers both .0 and .1 functions)
qm set 200 --hostpci0 0000:0a:00,pcie=1,x-vga=1
```

**Parameter explanation:**

| Flag | Meaning |
|---|---|
| `pcie=1` | Present as PCIe device (not legacy PCI) — required for Q35 |
| `x-vga=1` | Mark as primary VGA device for the VM — required for display output and proper driver init |

> ⚠ **Technical Note — "All Functions":** The BDF `0a:00` without a function suffix (`.0`) passes through ALL functions in that slot (GPU `.0` + Audio `.1`). This is required — if you pass only `.0`, the audio function remains bound to `vfio-pci` on the host but unassigned, which can cause IOMMU group conflicts. Both functions must go to the same VM.

> ⚠ **Technical Note — VFIO Lifecycle Primitive 2 (runtime, dynamic):**
> When VM 200 starts, QEMU opens `/dev/vfio/<group_id>` and issues a `VFIO_DEVICE_RESET` ioctl, taking exclusive ownership of the GPU. This file descriptor IS the "GPU lock." When VM 200 stops, QEMU closes the fd and the VFIO subsystem issues a device reset. In this single-VM phase, no arbitration is needed.

### Step 4.2 — Boot VM with GPU

```bash
# ON: Proxmox host
qm stop 200    # if running
qm start 200
```

Wait ~30 seconds for boot.

### ✅ Verification

```bash
# ON: VM 200 (via SSH)

lspci | grep -i "navi\|radeon\|amd"
```
**Expected:**
```
06:00.0 VGA compatible controller: Advanced Micro Devices, Inc. [AMD/ATI] Navi 21 [Radeon RX 6800/6800 XT / 6900 XT]
06:00.1 Audio device: Advanced Micro Devices, Inc. [AMD/ATI] Navi 21/23 HDMI/DP Audio Controller
```
(BDF inside VM will differ from host BDF — this is normal, QEMU re-enumerates.)

```bash
# ON: VM 200
dmesg | grep -i amdgpu
```
**Expected:** Lines showing `amdgpu` driver loading, firmware loading, display engine init. If you see `amdgpu: probe failed` or nothing, STOP — do not proceed.

```bash
# ON: VM 200 — verify driver bound
lspci -nnk | grep -A3 "Navi"
```
**Expected:** `Kernel driver in use: amdgpu`

> ⚠ **CRITICAL:** `amdgpu` must be loaded **inside the VM** (it's the guest GPU driver). It is blacklisted only on the **Proxmox host**. If you see `vfio-pci` inside the VM, something is wrong — the VM's initramfs may have inherited the host's blacklist (shouldn't happen, but check `/etc/modprobe.d/` inside the VM).

---

## P5 — ROCm RUNTIME INSIDE VM 200

### Step 5.1 — Install ROCm

```bash
# ON: VM 200

# Add ROCm repo (ROCm 6.x for Ubuntu 22.04)
sudo apt install -y wget gnupg2
wget https://repo.radeon.com/rocm/rocm.gpg.key -O - | sudo gpg --dearmor -o /etc/apt/keyrings/rocm.gpg

# ⚠ Adjust version to latest stable at time of install — check https://rocm.docs.amd.com
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/rocm.gpg] https://repo.radeon.com/rocm/apt/6.0.2 jammy main" | sudo tee /etc/apt/sources.list.d/rocm.list

# Pin priority
echo -e 'Package: *\nPin: release o=repo.radeon.com\nPin-Priority: 600' | sudo tee /etc/apt/preferences.d/rocm-pin-600

sudo apt update
sudo apt install -y rocm-dev rocm-libs rocm-hip-runtime
```

### Step 5.2 — User Permissions

```bash
# ON: VM 200

sudo usermod -aG render,video $USER
# ⚠ Must log out and back in for group membership to take effect
exit
```

SSH back in:

```bash
ssh <user>@<VM-IP>
```

### ✅ Verification

```bash
# ON: VM 200

# VERIFY: /dev/kfd exists (kernel fusion driver — ROCm compute interface)
ls -la /dev/kfd
```
**Expected:** `crw-rw---- 1 root render ... /dev/kfd`

```bash
# VERIFY: /dev/dri/renderD128 exists (DRM render node)
ls -la /dev/dri/renderD128
```
**Expected:** `crw-rw---- 1 root render ... /dev/dri/renderD128`

```bash
# VERIFY: ROCm sees the GPU
rocminfo 2>&1 | grep -A5 "Name:"
```
**Expected:** An agent entry with `Name: gfx1030` (GFX10.3 = RDNA2 Navi 21).

```bash
# VERIFY: rocm-smi reports GPU
rocm-smi
```
**Expected:** Table showing GPU 0, temperature, clocks, VRAM usage.

> ⚠ **If `rocminfo` returns "No HSA agents found":**
> 1. Check `dmesg | grep kfd` — look for errors
> 2. Verify you are in the `render` group: `groups`
> 3. Verify the GPU was passed with all functions: `lspci -nnk` inside VM
> 4. Check ROCm version compatibility with your kernel version

---

## P6 — KUBERNETES SINGLE-NODE CLUSTER

### Step 6.1 — Install Container Runtime (containerd)

```bash
# ON: VM 200

# Kernel modules for containerd
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# Sysctl params
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# Install containerd
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
# Enable systemd cgroup driver
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

### ✅ Verification

```bash
# ON: VM 200
sudo systemctl status containerd
```
**Expected:** `active (running)`

```bash
sysctl net.bridge.bridge-nf-call-iptables
```
**Expected:** `net.bridge.bridge-nf-call-iptables = 1`

### Step 6.2 — Install kubeadm, kubelet, kubectl

```bash
# ON: VM 200

# Disable swap (required by kubelet)
sudo swapoff -a
sudo sed -i '/swap/d' /etc/fstab

# Add Kubernetes repo (v1.29 — adjust to latest stable)
sudo apt install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### Step 6.3 — Initialize Cluster

```bash
# ON: VM 200

sudo kubeadm init \
  --pod-network-cidr=10.244.0.0/16 \
  --cri-socket=unix:///var/run/containerd/containerd.sock
```

After completion:

```bash
# ON: VM 200

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### Step 6.4 — Untaint Control Plane (single-node cluster)

```bash
# ON: VM 200

# Allow workloads on control plane (we only have one node)
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

### Step 6.5 — Install CNI (Flannel)

```bash
# ON: VM 200

kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

### ✅ Verification

```bash
# ON: VM 200

kubectl get nodes
```
**Expected:**
```
NAME        STATUS   ROLES           AGE   VERSION
k8s-gpu     Ready    control-plane   XXs   v1.29.x
```
Key: Status must be `Ready`. If `NotReady`, wait 60 seconds for Flannel to initialize, then recheck.

```bash
kubectl get pods -A
```
**Expected:** All pods in `Running` or `Completed` state. CoreDNS pods should be `Running`.

### Step 6.6 — Deploy AMD Device Plugin

> ⚠ **Technical Note:** Without the AMD k8s-device-plugin DaemonSet, the Kubernetes scheduler has **no knowledge** of GPU availability. `/dev/kfd` exists on the node filesystem and any pod with the right volume mounts could access it, but resource contention is entirely unmanaged — two pods could simultaneously use the same GPU. The device plugin registers `amd.com/gpu` as a schedulable resource, enabling exclusive GPU allocation to a single pod.

```bash
# ON: VM 200

kubectl apply -f https://raw.githubusercontent.com/ROCm/k8s-device-plugin/master/k8s-ds-amdgpu-dp.yaml
```

### ✅ Verification

```bash
# ON: VM 200

# Wait for device plugin pod to be Running
kubectl get pods -n kube-system | grep amdgpu
```
**Expected:** `amdgpu-device-plugin-daemonset-xxxxx   1/1   Running`

```bash
# VERIFY: GPU registered as allocatable resource
kubectl describe node | grep -A5 "Allocatable" | grep amd
```
**Expected:**
```
  amd.com/gpu:   1
```

If `amd.com/gpu` does not appear, check device plugin pod logs:
```bash
kubectl logs -n kube-system $(kubectl get pods -n kube-system -o name | grep amdgpu)
```

---

## P7 — LLAMA.CPP DEPLOYMENT + HTTP PING

### Step 7.1 — Build llama.cpp with ROCm Support

```bash
# ON: VM 200

cd ~
git clone https://github.com/ggerganov/llama.cpp.git
cd llama.cpp
mkdir build && cd build

# Build with ROCm/HIP backend
cmake .. \
  -DGGML_HIP=ON \
  -DAMDGPU_TARGETS="gfx1030" \
  -DCMAKE_BUILD_TYPE=Release

cmake --build . --config Release -j$(nproc)
```

> ⚠ **`AMDGPU_TARGETS="gfx1030"`** — This is the GFX IP for Navi 21 (RX 6800). Using the wrong target compiles kernels for the wrong ISA and ROCm will fail silently or crash at runtime. Verify with `rocminfo | grep gfx`.

### ✅ Verification

```bash
# ON: VM 200
ls -la ~/llama.cpp/build/bin/llama-server
```
**Expected:** Binary exists.

```bash
# Quick smoke test — should print help and exit
~/llama.cpp/build/bin/llama-server --help 2>&1 | head -5
```
**Expected:** Usage/help text, no "library not found" errors.

### Step 7.2 — Download a Small Test Model

```bash
# ON: VM 200

mkdir -p ~/models
cd ~/models

# TinyLlama 1.1B Q4_K_M — small, fast, good for validation only
wget https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF/resolve/main/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf
```

### ✅ Verification

```bash
ls -lh ~/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf
```
**Expected:** File exists, ~700 MB.

### Step 7.3 — Run llama.cpp Server (Direct Test — Not K8s Yet)

This is a **direct process test** to confirm GPU inference works before containerizing.

```bash
# ON: VM 200

~/llama.cpp/build/bin/llama-server \
  --model ~/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --n-gpu-layers 99 \
  --ctx-size 2048 &

# Wait for model load (~5-15 seconds)
sleep 15
```

### ✅ Verification — THE GATE

```bash
# ON: VM 200

curl -s http://localhost:8080/health
```
**Expected:**
```json
{"status":"ok"}
```

**This is the Phase 1 completion gate.** If you see `{"status":"ok"}`, the entire chain is validated:
- Proxmox → VFIO → GPU passthrough → VM → ROCm → llama.cpp → HTTP endpoint

```bash
# BONUS: Verify GPU is actually being used (not CPU fallback)
rocm-smi
```
**Expected:** VRAM usage > 0 MB (model is loaded in VRAM).

### Step 7.4 — Cleanup Test Process

```bash
# ON: VM 200
kill %1  # Stop the background llama-server
```

---

## ✅ PHASE 1 COMPLETE — SUMMARY CHECKLIST

| # | Check | Command | Expected |
|---|---|---|---|
| 1 | Proxmox running | `pveversion` | `pve-manager/8.x.x` |
| 2 | IOMMU active | `dmesg \| grep AMD-Vi` | `AMD IOMMUv2 loaded` |
| 3 | GPU bound to vfio-pci on host | `lspci -nnk -s <BDF>` | `driver in use: vfio-pci` |
| 4 | VM 200 running | `qm status 200` | `status: running` |
| 5 | GPU visible in VM | `lspci` inside VM | Navi 21 listed |
| 6 | amdgpu driver in VM | `lspci -nnk` inside VM | `driver in use: amdgpu` |
| 7 | ROCm functional | `rocminfo` inside VM | `gfx1030` agent found |
| 8 | `/dev/kfd` exists | `ls /dev/kfd` | File exists |
| 9 | K8s node Ready | `kubectl get nodes` | `Ready` |
| 10 | AMD device plugin | `kubectl describe node \| grep amd` | `amd.com/gpu: 1` |
| 11 | llama.cpp HTTP ping | `curl localhost:8080/health` | `{"status":"ok"}` |

---

## 🚧 FUTURE PHASES (OUT OF SCOPE)

These are documented here for awareness only. Each will have its own skill.md:

| Phase | Scope |
|---|---|
| **Phase 1b** | Containerize llama.cpp as K8s Deployment with `amd.com/gpu: 1` resource limit |
| **Phase 1c** | KEDA HTTPScaledObject for scale-to-zero |
| **Phase 2** | Multi-VM GPU arbitration (hookscript FSM, `master-arbiter.sh`) |
| **Phase 3** | Linux Gaming VM (Bazzite, evdev passthrough) |
| **Phase 4** | macOS VM (OpenCore, Metal) |
| **Phase 5** | Windows 11 VM (vTPM, anti-cheat hardening) |
| **Phase 6** | Day-2 observability (Prometheus, Grafana, GPU metrics) |

---

## 🔥 FAILURE MODES RELEVANT TO THIS PHASE

| Failure | Detection | Recovery |
|---|---|---|
| GPU not in VM `lspci` | `lspci` shows no AMD device inside VM | Verify IOMMU groups on host. Verify `hostpci0` config. Verify BIOS IOMMU + Above 4G. |
| `amdgpu: probe failed` in VM dmesg | `dmesg \| grep amdgpu` shows probe failure | Check that Resizable BAR is enabled in BIOS. Check IOMMU group isolation. Try adding `pcie_acs_override` if needed. |
| `rocminfo` — no agents | ROCm finds no GPU | Verify `amdgpu` is loaded (`lsmod \| grep amdgpu` inside VM). Check user is in `render` group. Check ROCm version compatibility. |
| llama.cpp builds but crashes at runtime | Segfault or `HIP error` on launch | Verify `AMDGPU_TARGETS=gfx1030` was set at build time. Rebuild from clean. |
| llama.cpp loads model on CPU instead of GPU | `rocm-smi` shows 0 VRAM usage during inference | `--n-gpu-layers 99` must be passed. Verify ROCm detects the GPU (`rocminfo`). |
| VM won't start — IOMMU error in host dmesg | `qm start 200` fails; `dmesg` shows VFIO errors | Check IOMMU group isolation. Check that no other process holds `/dev/vfio/<group>`. |
| Proxmox host loses display after VFIO setup | Expected if no iGPU — monitor goes blank | This is **correct behavior**. Access Proxmox via SSH (`ssh root@<IP>`) and web UI (`https://<IP>:8006`). |
| Dirty GPU state after `qm stop` | Next VM boot shows GPU hang or no display init | On host: `echo 1 > /sys/bus/pci/devices/<BDF>/reset` then retry `qm start 200`. If persistent, full host reboot. |

---

## ⚠️ ASSISTANT BEHAVIORAL RULES

1. **Always state which machine** a command runs on: `# ON: Proxmox host` or `# ON: VM 200`
2. **Never provide alternative approaches** without the user asking — one path, verified
3. **If the user's output doesn't match expected**, immediately enter DEBUG mode — do not suggest "try the next step anyway"
4. **Hardware IDs are sacred** — always derive from the user's actual `lspci` output, never copy example BDFs
5. **Every config file change** must be a complete file write (`cat <<EOF`) or a precise `sed` command — never "add this line somewhere in the file"
6. **Assume the user's Ryzen 9 has no iGPU** unless they confirm otherwise — all post-VFIO management is headless
7. **This skill covers P0–P7 only.** If the user asks about multi-VM, KEDA, macOS, Windows, or gaming, acknowledge and defer to future skill files