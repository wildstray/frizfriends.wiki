# FRITZ!Box VPN to MikroTik

First step is to create a WireGuard interface on the MikroTik, for our example wireguard3:

![screen1](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen1.png)

Then, take note of listen port and public key:

![screen2](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen2.png)

Create an IP address for the interface wireguard3 (MANDATORY):

![screen3](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen3.png)

Create a static route of the remote network (usually 192.168.188.0/24) on wireguard3:

![screen4](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen4.png)

If you need to make the remote LAN reachable from the LAN behind the MikroTik, configure this NAT in IP firewall:

![screen5](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen5.png)

On the FRITZ!Box (excuse me, used Italian language on my FRIT!Box), in Internet, Abilitations, VPN (WireGuard), add a connection:

![screen6](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen6.png)

Choose the second option:

![screen7](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen7.png)

Choos these options, so you can manually configure a Wireguard VPN:

![screen8](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen8.png)

Then, download the settings file and close the wizard:

![screen9](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen9.png)

The setting file, always named wg_config.conf, appears like this:

```
[Interface]
Address = 172.16.30.1/24
DNS = 192.168.188.1
DNS = fritz.box

[Peer]
PublicKey = XNQvEnlBGiqvDCLH6JhCQFPwMgfel11XljS0evN89Bk=
PresharedKey = yTJKDOrNY8Hx4W1nGT2xpz6w6n+kRGY3+z7KOlndOFU=
AllowedIPs = 192.168.188.0/24
Endpoint = <redacted>.myfritz.net:58020
PersistentKeepalive = 25
```

So return to the MikroTik and create a WireGuard peer using PublicKey, PresharedKey and AllowedIPs from wg_config.conf:

![screen10](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen10.png)

After a few seconds, the counters must keep increasing. On the FRITZ!Box, in Internet, Abilitations, VPN (WireGuard) the configured connection must have a green dot:

![screen11](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen11.png)

From the MikroTik (or the LAN behind the MikroTik) you can now ping the FRITZ!Box and devices connected to it:

![screen12](https://github.com/wildstray/frizfriends/blob/main/MikroTik/screen12.png)
