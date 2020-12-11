For most part the settings of our VPN  Server where fine.  As a default Soft Ether uses TLS encryption. For us TLS encryption is sufficient and there was no need to change it to IPsec as our teacher did not say that IPsec should be used. 

 

As for our Virtual Hub settings most of them are defaults as by default Radius authentication, Virtual Nat/DHCP were disabled. What changes we made to our virtual hub was to add a few policies to our ACL Restricting the connectivity in case this actually comes open to internet. 

![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20settings%201.JPG) 

 

What we allowed (for now) was DHCP and TCP connection to our Test web page on our second Windows server. Other things that we changed from the default was to add our users, user groups and limit the maximum overall connections to our virtual hub.  And lastly, we also added a greeting massage which user will see after connecting to our Virtual hub. 
![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20settings%202.JPG)
 

 

As for our users we wanted them to authenticate using same credentials that we had put in in our Active Directory. To make this happened we can use globing to let everyone in our AD to connect to our VPN, but this is not best practise as people who we do not want to be able to connect to our server can connect to it. So, did away with the default globing configuration and created some users to our server. 

![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20settings%203.JPG)
 

In the user creation we put name of our user to username and choose NT authentication. As for user group we added them to Users of VPN group. This group is geared towards main users.  If our VPN is working on the same domain that AD where our user made, he can authenticate whit his AD credentials. 

 ![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20settings%204.JPG)

For user groups we Decided to apply security policies restricting the type of connection one can make to our server.  As our VPN server is supposed to work in ipv4 we disallowed ipv6 connections.  We also added some additional security policies disallowing some broadcast messages mac address, ipv4 duplication. The full list can be seen on the screen caps. 

![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20settings%204.JPG)
 

 ![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20settings%205.JPG)
