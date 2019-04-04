# 1º Step

Install the Node Package Manager (npm):

    $  sudo apt-get install npm

To verify the install was successful:

    $  npm -v

    3.5.2

### Option 1 (install nodejs v10.15.3) easier
Install the nodejs on ubuntu for others systems, you can find more information [here](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions-enterprise-linux-fedora-and-snap-packages), for Debian and Ubuntu based Linux distributions more information [here](https://github.com/nodesource/distributions/blob/master/README.md):

    $  curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash - sudo apt-get install -y nodejs


To verify if the installation was successful:

    $  node -v

    v10.15.3

### Option 2 (install nodejs v10.15.3)
Go to the official and download the version you need:
    [https://nodejs.org/en/download/](https://nodejs.org/en/download/)

In my case [Linux(x64)](https://nodejs.org/dist/v10.15.3/node-v10.15.3-linux-x64.tar.xz)

In the download folder:

    (in my case i need the version node-v10.15.3-linux-x64)
    $  tar xf node-v10.15.3-linux-x64.tar.xz
    $  sudo ln -s `pwd`/node-v10.15.3-linux-x64/bin/node /usr/bin/node

To verify if the installation was successful:

    $  node -v

    v10.15.3


***

# 2º Step (Install the [Node Red](https://nodered.org/docs/getting-started/))
Install:

    $  sudo npm install -g --unsafe-perm node-red

To verify if the installation was successful:

    $  node-red --help

    Node-RED v0.20.3
    ...


***

# 3º Step (Optional)
Open up a port on your firewall:

    $ sudo ufw allow 1880