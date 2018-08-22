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
