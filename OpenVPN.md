# FAQ (Frequently Asked Questions)

## How do I use Pi-hole with PiVPN?
You can safely install PiVPN on the same Raspberry Pi as your Pi-hole install, and point your VPN clients to the IP of your Pi-hole so they get ad blocking, etc. (replace `192.168.23.211` with the LAN IP of your Raspberry Pi).

Note that if you install PiVPN after Pi-hole, your existing Pi-hole installation will be detected and the script will ask if you want to use it as the DNS for the VPN, so you won't need to go through all these steps.

1. Edit the server config with `sudo nano /etc/openvpn/server.conf`
2. Remove every `push "dhcp-option DNS [...]"` line
3. Add this line `push "dhcp-option DNS 192.168.23.211"` to point clients to the PiVPN IP
4. Save the file and exit
5. Restart openvpn with `sudo systemctl restart openvpn`
6. Run `pihole -a -i local` to tell Pi-hole to listen on all interfaces

## How do I change the public IP/DNS name of the PiVPN after the install?
You will need to change `/etc/openvpn/easy-rsa/pki/Default.txt` and your `.ovpn` files if you have already generated them. 

## How do I allow clients access to my home network but not the internet through my PiVPN?

Replace the following line in `/etc/openvpn/server.conf`: `push "redirect-gateway def1"` with `push "route 192.168.23.0 255.255.255.0"` (assuming that 192.168.23.0 and 255.255.255.0 are respectively the network IP and netmask of your LAN). Then restart the openvpn service: `sudo systemctl restart openvpn`.

## How Can I Migrate my configs to another PiVPN Instance? 

Backup your server with `pivpn -bk`
copy the tar archive to your computer.
example using scp on linux: 
 
`scp <user>@<server>:~/pivpnbackup/<archivename> <path/on/local>`

**Install OpenVPN on the new pi/server**

1. Backup the current install: `sudo cp -r /etc/openvpn /etc/openvpn_backup`  
2. Extract the backup archive: `tar xzpfv <archive name>`  
3. Copy the extracted content: `sudo cp -r etc/openvpn /etc`  
4. Restart the openvpn service: `sudo systemctl restart openvpn` 

**OBS:** Please be aware of the difference between `/etc/` and `etc/`!  
/etc with the starting slash is a system directory  
etc/ without starting slash and tailing slash means its a directory in your current working dir.  

## How to resolve local hostnames? 

All you have to do is to use your router as DNS Server instead of using other public DNS providers. 
If you have already a working installation of OpenVPN, all you need to do is to edit `/etc/openvpn/server.conf` and replace every `push "dhcp-option DNS [...]"` line, with A SINGLE `push "dhcp-option DNS 192.168.23.1"` (assuming 192.168.23.1 is your gateway IP). Then restart the openvpn service: `sudo systemctl restart openvpn`.
 
Alternatively you can change `/etc/hosts` file and add `<IPAddress> <hostname>` 
Example: 
```
192.168.1.1   JohnDoeRouter
192.168.1.2   JohnDoePC
192.168.1.3   JaneDoePC
192.168.1.4   CatPC
192.168.1.5   DogPC
```
## Updating OpenVPN to newer version (PC/Desktop only, no SBCs)

If you installed an earlier version of PiVPN and wish to update OpenVPN to a newer version just do the following steps:

```
sudo -s
wget -O - https://swupdate.openvpn.net/repos/repo-public.gpg | apt-key add -
echo "deb http://build.openvpn.net/debian/openvpn/stable [osrelease] main" > /etc/apt/sources.list.d/openvpn-aptrepo.list
exit
```

Where [osrelease] should be replaced with:
- **stretch** (Debian 9.x)
- **buster** (Debian 10.x)
- **xenial** (Ubuntu 16.04)
- **bionic** (Ubuntu 18.04)

More information can be found here: <https://community.openvpn.net/openvpn/wiki/OpenvpnSoftwareRepos>

## Setting up static IP for clients

**If you installed PiVPN on or after Feb 17th 2020 static IPs are set by default.**

1. Add this line `client-config-dir /etc/openvpn/ccd` in `/etc/openvpn/server.conf`
2. Create client config directory: `sudo mkdir /etc/openvpn/ccd`
3. Fix permissions: `sudo chown -R openvpn:openvpn /etc/openvpn/ccd`
4. Adding clients: `sudo nano /etc/openvpn/ccd/exampleuser` (Add clients with their common name, in this case `exampleuser.ovpn`)
5. Configuring static IP: add this line `ifconfig-push 10.8.0.3 255.255.255.0` to `/etc/openvpn/ccd/exampleuser`
6. Restart openvpn with `sudo systemctl restart openvpn`

(Here 10.8.0.3 is going to be static IP for user `exampleuser`, if you want to configure additional users, repeat from step 4)

**Note: You have to assign static IP for all clients in order to avoid IP address conflict.**

## How to kick a connected client

From issue [#577](https://github.com/pivpn/pivpn/issues/577)

1. Stop the server with `sudo systemctl openvpn stop`
2. Edit the server config with `sudo nano /etc/openvpn/server.conf`
3. Add this line`management 127.0.0.1 PORT` (replace PORT with a port number, like 1234)
3. Save the file and exit
5. Start the server with `sudo systemctl openvpn start`

To connect to the management interface, use `nc 127.0.0.1 PORT`, then disconnect a client with `kill CLIENTNAME`, use CTRL-C to exit.

More info [here](https://openvpn.net/community-resources/management-interface/). Consider also setting a password on the management interface as suggested on the [manual](https://community.openvpn.net/openvpn/wiki/Openvpn24ManPage).

## Connecting over mobile data

Trouble connecting over mobile data?  Try [this](https://github.com/pivpn/pivpn/issues/54)