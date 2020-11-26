# Welcome to the IOTA-Trust-Drinking-Water wiki!
## THIS PAGE IS UNDER CONSTRUCTION,
These are just my personal notes




Log into your Rpi’s console:

install node-red for Raspberry Pi use [node-red install](https://nodered.org/docs/getting-started/raspberrypi)
install the following nodes from Menu – Manage pallets - Install. Then search for these and install them one at a time
1. node-red-dashboard
2. node-red-contrib-iota-lib
3. node-red-contrib-modbus
4. node-red-node-base64
5. node-red-contrib-ui-media
6. node-red-node-ui-table

Now to import my flows from the /node-red folder in the repo.
1. Copy the context of the Node-Red-Flows-Hackathon.json
2. In node red go to Menu - Import-Clipboard, now paste the data there. Or you can select file to import it.
3. Select import and after a few seconds you will have the complete project, 
4. Click the Red deploy button and the code start and you can interact with it.

Install Streams-http-gateway:
-Follow instructions here: https://github.com/iot2tangle/Streams-http-gateway
add steps cd/iota2tangle/Streamshttp-gateway
reboot
now finish the instillation steps to compile and install, this might take a while.
Once its running stop it and go back to /pi


Install Keepy
- follow instructions here:https://github.com/iot2tangle/Keepy
mention MarioDb
set passwords
set gateway url to 0.0.0.0 do it for both and save to .env


install IOTA-Payment-Module:
- follow instructions here [IOTA-Payment-Module](https://github.com/iota-pay/iota-payment-module)
git clone https://github.com/iota-payment-module
cd iota-payment-module
create a .env file in examples folder and add your seed like this seed=yourseedhereyourseedhere….
to run node 06_websockets.js 
it will start and generate a the first address for the seed. You can then load this address with some tokens. Any “payouts” you make will be come from this address.


install QR:
Install Python packages `qrcode`
pip3 install qrcode
install here/usr/local/bin/
 https://pypi.org/project/PyQRCode/

