Tested on ubuntu 16.04LTS

# 1º Step

Install the Node Package Manager (npm):

    $  sudo apt-get install npm

To verify the install was successful:

    $  npm -v

    3.5.2

### Option 1 (install nodejs v4.2.6) easier but i do not know if it works because it is an older version than the recommended for the Node Red - need to be tested
Install the nodejs:

    $  sudo apt-get install nodejs-legacy

To verify the install was successful:

    $  node -v

    v4.2.6

### Option 2 (install nodejs v10.15.3)
Go to the official and download the version you need:
    [https://nodejs.org/en/download/](https://nodejs.org/en/download/)

In my case [Linux(x64)](https://nodejs.org/dist/v10.15.3/node-v10.15.3-linux-x64.tar.xz)

In the download folder:

    (in my case i need the version node-v10.15.3-linux-x64)
    $  tar xf node-v10.15.3-linux-x64.tar.xz
    $  sudo ln -s `pwd`node-v10.15.3-linux-x64/bin/node /usr/bin/node

To verify the install was successful:

    $  node -v

    v10.15.3


***

# 2º Step (Install the [Node Red](https://nodered.org/docs/getting-started/))
Install:

    $  sudo npm install -g --unsafe-perm node-red

To verify the install was successful:

    $  node-red --help

    Node-RED v0.20.3
    ...


***

# 3º Step (Optional)
Open up a port on our firewall:

    $ sudo ufw allow 1880