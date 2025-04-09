### Dependencies for Ansible (Not needed yet for this lab, but I did it anyways)
* sudo apt install sshpass python3-paramiko git
* sudo apt-add-repository ppa:ansible/ansible
* sudo apt update
* sudo apt install ansible
* ansible --version
### Dependencies for PowerCLI
* sudo snap install powershell --classic
* pwsh
* Install-Module VMware.PowerCLI -Scope CurrentUser
* Get-Module VMware.PowerCLI -ListAvailable
* Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
### VM Base Extractions
* $vserver="vcenter.james.local"
* Connect-VIServer($vserver)
### Source VM
* $vm=Get-VM -Name win-server
* $snapshot = Get-Snapshot -VM $vm -Name "Base"
* $vmhost = Get-VMHost -Name "192.168.3.229"
* $ds=Get-DataStore -Name datastore1
* $linkedname = "{0}.linked" -f $vm.name
### Creation of Temp VM
* $linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
* New Full VM
* $newvm = New-VM -Name "win-server" -VM $linkedvm -VMHost $vmhost -Datastore $ds
### New Snapshot
* $newvm | new-snapshot -Name "Base"
### Remove linked clone
* $linkedvm | Remove-VM
### Ubuntu Base VM and Clones
* Download the current version of the ubuntu server
* Upload it to your datastore on EXSi
* Create a new VM using the ISO file
* Power on and run through the configuration
* Make sure to install OpenSSH
Disable IPv6 with these commands
* sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
* sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
* sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
### Pull Script
* wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh
* Execute the script
* Shutdown, remove the CD, and take snapshot
### Clones
* $vm=Get-VM -Name ubuntu.base
* $vmhost = Get-VMHost -Name "192.168.3.223"
* $ds=Get-DataStore -Name datastore1
* $snapshot = Get-Snapshot -VM $vm -Name "Base"
* $linkedclone='awx'
* $linkedvm = New-VM -LinkedClone -Name $linkedclone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
* Repeat for vyos and dc1 clones