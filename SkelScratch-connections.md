There are two blocks dealing with connections in SkelScratch: "Restart local connection" and "connect to ".

Both blocks close the current webSocket connection before starting their own. SkelScratch does not currently support reading from different connections, although it may at some point in the future.

"Start new local connection" creates a new connection at localhost:8181.

"Connect to " has a textbox in which you can enter the IP address of a computer running a kinect JSON server, such as <a href="https://github.com/Calvin-CS/Kinect2JSON/wiki" target="_blank">Kinect2JSON</a>. This works great over LAN, but if you want to connect over the internet, you'll probably have to open port 8181 on the client's router, using port forwarding.