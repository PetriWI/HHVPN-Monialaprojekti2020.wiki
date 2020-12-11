
At first we where planning of using Ubuntu or Centos as our operating system as in server role "linux" operating systems are generally better.  In the end we had to abandon our idea of using Centos or Ubuntu as in SofthEther manual (part 2.2.4) says that: "In order to conduct NT domain or Active Directory authentication, the SoftEther VPN Server to conduct user authentication must be capable of running on Windows NT, with capable of participating in domain. SoftEther VPN Servers that run on Windows 98, Windows 98 Second Edition, Windows Millennium Edition or Linux, FreeBSD, Solaris or Macintosh OS X cannot conduct NT domain or Active Directory authentication". [Source ](https://www.softether.org/4-docs/1-manual/2._SoftEther_VPN_Essential_Architecture/2.2_User_Authentication)   So we decided to use Windows server 2016 what we had used in our windows server course which came as a courtesy of our school. 

Aftere these questions where answered only preliminary tasks we had to do was  to install our two windows servers (one for AD and one for SoftEther) to our reserved computers and to basic configuration to servers of we go.
We configured our static IP:s and activated our server. We did not look much to security settings as we are to do it later and this test version is only accessible by computers in a safe internal lab network of Haaga-Helia. 

Windows activation in CMD how we did it.

`slmgr /ipk product key`
install a poduct key so ksm will know how to handle it

`slmgr /sksm kms IP`
We activated our windows serves from Haaga-Helias own key managenent server as they provided us Windows server ISO

`slmgr /ato`
And finally activate the windows.



