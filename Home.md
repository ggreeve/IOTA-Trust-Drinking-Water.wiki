Welcome to the IOTA-Trust-Drinking-Water wiki!
THIS PAGE IS UNDER CONSTRUCTION,
These are just my personal notes




Loginto your Rpi’s console:

install node-red for Raspberry Pi use [node-red install](https://nodered.org/docs/getting-started/raspberrypi)
install the following nodes from Menu – Manage pallet, sea.
Node-red-dashboard
node-red-contrib-iota-lib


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
- follow instructions here:hhttps://github.com/iota-pay/iota-payment-module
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

