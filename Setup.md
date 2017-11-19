**WIP**

* ### Server network setup
  1. Select your server in the Oracle VM VirtualBox Manager. 
  1. Click on Network which will open a new window with network options. 
  1. You will want two adapters. 
  1. Enable the first adapter and under "Attached to:" select "Bridged Adapter". 
  1. Enable the second Adapter and under "Attached to:" select "NAT".

* ### index.html setup
  1. Open up your index.html file an editor. 
  1. Above all the other script tags and inside the body tag place the following code:
  
`<script type="text/javascript" src="/socket.io/socket.io.js"></script>
        <script type="text/javascript">
        	var socket = io();
            window.onbeforeunload = function(e) {
            socket.disconnect();
            };
            window.onload = function(e) {
   	        socket.connect('https://localhost', {secure: true});
            };
        </script>` 

* ### index.js setup
  Open this file in an editor change the admin variable to have your own unique user name and password.

* ### Upload project folder to server place it in the root folder.
  1. Open FileZilla.
  1. Type in your static IP address and root login using port 22.
  1. Upload your project folder by right clicking and clicking upload.

* ### Server internal setup
  1. Start your server.
  1. Press enter on advanced options.
  1. Press Q then enter to quit (then press enter on yes).
  1. Login using root.
  1. Type in `mongo` press enter.
  1. Type in `use admin` press enter.
  1. Type in `db.auth("admin", password)` Note password is the pass you made for the mongodb admin account wrap it in 
     quotes. Press enter.
  1. Type in `use multiplayer` press enter.
  1. Type in `db.addUser({user: <username>, pwd: <password>, roles: ["userAdmin", "readWrite"]})` This will be the user 
     name and pass used in the index.js file. press enter.
  1. press ctrl c.
  1. Type in the commands pressing enter after each one and waiting till it completes:
  1. `apt-get update`
  1. `apt-get install nodejs`
  1. `apt-get install npm`
  1. `cd "your project folder name here"`
  1. `npm install`

* ### Create an SSL certificate using OpenSSL.
  1. while still in your project folder type in the following command:
  1. `openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes` or check https://certbot.eff.org/
  1. It will prompt you for additional information, but you can just hit enter to accept the defaults.

* ### Starting your first server
  1. Once everything above is set up it is time to start your server:
  1. Double click on your server to start it.
  1. Press enter.
  1. Press Q then press Enter select yes then press enter.
  1. Login to your server using your root login.
  1. type in and press enter: `nodejs *your project folders name here*/index.js`
  1. open a web browser.
  1. In the address bar type in https:// the static IP address of your server followed by :3000.
  1. If everything was setup correctly you will see a page stating that this address is not secure.
  1. Click the advanced button and add an exception.
  1. You should now see your title page.