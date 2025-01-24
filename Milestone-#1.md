## ESXI Installation
* Plug in USB and use Rufus to flash it
* Ensuring a wire is plugged into IPMI and eth0
## Navigating to server through IP address
* Entering 192.168.3.229 and entering credentials
## To go to setup and installation
* Go to remote control and look for iKVM and HTML5
* Click on iKVM
* Click on the button
## Configuring Network
* Hit F2 to change network settings
* Use space to be able to use arrow keys to navigate
* Change IPv4 and DNS settings to the appropriate user
* Double check adapter settings to make sure the connected adapter is the selected one
## Creating 480-WAN and Uploading ISOs
### Creating a directory for the ISOs
* Navigate to your datastorage
* Create a directory named "isos"
* Click on upload, and navigate to the vyos and xbuntu iso files
## Adding a virtual switch
* Navigate to Networking
* Adding a switch named "480-WAN"
* Deleting the uplink
## Adding a port group
* Navigate to networking
* Adding a port group named "480-WAN"
* Assigning the port group to the 480-WAN switch
## Creating and Configuring 480-fw
### Adding a new virtual machine named "480-fw"
* Compatibility: ESXI 7.0
* Guest OS family: Linux
* OS version: Debian Linux 10 (64-bit)
* Lower the memory and storage size of the VM (For memory, 1024 mb; For Hard Disk 1, 8 gb)
* Choose Thin Provisioned in the drop down menu
* Change both network adapters to VM network
* On CD, choose the vyos iso file
## Configuring 480-fw
* Install image command (Keep defaults)
* Configure command to go to edit mode
* Show interfaces command to show interfaces
* Delete current interfaces
* Commit and save commands to ensure it goes through and saves
* Set interfaces ethernet eth0 address dhcp
* Set service ssh listen-address 0.0.0.0
* Commit
## Edit Settings
* Change CD from ISO file to Host Device
* Take a snapshot
* Change second network to 480-WAN while powering on machine
## Continuation of network configuration
* Delete interfaces ethernet eth0 address dhcp
* Set interfaces ethernet eth0 address 192.168.3.33/24
* Commit
* Set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
* Set interfaces ethernet eth0 description ___
* Set interfaces ethernet eth1 address 10.0.17.2/24
* Set system name-server 192.168.4.4
* Set service dns forwarding listen-address 10.0.17.2
* Set service dns forwarding allow-from 10.0.17.0/24
* Set service dns forwarding system
* Set nat source rule 10 source address 10.0.17.0/24
* Set nat source rule 10 outbound-interface eth0
* Set nat soucre rule 10 translation address masquerade
* Set system host-name 480-fw
* Commit
* Ping google.com to test
## Creating a xubuntu VM
* Name: xubuntu-wan
* Compatibility: ESXI 7.0
* Guest OS Family: Linux
* Guest OS Version: Ubuntu Linux 64-bit
* 2 CPU's instead of 1
* 3 GB of memory
* 30 GB on Hard Disk 1 (Thin provisioned)
* Choose xubuntu iso file
## Installing/Configuring VM
* Minimal installation
## Run script
* Use web browser and navigate to the cyber range github
* Copy the link of the raw code
* Wget the link
* Chmod +x the file
* Run the bash script
* Rm *.deb ubuntu-desktop.sh
* Shutdown -h now
* Change from ISO file to Host device and hit save
* Power on and change the network adapter to 480-WAN
## Continuation of configuring VM
* Creating a sudo user and logging into that user
* IP Address: 10.0.17.100
* Netmask: 24
* Gateway: 10.0.17.2
* DNS: 10.0.17.2
* Domain: 480.local
