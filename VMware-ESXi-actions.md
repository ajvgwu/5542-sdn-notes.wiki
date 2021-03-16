# Low-level actions in VMware ESXi

The following table describes how we implement various low-level actions on the VMware ESXi hypervisor platform. The table also provides a reference for how a similar action could be achieved using libvirt/Xen. Click on a link in the "Action" column to view/edit the documentation for that action.

| Action | Description | USING libvirt/Xen  | USING VmWare ESXi | USING VmWare PowerCLI |
|---|---|---|---|---|
| [Start VM](vmware-esxi-action-start-vm) | start a given VM that is currently stopped | `virsh start <dom>` / `xl create <dom>` | `vim-cmd vmsvc/power.on <vmid>` | `Get-VM <vm> \| Start-VM` |
| [Restart VM](vmware-esxi-action-restart-vm) | restart a given VM that is currently running | `virsh reboot <dom>` / `xl reboot <dom>`  | `vim-cmd vmsvc/power.reboot <vmid>` | `Restart-VMGuest <vm>` |
| [Stop VM](vmware-esxi-action-stop-vm) | stop a given VM that is currently running | `virsh shutdown <dom>` / `xl shutdown <dom>` | `vim-cmd vmsvc/power.shutdown <vmid>` | `Shutdown-VMGuest <vm>` |
| [Force-stop VM](vmware-esxi-action-force-stop-vm) | restart a given VM that is currently running | `virsh destroy <dom>` / `xl destroy <dom>` | `vim-cmd vmsvc/power.off <vmid>` | `Get-VM <vm> \| Stop-VM` |
| [Clone VM](vmware-esxi-action-clone-vm) | create a new VM, given an existing image template | `virt-clone --original <dom> --name <new> --file <newfile.qcow2>` | [VmWare clone instructions](#vmware-clone-instructions) |
| [Add VCPU](vmware-esxi-action-add-vcpu) | add VCPU(s) to a running VM, or increase the configured number of VCPUs of a stopped VM | [Reference](https://earlruby.org/2014/05/increase-a-vms-vcpu-count-with-virsh/) | [Change VmWare VM configuration](#vmware-edit-vm-configuration) | `Get-VM <vm> \| set-VM NumCpu <#>` |
| [Remove VCPU](vmware-esxi-action-remove-vcpu) | remove VCPU(s) from a running VM, or decrease the configured number of VCPUs of a stopped VM | [Reference](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/virtualization_administration_guide/sub-sect-displaying_per_guest_virtual_machine_information-configuring_virtual_cpu_count) | [Change VmWare VM configuration](#vmware-edit-vm-configuration) | `Get-VM <vm> \| set-VM NumCpu <#>` |
| [Increase memory](vmware-esxi-action-increase-mem) | increase memory for a running VM, or increase the configured memory of a stopped VM | `virsh setmem <dom> <mem> {--config / --live}` / `xl mem-set <dom> <mem>` | [Change VmWare VM configuration](#vmware-edit-vm-configuration) | `Get-VM <vm> \| set-VM MemoryGB <#>` |
| [Decrease memory](vmware-esxi-action-decrease-mem) | decrease memory for a running VM, or decrease the configured memory of a stopped VM | `virsh setmem <dom> <mem> {--config / --live}` / `xl mem-set <dom> <mem>` | [Change VmWare VM configuration](#vmware-edit-vm-configuration) | `Get-VM <vm> \| set-VM MemoryGB <#>` |
| [Add switch link](vmware-esxi-action-add-switch-link) | add an additional network link for a Switch VM (e.g., add a new port group for the Switch's VMware switch, configured with the next available VLAN ID) | N/A | [Reference](#vmware-network-setup) | [Reference](https://www.vmwareblog.org/powercli-fast-easy-way-set-virtual-networks-vmware-esxi-6-5/) |
| [Remove switch link](vmware-esxi-action-remove-switch-link) | remove an existing port group / VLAN and its corresponding network link from the given Switch VM | N/A | [Reference](#vmware-network-setup) | [Reference](https://www.vmwareblog.org/powercli-fast-easy-way-set-virtual-networks-vmware-esxi-6-5/) |
| [Move host network interface](vmware-esxi-action-move-host-netif) | move a host VM's network interface from one port group (i.e., VMware switch and VLAN ID) to another | N/A | [Reference](#vmware-network-setup) | [Reference](https://www.vmwareblog.org/powercli-fast-easy-way-set-virtual-networks-vmware-esxi-6-5/) |


## References

1. [virsh manpage](https://manpages.ubuntu.com/manpages/bionic/man1/virsh.1.html)
2. [xl manpage](https://manpages.ubuntu.com/manpages/bionic/man1/xl.1.html)
3. [virt-clone manpage](https://manpages.ubuntu.com/manpages/bionic/man1/virt-clone.1.html)
4. [vim-cmd commands](http://mosab-shaker.com/2020/10/vim-cmd-commands)

## **Notes**

VmWare `<vmid>` can be obtained via **vim-cmd vmsvc/getallvms** command

## VmWare clone instructions

1. Create UUID via **python -c "import uuid; print(str(uuid.uuid4()))"**
2. **mkdir /vmfs/volumes/<ds>/<new_vm_name>**, where <ds>=symlink to datastore directory
3. CD to above directory and do **vmkfstools -d thin -i <path_to_vmdk_file_to_clone> <new_vm_name>.vmdk**
4. Copy the corresponding VMX and NVRAM files from the same directory as the VMDK above to <new_vm_name> directory made in step 2 changing the prefix to <new_vm_name> for each
5. Edit the **<new_vm_name>.vmx** file accordingly:
   1. Replace all occurrences of <old_vm_name> to <new_vm_name>
   2. Replace uuid.bios and uuid.location to use the UUID created in step 1
   3. Replace the last 3 hex digits of ethernet0.generatedAddress with the last 3 hex digits of the UUID
6. **vim-cmd solo/registervm /vmfs/volumes/<ds>/<new_vm_name>/<new_vm_name>.vmx**

## VmWare edit VM Configuration

1. Shutdown VM
2. Edit VMX file for VM and make changes to VM properties
*    Change _**numvcpus**_ property to change the number of VCPUs allocated to the VM
*    Change _**memSize**_ property to change the allocated memory for the VM
3. Reboot VM with new properties

## VmWare network setup

*    [Configuring networking](https://kb.vmware.com/s/article/1000258)
*    [Configuring vSwitch or vNetwork](https://kb.vmware.com/s/article/1008127)