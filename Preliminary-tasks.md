Before we get our chance to present our grand idea to Haaga-Helias IT department (for our VPN GW to be put into production) or actually do one there where few things to decide and do.
The most important things to decide where these three simple questions:
1) Where do we do this? 
2)  What VPN  software we are to use?
3) In what platform does our VPN software run on?

For us it was no real agony over where we could do our project because Haaga-Helia is a school and they have a  server lab where students can do these kinds of projects. And it was natural as our guiding teacher commissioned us to do this project for that lab environment. Reserve computers get few static IP addresses and you are almost set to go.

Deciding what VPN software to use was a task requiring some research as there are few good choices and none of us had any experience using them.
We looked few services as OenVPN, Pritunnel, SofEther etc. In the end We decided to use SofthEther as it is freeware and it is administered by another educational institution University of Tsukuba in Japan. You can read more about SofthEther in their website at [https://www.softether.org/](https://www.softether.org/).

At first we where planning of using Ubuntu or Centos as our operating system as in server role "linux" operating systems are generally better.  In the end we had to abandon our idea of using Centos or Ubuntu as in SofthEther manual (part 2.2.4) says that: "In order to conduct NT domain or Active Directory authentication, the SoftEther VPN Server to conduct user authentication must be capable of running on Windows NT, with capable of participating in domain. SoftEther VPN Servers that run on Windows 98, Windows 98 Second Edition, Windows Millennium Edition or Linux, FreeBSD, Solaris or Macintosh OS X cannot conduct NT domain or Active Directory authentication". [Source ](https://www.softether.org/4-docs/1-manual/2._SoftEther_VPN_Essential_Architecture/2.2_User_Authentication)   So we decided to use Windows server 2016 what we had used in our windows server course which came as a courtesy of our school. 

Aftere these questions where answered only preliminary tasks we had to do was  to install our two windows servers (one for AD and one for SoftEther) to our reserved computers and to basic configuration to servers of we go.
We configured our static IP:s and activated our server. We did not look much to security settings as we are to do it later and this test version is only accessible by computers in a safe internal lab network of Haaga-Helia. 

Windows activation in CMD how we did it.
slmgr /ipk product key
install a rpoduct key so ksm will know how to handle it
slmgr /sksm key management server ip
We activated our windows serves from Haaga-Helias own key managenent server as they provided us Windows server ISO
slmgr /ato 
And finally activate the windows.



