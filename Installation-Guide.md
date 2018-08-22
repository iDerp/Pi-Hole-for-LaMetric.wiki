# Pi-Hole Status for LaMetric Installation Guide
### Created by iDerp


## 1) Download the Pi-Hole LaMetric App
Open the LaMetric App on your smartphone, go to the store, search for "[Pi-Hole Status](https://apps.lametric.com/apps/pi-hole_status/6943)" and download the app.

## 2) Clone the Repo
You may either clone the repo or download the repo.
* Cloning the Repo with Git commandline
Open a command prompt or equivalent for non-windows users and run the following:

`git clone https://github.com/iDerp/Pi-Hole-for-LaMetric.git`
![Demo Image of Git Clone](https://i.imgur.com/RgJhIvD.png)

## 3) Load all packages
Make sure to CD into the directory housing all the files on the repo. After you have done that, run `npm i`

![npm i example](https://i.imgur.com/6ZxKnal.png)

## 4) Rename the config
Rename the file `example.config.json` to `config.json`

## 5) Find the IPs of your Pi-Hole & LaMetric
We will be using our router for this.
Navigate to your router's IP, usually 192.168.1.1 or 10.0.0.1
If you are prompted with a login, the login is usually "admin" for the username and "password" for the password.

After logging in, find the "attached devices" tab, it may be different for non-Netgear routers.

![Attached Devices tab example](https://i.imgur.com/NplRRCw.png)

Now look for Pi-Hole & your LaMetric. The Pi-Hole device will be listed as what the system running it is called. In my case, "raspberrypi". The LaMetric will have a name starting with "LaMetric".

![Demo of devices on the network](https://i.imgur.com/yiaOaJp.png)

## 6) Add the IP(s) to the config
Open the config.json with the editor of your choice and add in the IP(s). This should be self explanatory.

## 7) Find the API key for your Pi-Hole
1) Navigate to your Pi-Hole web panel and login
2) Head to the settings tab on the left side
3) Select the "API/Web Interface" tab
4) Click the show API token button
5) You will then be brought to a page similar to the following. Copy the key from that page and paste it into the config file where necessary.

![Demo key page](https://i.imgur.com/bzLkBcX.png)

## 8) Find the key(s) for your LaMetric(s)
1) Login to your account here: https://developer.lametric.com
* If you don't have an account, sign up then login to that account on the LaMetric app from your smart phone.
2) Head to the "My Devices" tab

![My Devices Tab Example](https://i.imgur.com/Gf0zcAa.png)

3) Copy the API key for your LaMetric and put it into the config.json

![demo](https://i.imgur.com/3q47fIc.png)

## 9) Starting it up
Head over to your console window with the repo folder open. Now if all was done correctly, you should be able to run the following command `node index.js`. If there any connectivity issues, it will alert you.

![Demo of Script Running](https://i.imgur.com/oGZUXme.png)

## 10) That's it!
Now you can view your Pi-Hole Status right on your LaMetric!