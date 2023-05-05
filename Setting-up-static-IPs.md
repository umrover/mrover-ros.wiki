The best way to set up a static interface for a device is to use `nmcli`. This is a command line utility that sets network settings through NetworkManager, which is a high level systemd unit that is responsible for controlling the networking stack on Ubuntu. Many of the other methods you will see on the internet for doing this are outdated or involve configuration below the level of NetworkManager, which has the ability to override those settings. The following allows you to add a static ipv4 "connection" in NetworkManager that persists across reboots: 

```bash
# get the name of the interface you are interested in
ip l
# add a connection
nmcli con add type ethernet ifname <name of interface> con-name <choose a name> 
# confirm your connection was added 
nmcli con
# set the static ip, tell NetworkManager not to use DHCP
nmcli con mod <con name> ipv4.address <static ip> ipv4.method manual
# wait 10 seconds, check that the connection is green
nmcli con 

```

To also forward internet from the base station enter the following on it:

```bash
iptables -t nat -A POSTROUTING -o <interface with internet, usually this starts with 'w'> -j MASQUERADE
sysctl -w net.ipv4.ip_forward=1
```

And on the device that is connected to base station:

```bash
nmcli con mod <con name> ipv4.gateway <ip of base station, usually '10.0.0.7'>
```

### Raspberry Pi Issues
On the Pi we had an issue where `eth0` kept being unmanaged. To fix this add `except:type:ethernet` to `/usr/lib/NetworkManager/conf.d/10-globally-managed-devices.conf` to `unmanaged-devices` under `[keyfile]`. See: https://superuser.com/a/1632034


### Resources

You should never make persistent changes with `ip` but if you need to: https://access.redhat.com/sites/default/files/attachments/rh_ip_command_cheatsheet_1214_jcs_print.pdf

### Configuring Radios

If you want to temporarily change the IP of your laptop to be on the same network as one of the radios (e.g. radio is 10.2.0.1 so you want your IP to be 10.2.0.7), you can do the following:

```sudo ip addr add dev enp0s31f6 10.2.0.7/24```