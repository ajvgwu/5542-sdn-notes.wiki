# Low-level actions in VMware ESXi

The following table describes how we implement various low-level actions on the VMware ESXi hypervisor platform. The table also provides a reference for how a similar action could be achieved using libvirt/Xen. Click on a link in the "Action" column to view/edit the documentation for that action.

| Action | Description | Analogue in libvirt/Xen |
|---|---|---|
| [Start VM](vmware-esxi-actions/start-vm) | start a given VM that is currently stopped | `virsh start <dom>` / `xl create <dom>` |
| [Restart VM](vmware-esxi-actions/restart-vm) | restart a given VM that is currently running | `virsh reboot <dom>` / `xl reboot <dom>` |
| [Stop VM](vmware-esxi-actions/stop-vm) | stop a given VM that is currently running | `virsh shutdown <dom>` / `xl shutdown <dom>` |
| [Force-stop VM](vmware-esxi-actions/force-stop-vm) | restart a given VM that is currently running | `virsh destroy <dom>` / `xl destroy <dom>` |
| [Clone VM](vmware-esxi-actions/clone-vm) | create a new VM, given an existing image template | `virt-clone --original <dom> --name <new> --file <newfile.qcow2>` |

## References

1. [virsh manpage](https://manpages.ubuntu.com/manpages/bionic/man1/virsh.1.html)
2. [xl manpage](https://manpages.ubuntu.com/manpages/bionic/man1/xl.1.html)
3. [virt-clone manpage](https://manpages.ubuntu.com/manpages/bionic/man1/virt-clone.1.html)
