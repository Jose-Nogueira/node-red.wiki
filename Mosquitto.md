
# 1º Step
Install mosquitto

    $ sudo apt update
    $ sudo apt install mosquitto

To verify the install was successful:

    $ mosquitto --help
    
    mosquitto version 1.4.8 ...

You can also install the mosquitto-clients

    $ sudo apt install mosquitto-clients

But i prefer to use a graphic interface to subscribe and publish messages, like the `MQTTLens` for google chrome browser. You can install the `Google Chrome`, and next install [MQTTLens extensions](https://chrome.google.com/webstore/detail/mqttlens/hemojaaeigabkbcookmlgmdigohjobjm)


***

# 2º Step
You can start the mosquitto using the following command

    $ mosquitto

By default, the mosquitto, start on the port 1883, and without using any password. The port and the configuration file you can change on the command, like:

   $ mosquitto [-c config_file] [-d] [-h] [-p port]

You can also add a user and password with the following command you gone create a `passwd` file

    $ sudo mosquitto_passwd -c /etc/mosquitto/passwd admin

    and write the password

Now you need to create a configuration file, and the default place is `/etc/mosquitto/conf.d/default.conf`, so

    $ sudo nano /etc/mosquitto/conf.d/default.conf

and put here the configurations you want. To save and create the file use `Ctrl + O` and press `enter`, to exit use `Ctrl + X`.

#### Some configurations you can use:
* To use the user and password you created before add the following code to the file
```json
allow_anonymous false
password_file /etc/mosquitto/passwd
```

* 

# 3ª Step (Optional)
Open up a port on our firewall:

    $ sudo ufw allow 1883
