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

Note the interface names (e.g. `enp1s0`, `enp2s0`, 'ens9' (thunderbolt)) and PCI addresses (e.g. `0000:0b:00.0`).  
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

### How it appears

- Plug the dongle in **before** booting (or hot-plug and check), then run:
  ```bash
  lspci -nnk | grep -iE 'ethernet|network|thunderbolt'
  ip -br link
  ```
- You will usually see:
  - One or more Intel DSL5520 Thunderbolt 2 bridges / NHI controllers
  - The actual Ethernet controller (Broadcom BCM57762, Intel I210, Aquantia, etc.) appearing on a higher bus number behind the Thunderbolt bridge

### Passthrough options

1. **Preferred**: Pass through **only the Ethernet controller** PCI device (the one that shows as “Ethernet controller” and has a corresponding network interface).  
   This works when it is in its own IOMMU group or a clean group.

2. **If the Ethernet device shares a group** with the Thunderbolt bridge/controller, you may need to pass the related Thunderbolt PCI devices as well (or use the macvtap method instead).

### Practical tips for the 2013 Mac Pro

- The machine has three independent Thunderbolt 2 buses. Prefer putting the dongle on a port that is not shared with other high-bandwidth devices.
- Thunderbolt devices on this platform have been successfully passed through (including controllers and docks). The same `allow_unsafe_interrupts=1` workaround applies.
- After identifying the Ethernet controller’s PCI address, treat it exactly like any other NIC in the `<hostdev>` XML.
- If the dongle is hot-plugged after the host has booted, you may need to re-scan PCI (`echo 1 > /sys/bus/pci/rescan`) or reboot with it already connected for stable IOMMU grouping.
- Macvtap passthrough mode also works with the interface name created by the Thunderbolt NIC and avoids any IOMMU-group complications.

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

## 5A. PCI Passthrough configuration

Edit the VM definition:

```bash
virsh edit vm1
```

Inside the `<devices>` section add (replace bus/slot/function with the real PCI address):

```xml
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source>
    <address domain='0x0000' bus='0x0b' slot='0x00' function='0x0'/>
  </source>
</hostdev>
```

Repeat for the second VM with its NIC.

### Alternative: attach from a file

```bash
cat > nic1.xml << 'EOF'
<hostdev mode='subsystem' type='pci' managed='yes'>
  <source>
    <address domain='0x0000' bus='0x0b' slot='0x00' function='0x0'/>
  </source>
</hostdev>
EOF

virsh attach-device vm1 nic1.xml --config
```

`managed='yes'` lets libvirt automatically unbind the device from the host driver when the VM starts and rebind it when the VM stops. This works well for ordinary NICs (no need to pre-bind to `vfio-pci` at boot).

Start the VMs. Inside each guest the real NIC should appear in `lspci` and can be configured normally.

---

## 5B. Macvtap passthrough (simpler alternative)

No IOMMU required. Edit the VM XML and replace the network interface with:

```xml
<interface type='direct'>
  <source dev='enp2s0' mode='passthrough'/>
  <model type='virtio'/>
</interface>
```

(Use the correct interface name.)

In `virt-manager`: Add Hardware → Network → Network source = “Host device enpXsY: macvtap” → Source mode = passthrough → Device model = virtio.

In `passthrough` mode the physical NIC is exclusively owned by that VM.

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

- Want the real NIC driver and best performance → use **PCI passthrough** (steps 3 + 5A).  
- Want the simplest setup with no IOMMU risk → use **macvtap passthrough** (step 5B).

Both approaches give each of the two VMs exclusive use of one physical adapter while leaving the third for the host.
