# FAQ (Frequently Asked Questions)
## What boards/OSes does PiVPN support?
PiVPN runs at least on the following boards:
* Raspberry Pi 1/2/3 running Raspbian Jessie, Raspbian Jessie Lite.
* All SBC's running DietPi. This is currently: Raspberry Pi's (all models), Odroid C1, Odroid C2 (arm64), Odroid XU3/4, Pine A64, NanoPi NEO, NanoPi NEO Air, NanoPi M1, NanoPi M2/T2, NanoPi M3/T3, Banana Pi Pro Banana Pi M2+, OrangePi PC and OrangePi One
* Most servers running a Debian or Ubuntu based distro.

### What About Octopi? 

https://github.com/guysoft/OctoPi/issues/373 OctoPi doesn't play well with PiVPN installer as they use a git wrapper that blocks it from running as root user. 

To disable the git wrapper please do: `sudo rm /root/bin/git`

## Can I change the hostname, the IP address, protocol or port after the install?
Yes. To change the hostname or IP address, you will need to change `/etc/openvpn/easy-rsa/pki/Default.txt` and your `.ovpn` files if you have already generated them. 

## My ISP doesn't give me a static external IP address, so my servers IP address keeps changing!
You will need a dynamic DNS service and a hostname. If your IP address changes, your hostname will then automatically point to the new IP address. Some free dynamic DNS services are <http://noip.com> or <http://freedns.afraid.org/>.

## Installing with pi-hole
You can safely install pivpn on the same raspberry pi as your pi-hole install.  If you point your openvpn clients to the IP of your pi-hole for DNS (so they get ad blocking etc) then you will want to be sure you create `/etc/dnsmasq.d/02-pivpn.conf` and add for example: `listen-address=127.0.0.1, 192.168.1.2, 10.8.0.1`a or `interface=tun0` to allow dns resolution from the vpn interface.

Note your listen-address may just contain 127.0.0.1, the next IP should be the local IP of your pi-hole and the final IP, 10.8.0.1 is the PiVPN vpn interface.

If you set this and have your vpn clients use 192.168.1.2 (in my example) as their DNS then you will get ad blocking over your VPN connections.

More Detailed setp-by-step read: https://github.com/pivpn/pivpn/issues/885


## Allow Clients to connect but block their access to the internet

If you don't want your VPN clients to be able to access the internet simply comment the following line in `/etc/openvpn/server.con`

```
push "redirect-gateway def1"
```

**If you remove the above PUSH command, you'll need to add a route PUSH command to get access to your LAN.
Add the PUSH command:**

`push "192.168.2.0 255.255.255.0"`

**Ensure that the IP and netmask match what the VPN side of the network is.**

## How Can I Migrate my configs to another PiVPN Instance? 

you can achieve that by copying your /etc/openvpn folder to your new Raspberry pi, one method that works is using scp. 

Example: 
```
scp -pr /etc/openvpn/ root@192.168.101.124:/etc/

```

## How to resolve local hostnames? 

to resolve local hostnames all you have to do is to use your router as DNS Server instead of using other public DNS providers. 
If you have already a working installation of OpenVPN, all you need to do is to edit `/etc/openvpn/server.conf` and change the following line: 

```
#Assuming your router IP address is 192.168.1.1
push "dhcp-option DNS 192.168.1.1"
```
Alternatively you can change `/etc/hosts` file and add `<IPAddress> <hostname>` 
Example: 
```
192.168.1.1   JohnDoeRouter
192.168.1.2	JohnDoePC
192.168.1.3	JaneDoePC
192.168.1.4   CatPC
192.168.1.5   DogPC
```
## How to kick a connected client

from Issue #577

1. Stop the server with `sudo systemctl openvpn stop`
2. Edit the server config with `sudo nano /etc/openvpn/server.conf`
3. Add this line`management 127.0.0.1 PORT` (replace PORT with a port number, like 1234)
3. Save the file and exit
5. Start the server with `sudo systemctl openvpn start`

To connect to the management interface, use `nc 127.0.0.1 PORT`, then disconnect a client with `kill CLIENTNAME`, use CTRL-C to exit.

More info [here](https://openvpn.net/community-resources/management-interface/). Consider also setting a password on the management interface as suggested on the [manual](https://community.openvpn.net/openvpn/wiki/Openvpn24ManPage).