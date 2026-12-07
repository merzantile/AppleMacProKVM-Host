# KVM NIC Passthrough on Ubuntu (Late 2013 Mac Pro)

Guide for dedicating physical network adapters to KVM virtual machines on an Ubuntu server (including Ubuntu 26.04) running on a late 2013 Mac Pro Intel Xeon (“trashcan” / MacPro6,1).

**Goal:** 3 physical NICs (2 built in, one thunderbolt dongle) on the same network → 2 VMs each get exclusive use of one NIC; the third stays with the host.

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

Note the interface names (e.g. `enp1s0`, `enp2s0`) and PCI addresses (e.g. `0000:0b:00.0`).  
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

