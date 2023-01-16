This wiki page is dedicated to developers who want to test the race conditions or see whether multiple people can access the server. The requirement for this is to have the server running on their computer. 
# Within the same computer (for testing purposes)
Developers can use this to test race conditions. Just start the server and open multiple web pages at the same time.
# LAN/ Within the same router
Use the command `ifconfig` to see your local IP address, which usually starts with 10.xxx or 192.xxx. Then on a device other than the computer that is running as the server (another computer or a smartphone), you can enter that IP address in place of `localhost` and you should be able to connect to the server. The device needs to be connected to the same Wifi as the server.
For example, the local IP address of my computer is 192.168.0.101. I can connect to the server on my phone with `192.168.0.101:8080/get/all`.
# WAN 
If your computer is connected to a router, it will be trickier because the router automatically translates the public port number to the local port number and we don't know how this works.
Firstly, you need to know the public IP address. It can be done by typing "my IP address" on google.
Secondly, it depends on your router to determine the public port number. In my case, I have a TP-link router. On the network management page of TP-link, there is an option to set a specific port forwarding.
![image](https://user-images.githubusercontent.com/58191204/212640576-931b9e2a-3815-43a7-a556-9857f423584d.png)
Here I set that whenever the service port 8080 is called, it will forward all requests to the local IP address of my computer (192.168.0.101) and the internal port number of the server 8080.
Now I know that with the public IP address + public port number. I can access the server from anywhere.