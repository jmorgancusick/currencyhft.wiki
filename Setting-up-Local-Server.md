## Running Ubuntu VM

1. Download [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

2. Download [Ubuntu Desktop 16.04](https://www.ubuntu.com/download/desktop)

3. Open VirtualBox

4. Click New

   * Name the VM something. 

   * Type: Linux
   
   * Version: Ubuntu (64-bit)

5. Select memory size (1024 or 2048 MB)

6. Create a virtual hard disk now

   * VDI

   * Dynamically allocated

   * Select disk size (8 - 20 GB)

7. Walk through rest of VirtualBox installation, select the downloaded Ubuntu 16.04 iso file

8. Walk through ubuntu installation

9. Install VirtualBox [Ubuntu Guest Additions](http://askubuntu.com/questions/2 [2743/how-do-i-install-guest-additions-in-a-virtualbox-vm)

   Gives access to full screen, shared clipboard, etc.

10. Set up git ssh key

   * Step 1: [Generate ssh key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

   * Step 2: [Add key to Github](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) 

11. Pull repo from github

   `git clone git@github.com:jmcusick/currencyhft.git [optional_local_directory_here]`
