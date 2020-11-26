# Welcome to the IOTA-Trust-Drinking-Water wiki!

Log into your Rpi’s console:

1. Install node-red for Raspberry Pi use [node-red install](https://nodered.org/docs/getting-started/raspberrypi)

2. After installation visit this webpage to access node-red's interface here [http://localhost:1880](http://localhost:1880) or IPOfTheNodeRedMachine:1880

3. Install the following nodes from Menu – Manage pallets - Install. Then search for these and install them one at a time
 * node-red-dashboard
 * node-red-contrib-iota-lib
 * node-red-contrib-modbus
 * node-red-node-base64
 * node-red-contrib-ui-media
 * node-red-node-ui-table

4. Now to import my flows from the /node-red folder in the repo.
* Copy the context of the Node-Red-Flows-Hackathon.json
* In node red go to Menu - Import-Clipboard, now paste the data there. Or you can select file to import it.
* Select import and after a few seconds you will have the complete project, 
* Click the Red deploy button and the code start and you can interact with it.


5. Install Streams-http-gateway:
* Follow instructions here: [https://github.com/iot2tangle/Streams-http-gateway](https://github.com/iot2tangle/Streams-http-gateway)
add steps cd/iota2tangle/Streams-http-gateway
reboot
now finish the instillation steps to compile and install, this might take a while.
Once its running stop it and go back to /pi


5. Install Keepy
* Follow instructions here:[https://github.com/iot2tangle/Keepy](https://github.com/iot2tangle/Keepy)
 -if you encounter a "mysqlserver has no installation candidate" message run sudo apt install mariadb-server-10.0
  instead to install mariadb


6.Install program to generate QR images:
*Instructions here  [https://pypi.org/project/PyQRCode](https://pypi.org/project/PyQRCode)

install Node-red will be looking for qr here /usr/local/bin/

7. Optional, New improved wallet interaction with IOTA-Payment-Module. Not completely tested yet
* follow instructions here [IOTA-Payment-Module](https://github.com/iota-pay/iota-payment-module)
git clone https://github.com/iota-payment-module
cd iota-payment-module
create a .env file in examples folder and add your seed like this seed=yourseedhereyourseedhere….
to run node 06_websockets.js 
it will start and generate a the first address for the seed. You can then load this address with some tokens. Any “payouts” you make will be come from this address.

8. Optional, Create your own DiD and VC
* How to build generate and attach your own DiD [https://github.com/huhn511/trust-fabric](https://github.com/huhn511/trust-fabric)
* How to build generate and attach your own DiD [hhttps://github.com/huhn511/iota-identity-js-workshop](https://github.com/huhn511/iota-identity-js-workshop)


