**WIP**

* Server network setup
  Select your server in the Oracle VM VirtualBox Manager. Click on Network which will open a new window with network 
  options. You will want two adapters. Enable the first adapter and under "Attached to:" select "Bridged Adapter". Enable 
  the second Adapter and under "Attached to:" select "NAT".

* Server internal setup

* index.html setup
  Open up your index.html file an editor. Locate the title and change 
  it to the title you will be using. Above all the other script tags and inside the body tag place the following code:
  `        <script type="text/javascript" src="/socket.io/socket.io.js"></script>
        <script type="text/javascript">
        	var socket = io();
            window.onbeforeunload = function(e) {
            socket.disconnect();
            };
            window.onload = function(e) {
   	        socket.connect('https://localhost', {secure: true});
            };
        </script>` 

* index.js setup
  Open this file in an editor change the variables that it tells you to change.

* Upload project folder to server place it in the root folder.

* Create an SSL certificate using OpenSSL.
  cut and paste the two resulting files and place them in your main project folder on the server.

* Starting your first server
  Once everything above is set up it is time to start your server:
  Double click on your server to start it.
  Press enter.
  Press Q then press Enter select yes then press enter.
  Login to your server.
  type in: node /root/*your project folders name here*/index.js
  open a web browser.
  In the address bar type in https:// the static IP address of your server followed by :3000.
  Example: image here
  If everything was setup correctly you will see a page stating that this address is not secure.
  Click the advanced button and add an exception.
  You should now see your title page.