# Low-level actions in VMware ESXi

The following table describes how we implement various low-level actions on the VMware ESXi hypervisor platform. The table also provides a reference for how a similar action could be achieved using libvirt/Xen. Click on a link in the "Action" column to view/edit the documentation for that action.

| Action | Description | Analogue in libvirt/Xen |
|---|---|---|
| [Start VM](vmware-esxi-action-start-vm) | start a given VM that is currently stopped | `virsh start <dom>` / `xl create <dom>` |
| [Restart VM](vmware-esxi-action-restart-vm) | restart a given VM that is currently running | `virsh reboot <dom>` / `xl reboot <dom>` |
| [Stop VM](vmware-esxi-action-stop-vm) | stop a given VM that is currently running | `virsh shutdown <dom>` / `xl shutdown <dom>` |
| [Force-stop VM](vmware-esxi-action-force-stop-vm) | restart a given VM that is currently running | `virsh destroy <dom>` / `xl destroy <dom>` |
| [Clone VM](vmware-esxi-action-clone-vm) | create a new VM, given an existing image template | `virt-clone --original <dom> --name <new> --file <newfile.qcow2>` |
| [Add VCPU](vmware-esxi-action-add-vcpu) | `TODO: description` | `TODO: libvirt/xen cmd` |
| [Remove VCPU](vmware-esxi-action-remove-vcpu) | `TODO: description` | `TODO: libvirt/xen cmd` |
| [Increase memory](vmware-esxi-action-increase-mem) | `TODO: description` | `TODO: libvirt/xen cmd` |
| [Decrease memory](vmware-esxi-action-decrease-mem) | `TODO: description` | `TODO: libvirt/xen cmd` |
| [Add switch link](vmware-esxi-action-add-switch-link) | `TODO: description` | `TODO: libvirt/xen cmd` |
| [Remove switch link](vmware-esxi-action-remove-switch-link) | `TODO: description` | `TODO: libvirt/xen cmd` |
| [Move host network interface](vmware-esxi-action-move-host-netif) | `TODO: description` | `TODO: libvirt/xen cmd` |

## References

1. [virsh manpage](https://manpages.ubuntu.com/manpages/bionic/man1/virsh.1.html)
2. [xl manpage](https://manpages.ubuntu.com/manpages/bionic/man1/xl.1.html)
3. [virt-clone manpage](https://manpages.ubuntu.com/manpages/bionic/man1/virt-clone.1.html)
