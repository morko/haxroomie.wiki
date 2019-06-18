# Tutorial topic

This tutorial will show you how to install haxroomie into a new VPS running Ubuntu 18.04 LTS.

# Prerequisites

- VPS with Ubuntu 18.04 LTS installed
- SSH access to the server
- An user to run haxroomie with **DO NOT RUN HAXROOMIE AS ROOT USER**

# Step 1: Make sure your system is updated

Run these in console to update the system:
```
sudo apt update
sudo apt upgrade
```

# Step 2: Install required dependencies

Run this command to install Git:
```
sudo apt install git
```

Installing Node.js from the default repositories gets us version 8.10.0, but haxroomie has been developed in a newer version. You can get a newer version following the installation instructions below.

To install Node.js and npm:
```
cd ~
curl -sL https://deb.nodesource.com/setup_10.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt install -y nodejs
```

# Step 3: Clone (download) the haxball repository

Use Git to get the haxball repository from git:
```
cd ~
git clone https://github.com/morko/haxroomie.git
```

Now you have a directory called `haxroomie` in your home directory.

# Step 4: Install haxroomie

Next we use the Node Package Manager (npm) to install the Node.js dependencies for haxroomie:
```
cd ~/haxroomie
npm install --production
```

This will also download the headless Chrome browser that haxroomie uses to run the rooms.

# Step 5: Install dependencies for the Chrome browser

You can try running haxroomie already, but it will probably fail if you have not previously installed Chrome using the Ubuntu package manager etc. Chrome requires some system libraries to run.

You can install the Chrome dependencies with:
```
sudo apt install gconf-service libasound2 libatk1.0-0 libc6 libcairo2 libcups2 libdbus-1-3 libexpat1 libfontconfig1 libgcc1 libgconf-2-4 libgdk-pixbuf2.0-0 libglib2.0-0 libgtk-3-0 libnspr4 libpango-1.0-0 libpangocairo-1.0-0 libstdc++6 libx11-6 libx11-xcb1 libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libxss1 libxtst6 ca-certificates fonts-liberation libappindicator1 libnss3 lsb-release xdg-utils wget
```

# Step 6: Prepare your room config

Haxroomie requires a config file to run. Copy one of the examples from `~/haxroomie/examples/config` directory to `~/haxroomie/config.js` and edit the `config.js` to suit your needs.

e.g.
```
cd ~/haxroomie
cp examples/configs/1-public-room.js ./config.js
nano ./config.js
```

# Step 7: Start haxroomie
```
cd ~/haxroomie
npm start
```


```