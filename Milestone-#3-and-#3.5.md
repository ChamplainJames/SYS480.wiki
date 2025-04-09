* I had gone to my xunbuntu-wan machine
* Going into my wired connections where I had changed my IPv4 settings in the search domain to james.local
* I had also changed my DNS Address to the address that my windows dc1 is on which 10.0.17.4
* I had also gone into edit my hosts by going into "sudo nano /etc/hosts"  where I had added the ESXI address underneath the address of 127.0.0.* and adding a name for it which is ESXI.
* Now going into the ESXI Host client itself hit the drop down 
* Host> Manage > Time & Date > then in the NTP Server: go ahead add type in pool.ntp.org.
* Then go to services, find NTP service, ensure it is started and set to start/stop with host
* Now on xubunutu we are mounting our VSCA ISO
* This is where we go your datastore brower > isos > upload This PC > CYBER-SHARE(X:) > ISOs > S25 >SYS480 > VMware-VCSA-all-8.0.0.20519528.
* Go to your xubuntu machine to then edit your setting > Datastore file then > isos > VMware-VCSA-all-8.0.0.20519528.
* From there your xubunutu machine should restart and you will have a file that will pop up
* go to media > your name > VMware VCSA > vcsa-ui-installer > lin64 > installer then run through the GUI and follow the video.
### ESXi Host Settings
* NTP Server: pool.ntp.org and set to Start/Stop with Host
* NTP Daemon service is running
### xubuntu-wan
* Make sure VCSA ISO is mounted and connected to your VM
![image](https://github.com/user-attachments/assets/33dee747-0468-4496-87b7-bd422e80ac9b)
* Go to /media/user/VMWare/VCSA/vcsa-ui-installer/lin64
* Run ./installer
### Installing VCenter
* Datastore: Enable Thin Disk Mode for Thin Provisioning
### VCenter Deployment Target
* ESXi Host: 192.168.3.229
* Deployment Size: Tiny (Default)
### Network Settings
* Network: 480-WAN
* IP Address: 10.0.17.3
* Subnet: /24
* Default Gateway: 10.0.17.2
* DNS: 10.0.17.4
### Accessing VCenter
* https://vcenter.james.local:5480 (for management interface)
### Creating a new datacenter
* Right click vcenter.james.local, and click new datacenter
* Right click on the datacenter named 480-james and click add host
* IP: 192.168.3.223
* Use EXSi username and password
### Joining VCenter to Domain
## On AD VM (win-server)
Go to CMD
* net stop w32time
* w32tm /config /syncfromflags:manual /manualpeerlist:"pool.ntp.org"
* net start w32time
* w32tm /config /update
* w32tm /resync /rediscover
* Now join domain with domain admin
* Reboot from management interface (https://vcenter.james.local:5480)
### Adding james.local
* Under administration go to Users and Groups
* Select vsphere.local
* Click add, and type james.local and your password
* Go to groups, and find administrators
* Hit edit, and add your user under that group