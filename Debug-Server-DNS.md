## Debugging network problems for server



port forward is in /etc/rc.local see [this ubuntu forum question](http://askubuntu.com/questions/427600/persist-port-routing-from-80-to-8080) for reference.  A more secure way is listed in the question which we could explore. Command currently used is:

    sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000

To show firewall rules:

    iptables --table nat --list

apache2 is running on port 80, but traffic from 80 gets redirected to 3000 where node is running

## Localhost IP Tables

Check out this [solution](https://serverfault.com/questions/211536/iptables-port-redirect-not-working-for-localhost)


## Solution

Run this command on windows host machine (replace "VM name"):

    “C:/Program Files/Oracle/VirtualBox/VBoxManage modifyvm "VM name" --natdnshostresolver1 on


