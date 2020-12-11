Our VPN server will fetch the user authentications from our Windows server. For that we need to create an active directory and connect the VPN server to the Windows server. First, we added active directory domain services (AD DS) to the Windows server. Then the server will be promoted as the domain controller. Now we can implement users and authentication data to our VPN server. This can be done with a graphical installation menu or as a Power Shell script as follows:
Import-Module ServerManager 
 
Install-WindowsFeature AD-Domain-Services -IncludeAllSubFeature -IncludeManagementTools 
Install-WindowsFeature DNS -IncludeAllSubFeature -IncludeManagementTools 
 
Import-Module ADDSDeployment 
Import-Module DnsServer 
 
Install-ADDSForest -DomainName $DomainName -InstallDns -DomainMode Win2016R2 -ForestMode Win2016R2 -DatabasePath $AD_Database_Path\Windows\NTDS -SysvolPath $AD_Database_Path\Windows\SYSVOL -LogPath $AD_Database_Path\Windows\Logs -Force 

Next step was to create test users for the VPN server using the active directory authentication. 