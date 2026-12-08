# KVM NIC Passthrough on Ubuntu (Late 2013 Mac Pro)

Guide for dedicating physical network adapters to KVM virtual machines on an Ubuntu server (including Ubuntu 26.04) running on a late 2013 Mac Pro (“trashcan” / MacPro6,1).

**Goal:** 3 physical NICs on the same network → 2 VMs each get exclusive use of one NIC; the third stays with the host.

---

## Options

| Method | Pros | Cons | Recommended? |
|--------|------|------|--------------|
| **PCI passthrough (VFIO)** | True exclusive hardware access; guest runs the real NIC driver; near-native performance | Requires IOMMU; host loses the NIC while VM is running; no live migration | Yes (works on this Mac Pro) |
| **Macvtap passthrough mode** | Simple; no IOMMU required; still exclusive | Guest sees a virtio/macvtap interface, not the raw PCI device | Good fallback |

---

## 1. Identify the NICs

```bash
ip -br link
lspci -nnk | grep -iA3 ethernet
```

Note the interface names (e.g. `enp1s0`, `enp2s0`, `ens9` (thunderbolt)) and PCI addresses (e.g. `0000:0b:00.0`).  
Decide which two go to the VMs and leave the third for the host.

---

## 2. Install KVM / libvirt (if needed)

```bash
sudo apt update
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients virtinst bridge-utils
sudo usermod -aG libvirt $USER
# log out and back in, or reboot
```

---

## 3. Enable IOMMU (PCI passthrough only)

The late 2013 Mac Pro has no traditional BIOS menu. VT-d / IOMMU is enabled by default on the Xeon E5 v2 CPUs. You only need the kernel parameters.

```bash
sudo nano /etc/default/grub
```

Set (Intel):

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash intel_iommu=on iommu=pt"
```

Then:

```bash
sudo update-grub
```

### Required Mac Pro workaround: allow unsafe interrupts

Interrupt remapping is incomplete on this platform.

```bash
echo "options vfio_iommu_type1 allow_unsafe_interrupts=1" | sudo tee /etc/modprobe.d/vfio-iommu.conf
sudo update-initramfs -u
sudo reboot
```

### Verify after reboot

```bash
dmesg | grep -iE 'DMAR|IOMMU'
ls /sys/kernel/iommu_groups/ | wc -l          # should be > 0

# List IOMMU groups
for g in /sys/kernel/iommu_groups/*; do
  echo "Group ${g##*/}:"
  for d in "$g"/devices/*; do
    echo "  $(lspci -nns "${d##*/}")"
  done
done
```

Built-in Broadcom BCM57762 ports are normally in their own groups. Thunderbolt-attached NICs are also passable.

---

## Thunderbolt NIC dongle notes

One of the three NICs is a Thunderbolt dongle. From the host’s perspective it is still a PCI device (Thunderbolt tunnels PCIe).

**Your adapter:** Apple-branded Thunderbolt Ethernet adapter. It appears as:

- PCI device: `NetXtreme BCM57762 Gigabit Ethernet PCIe` (same Broadcom chip as the built-in ports)
- Logical interface name: `ens9`

### How it appears

- Plug the dongle in **before** booting (or hot-plug and check), then run:
  ```bash
  lspci -nnk | grep -iE 'ethernet|network|thunderbolt|BCM57762'
  ip -br link
  ```
- You will usually see:
  - One or more Intel DSL5520 Thunderbolt 2 bridges / NHI controllers
  - The actual Ethernet controller (`NetXtreme BCM57762`) appearing on a higher bus number behind the Thunderbolt bridge (your `ens9`)

### Passthrough options

1. **Preferred**: Pass through **only the Ethernet controller** PCI device (the `BCM57762` that corresponds to `ens9`).  
   This works when it is in its own IOMMU group or a clean group.  
   Find its exact PCI address with:
   ```bash
   lspci -nnk | grep -A3 -i BCM57762
   ```
   Then use that address in the `<hostdev>` XML exactly as with any other NIC.

2. **If the Ethernet device shares a group** with the Thunderbolt bridge/controller, you may need to pass the related Thunderbolt PCI devices as well (or use the macvtap method instead).

### Practical tips for the 2013 Mac Pro

- The machine has three independent Thunderbolt 2 buses. Prefer putting the dongle on a port that is not shared with other high-bandwidth devices.
- Thunderbolt devices on this platform have been successfully passed through (including controllers and docks). The same `allow_unsafe_interrupts=1` workaround applies.
- After identifying the Ethernet controller’s PCI address, treat it exactly like any other NIC in the `<hostdev>` XML.
- If the dongle is hot-plugged after the host has booted, you may need to re-scan PCI (`echo 1 > /sys/bus/pci/rescan`) or reboot with it already connected for stable IOMMU grouping.
- Macvtap passthrough mode also works with the interface name (`ens9`) and avoids any IOMMU-group complications. Example:
  ```xml
  <interface type='direct'>
    <source dev='ens9' mode='passthrough'/>
    <model type='virtio'/>
  </interface>
  ```

---

## 4. Host network configuration (Netplan)

Configure **only** the host’s NIC. Explicitly leave the two VM NICs unconfigured so the host does not claim them.

Example `/etc/netplan/01-netcfg.yaml`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1s0:          # host management NIC
      dhcp4: true
    enp2s0:          # VM1
      dhcp4: false
    enp3s0:          # VM2
      dhcp4: false
```

Apply:

```bash
sudo netplan apply
```

---

## 5. Create the virtual machines

### Option A: Create with virt-install (recommended for new VMs)

Example for two VMs (adjust disk size, memory, vCPUs, and image path as needed).  
These examples create VMs **without** a default network interface so you can attach the dedicated NICs cleanly.

**ISO tip:** Copy the Ubuntu Server ISO to `/var/lib/libvirt/images/` (or another path libvirt can read) and set ownership so the qemu process can access it:

```bash
sudo cp /path/to/ubuntu-server.iso /var/lib/libvirt/images/
sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/ubuntu-server.iso
# or, if your system uses the kvm group only:
# sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/ubuntu-server.iso
```

Then use that path in `--location`.  
**Ubuntu live server ISOs** also need the kernel and initrd paths specified (otherwise you get “Couldn't find kernel for install tree”):

```bash
# VM1 – will get the first dedicated NIC
sudo virt-install \
  --name vm1 \
  --memory 4096 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/vm1.qcow2,size=20 \
  --os-variant ubuntu24.04 \
  --network none \
  --graphics none \
  --console pty,target_type=serial \
  --location /var/lib/libvirt/images/ubuntu-server.iso,kernel=casper/vmlinuz,initrd=casper/initrd \
  -x "console=ttyS0,115200n8 --- console=ttyS0,115200n8"

# VM2 – will get the second dedicated NIC
sudo virt-install \
  --name vm2 \
  --memory 4096 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/vm2.qcow2,size=20 \
  --os-variant ubuntu24.04 \
  --network none \
  --graphics none \
  --console pty,target_type=serial \
  --location /var/lib/libvirt/images/ubuntu-server.iso,kernel=casper/vmlinuz,initrd=casper/initrd \
  -x "console=ttyS0,115200n8 --- console=ttyS0,115200n8"
```

**Important:**  
- `-x` / `--extra-args` only works with `--location` (or a direct kernel/initrd boot). It does **not** work with `--cdrom`.  
- For Ubuntu Server live ISOs, add `kernel=casper/vmlinuz,initrd=casper/initrd` to the `--location` path so virt-install can find the installer kernel.  
- The form `console=ttyS0,115200n8 --- console=ttyS0,115200n8` is the one that reliably produces installer output on the serial console (the `---` is required).  
- After starting, connect with `virsh console vm1` if the console is not automatically attached.

After the VM starts, connect to the console with:

```bash
virsh console vm1
# (or vm2)
# Exit the console with Ctrl+]
```

This works for the Ubuntu Server text installer. The desktop installer expects a graphical console instead.

After the VMs are defined (you can cancel the installer if you only wanted the definition), shut them down if they started:

```bash
virsh destroy vm1 vm2 2>/dev/null || true
```

### Option B: Use virt-manager GUI

1. Open `virt-manager`.
2. Create a new virtual machine for each guest.
3. When asked for the network, choose “Host device …” or leave it as NAT for now and change it later (see sections 6A/6B).

---

## 6A. Assign NICs with PCI passthrough

### 1. Identify the PCI addresses

```bash
# Built-in or Thunderbolt BCM57762 devices
lspci -nnk | grep -A3 -i 'BCM57762\|ethernet'

# Or specifically for the Thunderbolt adapter
ip link show ens9
# Then find its PCI device:
ls -l /sys/class/net/ens9/device
# or
ethtool -i ens9
```

Example output might show addresses like `0000:0b:00.0` (built-in) and `0000:09:00.0` (Thunderbolt `ens9`).

### 2. Attach the devices

Create XML snippets and attach them (replace the addresses):

```bash
# For VM1 – example built-in or first NIC
cat > /tmp/nic-vm1.xml << 'EOF'
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source>
    <address domain='0x0000' bus='0x0b' slot='0x00' function='0x0'/>
  </source>
</hostdev>
EOF

virsh attach-device vm1 /tmp/nic-vm1.xml --config

# For VM2 – Thunderbolt adapter (ens9)
cat > /tmp/nic-vm2.xml << 'EOF'
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source>
    <address domain='0x0000' bus='0x09' slot='0x00' function='0x0'/>
  </source>
</hostdev>
EOF

virsh attach-device vm2 /tmp/nic-vm2.xml --config
```

Alternatively, edit the XML directly:

```bash
virsh edit vm1
# Add the <hostdev> block inside <devices>
```

### 3. Start the VMs

```bash
virsh start vm1
virsh start vm2
```

Inside each guest the real Broadcom NIC will appear in `lspci` and can be configured with Netplan or NetworkManager.

---

## 6B. Assign NICs with macvtap passthrough (simpler)

No PCI address needed — just the interface name.

### Attach via virsh

```bash
# VM1 – example
cat > /tmp/macvtap-vm1.xml << 'EOF'
<interface type='direct'>
  <source dev='enp2s0' mode='passthrough'/>
  <model type='virtio'/>
</interface>
EOF

virsh attach-device vm1 /tmp/macvtap-vm1.xml --config

# VM2 – Thunderbolt adapter
cat > /tmp/macvtap-vm2.xml << 'EOF'
<interface type='direct'>
  <source dev='ens9' mode='passthrough'/>
  <model type='virtio'/>
</interface>
EOF

virsh attach-device vm2 /tmp/macvtap-vm2.xml --config
```

### Or via virt-manager

1. Open the VM details.
2. Add Hardware → Network.
3. Network source: “Host device enpXsY: macvtap” (or `ens9`).
4. Source mode: **passthrough**.
5. Device model: virtio.

---

## 7. Verify

```bash
# Host: confirm the NICs are no longer claimed when VMs are running
ip -br link

# Guest (console or SSH):
lspci | grep -i ethernet
ip -br link
```

---

## Notes specific to the late 2013 Mac Pro

- PCI passthrough of GPUs and Thunderbolt controllers has been successfully demonstrated on this hardware.
- The `allow_unsafe_interrupts=1` option is almost always needed.
- All three NICs are on the same L2 network, so no special bridging or routing is required between them.
- While a VM is running with a passed-through NIC, the host cannot use that NIC.
- Live migration is not possible with pure PCI passthrough of the NICs.

---

## Troubleshooting

- **VM fails to start with interrupt errors**  
  Confirm `/etc/modprobe.d/vfio-iommu.conf` contains `allow_unsafe_interrupts=1` and that you updated the initramfs and rebooted.

- **Device still bound to host driver**  
  Temporarily force detach:  
  `virsh nodedev-detach pci_0000_0b_00_0`  
  (adjust the address) then start the VM.

- **IOMMU groups too large**  
  Fall back to the macvtap method, or only pass devices that are in clean groups.

- **Check what the guest sees**  
  Inside the VM: `lspci | grep -i ethernet`

---

## Quick decision

- Want the real NIC driver and best performance → use **PCI passthrough** (steps 3 + 6A).  
- Want the simplest setup with no IOMMU risk → use **macvtap passthrough** (step 6B).

Both approaches give each of the two VMs exclusive use of one physical adapter while leaving the third for the host.

---

## Optional: Graceful VM shutdown on host reboot

By default, when the host shuts down or reboots, running VMs are suspended (managed save). You can instead request a graceful ACPI shutdown of the guests.

Edit `/etc/default/libvirt-guests`:

```bash
sudo nano /etc/default/libvirt-guests
```

Recommended settings for graceful shutdown:

```
# Start guests that were running when the host shut down
ON_BOOT=start

# Request a clean shutdown instead of suspending
ON_SHUTDOWN=shutdown

# How long (seconds) to wait for each guest to shut down
# before forcing power off. Adjust for your guests.
SHUTDOWN_TIMEOUT=300

# Optional: shut down multiple guests in parallel (0 = sequential)
# PARALLEL_SHUTDOWN=0

# Optional: delay between starting each guest on boot (0 = parallel)
# START_DELAY=0
```

Enable and start the service (if not already enabled):

```bash
# Stop running VMs first — restarting the service can force-power them off
virsh list --state-running
virsh shutdown vm1   # or virsh destroy vm1 if you must
virsh shutdown vm2

sudo systemctl enable libvirt-guests.service
sudo systemctl restart libvirt-guests.service
```

**Warning:** Restarting `libvirt-guests.service` while VMs are running can immediately force-power them off (equivalent to pulling the plug). Always shut the guests down cleanly first.

### Notes

- Guests must respond to ACPI shutdown requests (most modern Linux guests do).
- If a guest ignores the request or is stuck, it will be force-powered off after `SHUTDOWN_TIMEOUT`.
- The host’s own shutdown will wait for this process. Set a realistic timeout.
- After a host reboot, VMs that were running will be started again if `ON_BOOT=start` (even if they are not marked for autostart).
- You can check the current configuration with `systemctl cat libvirt-guests` or by reading the file.

This is optional. Leave the defaults if you prefer suspend/resume behavior.
