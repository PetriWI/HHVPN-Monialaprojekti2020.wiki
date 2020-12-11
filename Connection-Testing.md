Connection testing 

At first, we started testing our connection from the same local area network with our same local area network with test users created in Soft Ether. We created user testi (which has been deactivated) and connected whit that user to our VPN gateway.  This was pretty straight forward test. 

 ![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/First%20Connection%20test%20(LAN).png)

Our second test was connecting to our server with user that authenticates using Windows AD. Prerequisites for this was our computer was added to our windows domain we built for testing purposes. Secondly, we modified the Soft Ether default to allow all our AD users to connect to our VPN server.  
![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/Users%20VPN.JPG)
 

After that we tried the connection of AD user and as expected it went trough. 

![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/Firts%20Connection%20test%202%20(LAN).png)

AS testing connection from the same network does not really tell if we it really works, we decided to make web page as a service we could try to (covered in IIS installation) connect to from a different network.  We dropped a windows 10 computer to our schools' own cloud and installed VPN client manager to it. As we could connect from our schools' cloud to our web server, we decided to block all traffic form that specific subnet so that we knew that the connection went through our VPN server. 

 ![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/upload/main)

As using * globing to allow connection we deleted the rule allowing every user in our AD to connect to our VPN server and created specific users in Soft Ether Server manager to allow them to connect to our VPN server. After we had done that, we tested connection without and with connection to our VPN server which showed that we had and properly functioning connection.  

 ![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20Connection%20test%202.png)
![](https://github.com/PetriWI/HHVPN-Monialaprojekti2020/blob/main/VPN%20Connection%20test%201.png)

 

 

 

 

 

 

 

 

 