1. Edit the `/etc/dhcp/dhclient6.conf` file, and add the following line:
````
timeout 10;
````

2. Check the interface.

   If it's not `eth0`, replace `eth0` to the current interface name in step 3 and 4.
````
ip link
````

3. Edit the `/etc/network/interfaces` file, and add the following line:
````
iface eth0 inet6 auto
    up sleep 5
    up dhclient -1 -6 -cf /etc/dhcp/dhclient6.conf -lf /var/lib/dhcp/dhclient6.eth0.leases -v eth0 || true
````

4. Renew the IPv6 address:
````
ifdown eth0 && ifup eth0
````

5. Test IPV6:
````
curl ip.sb
curl -4 ip.sb
````
