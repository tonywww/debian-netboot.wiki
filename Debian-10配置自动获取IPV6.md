1. 修改`/etc/dhcp/dhclient6.conf`文件，加入以下语句:
````
timeout 10;
````

2. 运行以下命令查看interface名称. (一般为`eth0`或`ens3`等)

   如果interface名称不是`eth0`，请将步骤3、4里的`eth0`替换为实际的interface名.
````
ip link
````

3. 修改`/etc/network/interfaces`文件，加入以下语句:
````
iface eth0 inet6 auto
    up sleep 5
    up dhclient -1 -6 -cf /etc/dhcp/dhclient6.conf -lf /var/lib/dhcp/dhclient6.eth0.leases -v eth0 || true
````

4. 更新IPV6地址:
````
ifdown eth0 && ifup eth0
````

5. 测试IPV6:
````
curl ip.sb
curl -4 ip.sb
````


