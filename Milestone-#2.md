####  Installing Win Server 2019:
* Create New Register VM
* > ESXI 7.0 virtual under compatibility
* > Windows under Guest OS family
* > Microsoft Windows Server 2019 (64-bit)
* > Create new VM  4gb RAM, 90gb HDD, Network adapter on VMNet for now
* > SELECT THIN PROVISION!
#### Setting up the AD machine


* # AD Install
* Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName "james.local"
* # Creating New AD User
* $password = Read-Host "Please enter a password for the james.adm user" -AsSecureString
* New-ADUser -Name james.adm -AccountPassword $password -Passwordneverexpires $true -Enabled $true
* Add-ADGroupMember -Identity "Domain Admins" -Members james.adm
* Add-ADGroupMember -Identity "Enterprise Admins" -Members james.adm
* # Adding DNS
* Install-WindowsFeature DNS -IncludeManagementTools
* Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “17.0.10.in-addr.arpa.dns”
* Add-DnsServerResourceRecordA -CreatePtr -Name "vcenter" -ZoneName "james.local” -AllowUpdateAny -IPv4Address "10.0.17.3" -CreatePTR
* Add-DnsServerResourceRecordA -CreatePtr -Name "fw-super1" -ZoneName "james.local" -AllowUpdateAny -IPv4Address "10.0.17.2" -CreatePTR
* Add-DnsServerResourceRecordA -CreatePtr -Name "xubuntu-wan" -ZoneName "james.local" -AllowUpdateAny -IPv4Address "10.0.17.100" -CreatePTR
* Add-DnsServerResourceRecordPtr -Name "4" -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.james.local."
* # Adding DHCP
* Install-WindowsFeature DHCP -IncludeManagementTools
* netsh dhcp add securitygroups
* Restart-Service dhcpserver
* # Adding DHCP Scope
* Add-DHCPServerv4Scope -Name “james-scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
* Set-DHCPServerv4Scope -ScopeID 10.0.17.0 -Name “james-scope” -State Active -LeaseDuration 1.00:00:00
* Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain dc1.james.local -DnsServer 10.0.17.4 -Router 10.0.17.2
* # Finishing DHCP in Domain Controller
* Add-DhcpServerInDC -DnsName "dc1.james.local" -IPAddress 10.0.17.4
* Restart-service dhcpserver