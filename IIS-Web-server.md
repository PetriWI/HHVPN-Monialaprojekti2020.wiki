**Web server software (IIS – Internet Information Services) by Microsoft for use with the Windows NT family. It is made for Windows OS platform. We created IIS (version 10) at our own Microsoft Windows Server 2016 to get graphical look on our VPN –connections.  **

 ## Steps to install and configure IIS:

* On our Server Manager dashboard, click manage --> add roles and features. 

* On the “Select Installation Type”, we chose “Role-based or feature-based installation” 

* “Server Selection”, we chose “Select a server from the server pool” and took the only option as we are installing this on our local machine. 

* Next up was “Select server roles” where we checked the box next to “Web Server (IIS)”, “add features” and go “next”. As we are not installing any additional features at this point. 

* We wanted to keep everything simple and we didn’t add any other features as we can add them later if we want. 

* Straight forward at “Confirmation” page we checked everything was ok and press “install”. 

* After installation has been made, we close the window. We checked its working by writing “localhost” on URL page. 

* For adding and configuring our own web page we went back to server manager --> Tools –-> select Internet Information Services (IIS) 

* We started this by stopping default web site --> Manage Website-stop 

* After IIS installation it created a new directory for “Default Web Site” called inetpub. For our own webpage, we had to create new directory called “Projektitesti”, where we copied inetpubs content. 

* Projektitesti--> subdirectory wwwroot, here we edited our defaultsite to look like we want. 

* (IIS) manager --> right click “sites” and we chose add website. We renamed site “testi” and for physical path we searched for our new directory C:\testi\wwwroot, press ok. 
![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/IIS2.png)


URL: http://localhost/ and we see that our website is created and working! 
![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/IIS.png)