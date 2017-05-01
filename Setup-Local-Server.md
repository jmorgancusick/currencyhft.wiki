## VirtualBox and Ubuntu VM

1. Download [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

    * Select the operating system that you are _currently_ running (your "host")

2. Download [Ubuntu Desktop 16.04](https://www.ubuntu.com/download/desktop)

    * Select "Not now, take me to the download"

3. Open VirtualBox

4. Click New

   * Name the VM something. 

   * Type: Linux
   
   * Version: Ubuntu (64-bit)

5. Select memory size (1024 or 2048 MB)

6. Create a virtual hard disk now

   * VDI

   * Dynamically allocated

   * Select disk size (10 - 20 GB)

7. Click Start

7. Select the ubuntu-16.04.2-desktop-amd64.iso file you just downloaded

    * Click Start


7. Walk through Ubuntu installation

    * Select English and click "Install Ubuntu"

    * Check "Download updates while installing Ubuntu" and click "Continue"

    * Keep "Erase disk and install Ubuntu" checked (this will **NOT** delete your host operating system) and click "Install Now"

    * Click "Continue" if asked to write changes to disk

8. More Ubuntu Installation

    * Select New York as region and click "Continue" (should be default)

    * Select "English (US)" for keyboard layout and click "Continue" (should be default)

    * Name your computer, give it a password and click "Continue"

8. Wait...

8. Click "Restart Now"

8. If prompted to "Please remove the installation medium, then press ENTER:" just press enter

9. Install VirtualBox Guest Additions (full screen, shared clipboard, etc.). Once logged in, click "Devices" in the VirtualBox toolar then "Insert Guest Additions CD image..."

    * click "Run", type in your VM's password then click "Authenticate"

    * Press enter when finished

    * Enable bi-directional clipboard

        * In toolbar: Devices -> Shared Clipboard -> Bidirectional

    * Restart the VM (top right corner)

    * **NOTE:** If you do not see the "Insert Guest Additions CD image" option or this method does not work, follow this [alternative guide to install Ubuntu Guest Additions](https://virtualboxes.org/doc/installing-guest-additions-on-ubuntu/)

## Install Server Dependencies

**Note:** password is Ubuntu VM password and type "y" then hit enter when prompted

1. Open terminal ("Search your computer" from the dock and type "terminal")

2. Install [git](https://git-scm.com/)

    `sudo apt-get install git`

3. Install [node.js](https://nodejs.org/en/)

~~~
sudo apt-get install nodejs
sudo apt-get install npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
~~~

4. Install [MySQL](https://www.mysql.com/)

    * Run the command

    `sudo apt-get install mysql-server`

    * Use blank root password for all (about 3 enters in total)

    * verify

        `sudo mysql -uroot`

        * **Note:** blank password

        `mysql -u sdd -p -h currencyhft.com`

        * **Note:** use given password in slack

        * **Note:** "exit" or Ctrl-D to exit MySQL prompt

    * see [MySQL Page](https://github.com/jmcusick/currencyhft/wiki/MySQL-Notes) for more info

5. Install C++ Connector (C++ MySQL Interface)

    * Install the [c++ boost library](http://www.boost.org/)

        `sudo apt-get install libboost-all-dev`

    * Install [C++ Connector](https://dev.mysql.com/doc/connector-cpp/en/)

        `sudo apt-get install libmysqlcppconn-dev`

6. Install Python Libraries

    `sudo pip install python-dateutil --upgrade`

    `sudo pip install schedule`

    `sudo apt-get install python-lxml`

    `sudo pip install requests`

7. MySQL Install (Only for local SQL testing or main server install)

    See [Installation and Other Notes](https://github.com/jmcusick/currencyhft/wiki/MySQL-Notes)

## Setup Repo

1. [Setup git ssh key](https://github.com/jmcusick/currencyhft/wiki/Setup-Git-SSH-Key)

11. Pull repo from github
    
~~~
cd ~/Documents
mkdir sdd
cd sdd
git clone git@github.com:jmcusick/currencyhft.git
~~~

3. **Add credentials file (see slack)**

## Run the server

1. Install back-end node modules and compile

~~~
cd ~/Documents/sdd/currencyhft/node
npm install
cd src
node-gyp configure build
~~~

2. Start the data server

~~~
cd ~/Documents/sdd/currencyhft/node
npm start
~~~

2. Install front-end node modules (in a separate window)

~~~
cd ~/Documents/sdd/currencyhft/frontend
npm install
~~~

2. Start front-end server

~~~
cd ~/Documents/sdd/currencyhft/frontend
npm run dev
~~~

3. Open Firefox (in the VM), navigate to:

    `127.0.0.1:3000`

## Other additions

* Port forwarding, use host browser to hit website

* Vagrant or exported Virtualbox 

## Troubleshooting

* [vboxclient the virtualbox kernel service is not running](http://askubuntu.com/questions/642991/virtualbox-ubuntu-14-04-vboxclient-the-virtualbox-kernel-service-is-not-runnin)

* Alternate MySQL Connect/C++ Download

    1. Download the boost library
           
           sudo apt-get install libboost-all-dev

    2. Manually download the binary [here](https://dev.mysql.com/downloads/connector/cpp/)

    3. Manually copy files into correct directory

           sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/include/* /usr/include
           sudo mv ~/Downloads/mysql-connector-c++-1.1.8-linux-ubuntu16.10-x86-64bit/lib/* /usr/lib/
