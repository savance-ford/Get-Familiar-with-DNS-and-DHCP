# C4 M2 L6 Qwiklab: Get Familiar with DNS and DHCP

## Linux commands reminder

In this lab, we'll use a number of Linux commands that were explained during Course 3. This is a reminder of what these commands do:

- ``sudo <command>``: executes a command with administrator rights
- ``ls <directory>``: lists the files in a directory
- ``cat <file>``: prints the whole contents of a file
- ``tail <file>``: prints the end of a file (10 lines by default)
- ``nano <file>``: opens a text editor to edit the file

We will also be using the ``service`` command, shown in a previous lab, and we will present a number of new commands like ``ip``, ``dig`` and ``dhclient``. We will briefly explain what these commands do when they are shown. Remember that you can always read the manual page using ``man <command_name>`` to learn more about a command.

While you can copy and paste the commands presented in this lab, we recommend typing them out manually, to help with understanding and remembering these commands.

## The scenario

The company that you are working for has dnsmasq set up to manage the DNS and DHCP needs of the network.

Currently, almost all of the DHCP range is being used to serve dynamic IPs. A number of servers will be added to the network and those should be configured with known IPs.

Your task in this lab is to modify the configuration of this dnsmasq setup so that those servers always have the same IPs. To do this, not only will you need to give those servers the requested IPs, but also reduce the range for the dynamic IPs.

## Network setup

Because you follow the rule of never testing in production, you will experiment with the necessary changes in a machine that is simulating the network. You should do this instead of trying these commands out in the actual DNS server.

In real life, after you were done experimenting you would then apply the same changes that you tried in the test instance to the production instance that is running dnsmasq on the network.

Let's have a look at this simulated network configuration.

For our test instance, we have configured a virtual network interface (called ``eth_srv``) which the DNS and DHCP server will listen on. We can see the state of that interface with the ``ip`` command. The following will show information about the network configuration:

```
ip address show eth_srv
```

```
3: eth_srv@eth_cli: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 02:77:6e:8c:ae:4d brd ff:ff:ff:ff:ff:ff
    inet 192.168.1.1/24 scope global eth_srv
       valid_lft forever preferred_lft forever
    inet6 fe80::77:6eff:fe8c:ae4d/64 scope link 
       valid_lft forever preferred_lft forever
```

We can see that this interface is configured to have the ``192.168.1.1`` IPv4 address in a network with a /24 or 255.255.255.0 netmask.

Additionally, we have another virtual network interface that we will use to simulate a client talking to the server and requesting DNS or DHCP traffic. This interface is called ``eth_cli`` and we can see the state using an equivalent command as the one mentioned above:

```
ip address show eth_cli
```

OUTPUT:
```
2: eth_cli@eth_srv: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether b6:31:4c:f8:9a:a2 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::b431:4cff:fef8:9aa2/64 scope link 
       valid_lft forever preferred_lft forever
```

In this case we can see that the interface does not have an IPv4 address (yet).

## Current configuration setup

As mentioned, your company already has dnsmasq deployed on the network. In this lab we are going to make a few changes to the existing config. Let's look first at the current config.

The current config is stored in ``/etc/dnsmasq.d/mycompany.conf``. Let's check out its contents with the ``cat`` command:

```
cat /etc/dnsmasq.d/mycompany.conf
```

OUTPUT:

```
# This is the interface on which the DHCP server will be listening to.
interface=eth_srv
 
# This tells this dnsmasq to only operate on that interface and not operate
# on any other interfaces, so that it doesn't interfere with other running
# dnsmasq processes.
bind-interfaces
 
# Domain name that will be sent to the DHCP clients
domain=mycompany.local
 
# Default gateway that will be sent to the DHCP clients
dhcp-option=option:router,192.168.1.1
 
# DNS servers to announce to the DHCP clients
dhcp-option=option:dns-server,192.168.1.1
 
# Dynamic range of IPs to use for DHCP and the lease time.
dhcp-range=192.168.1.2,192.168.1.254,24h
```
## Explanation of the meanings of these settings:

- <b>interface</b> is the name of the interface that will be used for listening to DHCP requests and serving replies; we are setting it to our virtual eth_srv interface.
- <b>bind-interfaces</b> means that dnsmasq will operate on that interface only and ignore the others.
- <b>domain</b> is the domain name used on the network.
- <b>dhcp-option</b> allows us to give the DHCP clients optional additional information. In this case we are setting the <b>router</b> (also known as default gateway) and the <b>dns-server</b>. When the clients receive the DHCP reply they will also receive and apply this configuration.
- <b>dhcp-range</b> indicates the range of IPs that are available to be used for dynamic IP assignment as well as the length of the lease. In this case, the whole network (except for the DHCP server) is currently available as part of the dynamic range. We know that we need to change this. The lease is currently set to 24h, which might not be a great idea if our network has a lot of devices that are only visible for short periods of time.

## Enabling debug logging

When experimenting with changes in a service, it's a good idea to enable debug logging so that we can understand what's going on and why.

dnsmasq is running as a daemon in the background. We can query the status using the service command learned in the previous lesson:

```
sudo service dnsmasq status
```
OUTPUT:
```
Checking DNS forwarder and DHCP server: dnsmasq(running).
```

We can see that the service is running and that the last lines were generated by it.

<pre>Note: If you get a prompt of the format lines 1-18/18 (END), this means you can scroll to the right to see any additional output that is currently not visible. You can quit this view by pressing q.</pre>

In order to enable debug logging we are going to stop the running service and modify the dnsmasq config file. To do that, first stop the dnsmasq daemon:

```
sudo service dnsmasq stop
```

To edit the configuration, let's open the configuration file using a text editor called nano.

```
sudo nano /etc/dnsmasq.d/mycompany.conf
```

In this file, we need to add the ``log-queries`` option, and tell dnsmasq where to log.

- At the end of this file, add a line that contains the ``log-queries`` option.
- After that line, add a line that defines the log file location, like this:

OUTPUT:

```
# This is the interface on which the DHCP server will be listening to.
interface=eth_srv
 
# This tells this dnsmasq to only operate on that interface and not operate
# on any other interfaces, so that it doesn't interfere with other running
# dnsmasq processes.
bind-interfaces
 
# Domain name that will be sent to the DHCP clients
domain=mycompany.local
 
# Default gateway that will be sent to the DHCP clients
dhcp-option=option:router,192.168.1.1
 
# DNS servers to announce to the DHCP clients
dhcp-option=option:dns-server,192.168.1.1
 
# Dynamic range of IPs to use for DHCP and the lease time.
dhcp-range=192.168.1.2,192.168.1.254,24h
 
log-queries
 
log-facility=/var/log/dnsmasq.log
```

Once you've done this, press "Ctrl-X" to exit the editor. It will ask you to save your changes. Press "Y" for yes and then enter at the filename prompt.

We have made a change to the configuration file. Now we need to verify that it does what we intend it to do. The first step is to verify the syntax of the file is correct. To do this, we can use a parameter to dnsmasq: ``--test``

```
sudo dnsmasq --test -C /etc/dnsmasq.d/mycompany.conf
```

OUTPUT:

```
dnsmasq: syntax check OK.
```

If instead you get an error like: "``dnsmasq: bad hex constant at line 21 of /etc/dnsmasq.d/mycompany.conf``", it means that you have an error in the line indicated. Open the file with nano once again, and review and fix whatever is wrong in that line.

Once the configuration file passes a syntax check, start the daemon:

```
sudo service dnsmasq start
```
