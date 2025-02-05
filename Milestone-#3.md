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