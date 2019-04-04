
# Staring Node Red 

You can start the Node Red with:

    $  node-red 

and on your browser: 
* Deploy page

    `localhost:1880`

![Deploy page](https://raw.githubusercontent.com/Jose-Nogueira/node-red/master/node%20red.png)

* UI page (if you are using the node-red-dashboard, if not, this page does not exist)

    `localhost:1880/ui`

![UI pag](https://raw.githubusercontent.com/Jose-Nogueira/node-red/master/ui.png)

This is going to use the default settings for your user login on your PC. You can find the file settings and the actual flow description on the folder `~/.node-red/`.

Alternatively you can start the Node Red passing the files you want

    $   node-red [-v] [-?] [--settings settings.js] [--userDir DIR]
                [--port PORT] [--title TITLE] [--safe] [flows.json]

In the setting file, by default `~/.node-red/settings.js`, you can change some parameters as you want.

For example:
* change the default port on the ` uiPort: process.env.PORT || 1880,`, the default is 1880;
* use other flow file you as created on the `flowFile: 'flows.json',`;
* you can add a login page to you node red deploy page `adminAuth:`, you have a full example on the default setting.js file. For the password you need to convert your pass to hash code the node red use bcrypt. Alternatively you can login using Github or Twitter. By default you not have login page.
* and more...

### Also you can add more modules, like node-red-dashboard and more
You can install by the terminal 

    $ npm install node-red-dashboard

and for other modules you can find in [Node-RED Library](https://flows.nodered.org/?num_pages=1).

Or you can install by the Deploy page, in the menu click on `Manage palette` and go to the tab install, find and click on install

![Manage palette](https://raw.githubusercontent.com/Jose-Nogueira/node-red/master/modulos.png)