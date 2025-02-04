####  Installing Win Server 2019:
* Create New Register VM
* > ESXI 7.0 virtual under compatibility
* > Windows under Guest OS family
* > Microsoft Windows Server 2019 (64-bit)
* > Create new VM  4gb RAM, 90gb HDD, Network adapter on VMNet for now
* > SELECT THIN PROVISION!
#### Setting up the AD machine
* It'g going to have you go through all the different 

Adding AD DS, DNS, and DHCP
Go within the Powershell and enter the following configuration for the Network Adapter making sure that you have
* Ip Address as 10.0.17.4
* Subnet 255.255.255.0
* Default Gateway 10.0.17.2
* Preferred DNS Server 10.0.17.2
* Run a ssh command to your administrator user on Windows similar to the screenshot below
* ssh administrator@10.0.17.4
* Enter the deployer password and you are now ready to deploy AD, DNS, and DHCP onto you Windows box from Xubuntu.
* # AD Install
* Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName "james.local"
* # Creating New AD User
* $password = Read-Host "Please enter a password for the sean.adm user" -AsSecureString
* New-ADUser -Name sean.adm -AccountPassword $password -Passwordneverexpires $true -Enabled $true
* Add-ADGroupMember -Identity "Domain Admins" -Members james.adm
* Add-ADGroupMember -Identity "Enterprise Admins" -Members jame.adm
* # Adding DNS
* Install-WindowsFeature DNS -IncludeManagementTools
* Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “17.0.10.in-addr.arpa.dns”
* Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.james.local."

* Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "fw-super1.james.local."

* Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.james.local."

* Add-DnsServerResourceRecordPtr -Name "4" -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.james.local."
* # Adding DHCP
* Install-WindowsFeature DHCP -IncludeManagementTools
* netsh dhcp add securitygroups
* Restart-Service dhcpserver
* # Adding DHCP Scope
* Get-WindowsFeature -Name DHCP
* Install-WindowsFeature DHCP -IncludeManagementTools
* Import-Module DHCPServer
* Get-Module -ListAvailable | Where-Object {$_.Name -like "*dhcp*" }
* Restart-Service -Name dhcpserver
* netsh dhcp server add scope 10.0.17.0 255.255.255.0 "james.local"
* netsh dhcp server scope 10.0.17.0 set range 10.0.17.101 10.0.17.150 - This is where I am running into issues

* # Finishing DHCP in Domain Controller
* Add-DhcpServerInDC -DnsName "dc1.sean.local" -IPAddress 10.0.17.4
* Restart-service dhcpserver

