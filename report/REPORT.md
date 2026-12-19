# KT6: скриншоты + скриншоты выводов команд

## 1. Сетевые настройки ВМ (скриншоты VirtualBox)

### router (Internal Network: net-dhcp, net-static)
![router network settings](screenshots/router-network-settings.png)

### client-dhcp (Internal Network: net-dhcp)
![client-dhcp network settings](screenshots/client-dhcp-network-settings.png)

### client-static (Internal Network: net-static)
![client-static network settings](screenshots/client-static-network-settings.png)

## 2. Выводы команд

### Router
![router commands](screenshots/router-commands.png)

```text
===== ip a =====
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:29:3c:77 brd ff:ff:ff:ff:ff:ff
    inet 10.0.10.1/24 brd 10.0.10.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe29:3c77/64 scope link 
       valid_lft forever preferred_lft forever
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:d4:07:01 brd ff:ff:ff:ff:ff:ff
    inet 10.0.20.1/24 brd 10.0.20.255 scope global enp0s8
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fed4:701/64 scope link 
       valid_lft forever preferred_lft forever
4: enp0s9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:2f:38:8d brd ff:ff:ff:ff:ff:ff
    inet 10.0.4.15/24 metric 100 brd 10.0.4.255 scope global dynamic enp0s9
       valid_lft 86294sec preferred_lft 86294sec
    inet6 fd17:625c:f037:4:a00:27ff:fe2f:388d/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 86296sec preferred_lft 14296sec
    inet6 fe80::a00:27ff:fe2f:388d/64 scope link 
       valid_lft forever preferred_lft forever
===== ip r =====
default via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100 
10.0.4.0/24 dev enp0s9 proto kernel scope link src 10.0.4.15 metric 100 
10.0.4.2 dev enp0s9 proto dhcp scope link src 10.0.4.15 metric 100 
10.0.10.0/24 dev enp0s3 proto kernel scope link src 10.0.10.1 
10.0.20.0/24 dev enp0s8 proto kernel scope link src 10.0.20.1 
192.168.0.1 via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100 
===== sysctl net.ipv4.ip_forward =====
net.ipv4.ip_forward = 1
===== cat /etc/dhcp/dhcpd.conf =====
default-lease-time 600;
max-lease-time 7200;
authoritative;
subnet 10.0.10.0 netmask 255.255.255.0 {
  range 10.0.10.100 10.0.10.150;
  option routers 10.0.10.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 10.0.10.1;
}
===== systemctl status isc-dhcp-server --no-pager =====
● isc-dhcp-server.service - ISC DHCP IPv4 server
     Loaded: loaded (/usr/lib/systemd/system/isc-dhcp-server.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-19 23:33:16 UTC; 1min 51s ago
       Docs: man:dhcpd(8)
   Main PID: 767 (dhcpd)
      Tasks: 1 (limit: 1050)
     Memory: 4.8M (peak: 5.0M)
        CPU: 42ms
     CGroup: /system.slice/isc-dhcp-server.service
             └─767 dhcpd -user dhcpd -group dhcpd -f -4 -pf /run/dhcp-server/dhcpd.pid -cf /etc/dhcp/dhcpd.conf enp0s3

Dec 19 23:33:20 router sh[767]: Listening on LPF/enp0s3/08:00:27:29:3c:77/10.0.10.0/24
Dec 19 23:33:20 router sh[767]: Sending on   LPF/enp0s3/08:00:27:29:3c:77/10.0.10.0/24
Dec 19 23:33:20 router sh[767]: Sending on   Socket/fallback/fallback-net
Dec 19 23:33:20 router dhcpd[767]: Sending on   LPF/enp0s3/08:00:27:29:3c:77/10.0.10.0/24
Dec 19 23:33:20 router dhcpd[767]: Sending on   Socket/fallback/fallback-net
Dec 19 23:33:20 router dhcpd[767]: Server starting service.
Dec 19 23:33:23 router dhcpd[767]: DHCPDISCOVER from 08:00:27:4b:61:ae via enp0s3
Dec 19 23:33:24 router dhcpd[767]: DHCPOFFER on 10.0.10.100 to 08:00:27:4b:61:ae (client-dhcp) via enp0s3
Dec 19 23:33:24 router dhcpd[767]: DHCPREQUEST for 10.0.10.100 (10.0.10.1) from 08:00:27:4b:61:ae (client-dhcp) via enp0s3
Dec 19 23:33:24 router dhcpd[767]: DHCPACK on 10.0.10.100 to 08:00:27:4b:61:ae (client-dhcp) via enp0s3
===== ss -lunp =====
State  Recv-Q Send-Q    Local Address:Port Peer Address:PortProcess                                   
UNCONN 0      0            127.0.0.54:53        0.0.0.0:*    users:(("systemd-resolve",pid=581,fd=16))
UNCONN 0      0         127.0.0.53%lo:53        0.0.0.0:*    users:(("systemd-resolve",pid=581,fd=14))
UNCONN 0      0               0.0.0.0:67        0.0.0.0:*    users:(("dhcpd",pid=767,fd=7))           
UNCONN 0      0      10.0.4.15%enp0s9:68        0.0.0.0:*    users:(("systemd-network",pid=708,fd=24))
===== dhcp-lease-list =====
Reading leases from /var/lib/dhcp/dhcpd.leases
Processing: 33% complete
MAC                IP              hostname       valid until         manufacturer        
===============================================================================================
08:00:27:4b:61:ae  10.0.10.100     client-dhcp    2026-12-19 23:43:24 -NA-                
===== cat /var/lib/dhcp/dhcpd.leases =====
# The format of this file is documented in the dhcpd.leases(5) manual page.
# This lease file was written by isc-dhcp-4.4.3-P1

# authoring-byte-order entry is generated, DO NOT DELETE
authoring-byte-order little-endian;

lease 10.0.10.100 {
  starts 4 2026/12/17 18:44:39;
  ends 4 2026/12/17 18:54:39;
  tstp 4 2026/12/17 18:54:39;
  cltt 4 2026/12/17 18:44:39;
  binding state free;
  hardware ethernet 08:00:27:4b:61:ae;
  uid "\377\3424?>\000\002\000\000\253\021\244\3418\007\310B\023\015";
}
lease 10.0.10.101 {
  starts 4 2026/12/17 18:45:31;
  ends 4 2026/12/17 18:55:31;
  tstp 4 2026/12/17 18:55:31;
  cltt 4 2026/12/17 18:45:31;
  binding state free;
  hardware ethernet 08:00:27:4b:61:ae;
}
server-duid "\000\001\000\0012\266\347\316\010\000')<w";

lease 10.0.10.100 {
  starts 6 2026/12/19 23:33:24;
  ends 6 2026/12/19 23:43:24;
  cltt 6 2026/12/19 23:33:24;
  binding state active;
  next binding state free;
  rewind binding state free;
  hardware ethernet 08:00:27:4b:61:ae;
  uid "\377\3424?>\000\002\000\000\253\021\244\3418\007\310B\023\015";
  client-hostname "client-dhcp";
}

STDERR:
bash: line 1: 1234: command not found
```

#### tcpdump -i enp0s3 -n port 67 or port 68
![tcpdump dhcp](screenshots/router-tcpdump-dhcp.png)

```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp0s3, link-type EN10MB (Ethernet), snapshot length 262144 bytes
23:35:57.274519 IP 10.0.10.101.68 > 10.0.10.1.67: BOOTP/DHCP, Request from 08:00:27:4b:61:ae, length 300
23:35:57.392120 IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from 08:00:27:4b:61:ae, length 300
23:35:57.392348 IP 10.0.10.1.67 > 10.0.10.101.68: BOOTP/DHCP, Reply, length 300
23:35:57.393307 IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from 08:00:27:4b:61:ae, length 300
23:35:57.397631 IP 10.0.10.1.67 > 10.0.10.101.68: BOOTP/DHCP, Reply, length 300

5 packets captured
5 packets received by filter
0 packets dropped by kernel

STDERR:
bash: line 1: 1234: command not found
```

#### tcpdump -i enp0s8 -n icmp -c 6
![tcpdump icmp](screenshots/router-tcpdump-icmp.png)

```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp0s8, link-type EN10MB (Ethernet), snapshot length 262144 bytes
23:36:22.704145 IP 10.0.20.10 > 10.0.10.101: ICMP echo request, id 1326, seq 1, length 64
23:36:22.705172 IP 10.0.10.101 > 10.0.20.10: ICMP echo reply, id 1326, seq 1, length 64
23:36:23.704666 IP 10.0.20.10 > 10.0.10.101: ICMP echo request, id 1326, seq 2, length 64
23:36:23.705391 IP 10.0.10.101 > 10.0.20.10: ICMP echo reply, id 1326, seq 2, length 64
23:36:24.706175 IP 10.0.20.10 > 10.0.10.101: ICMP echo request, id 1326, seq 3, length 64
23:36:24.706681 IP 10.0.10.101 > 10.0.20.10: ICMP echo reply, id 1326, seq 3, length 64
6 packets captured
6 packets received by filter
0 packets dropped by kernel

STDERR:
bash: line 1: 1234: command not found
```

### client-dhcp
![client-dhcp commands](screenshots/client-dhcp-commands.png)

```text
===== ip a show enp0s3 =====
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:4b:61:ae brd ff:ff:ff:ff:ff:ff
    inet 10.0.10.100/24 metric 100 brd 10.0.10.255 scope global dynamic enp0s3
       valid_lft 505sec preferred_lft 505sec
    inet6 fe80::a00:27ff:fe4b:61ae/64 scope link 
       valid_lft forever preferred_lft forever
===== ip r =====
default via 10.0.3.2 dev enp0s8 proto dhcp src 10.0.3.15 metric 100 
default via 10.0.10.1 dev enp0s3 proto dhcp src 10.0.10.100 metric 100 
10.0.3.0/24 dev enp0s8 proto kernel scope link src 10.0.3.15 metric 100 
10.0.3.2 dev enp0s8 proto dhcp scope link src 10.0.3.15 metric 100 
10.0.10.0/24 dev enp0s3 proto kernel scope link src 10.0.10.100 metric 100 
10.0.10.1 dev enp0s3 proto dhcp scope link src 10.0.10.100 metric 100 
192.168.0.1 via 10.0.3.2 dev enp0s8 proto dhcp src 10.0.3.15 metric 100 
===== cat /var/lib/dhcp/dhclient.leases =====
lease {
  interface "enp0s3";
  fixed-address 10.0.10.101;
  option subnet-mask 255.255.255.0;
  option routers 10.0.10.1;
  option dhcp-lease-time 600;
  option dhcp-message-type 5;
  option domain-name-servers 10.0.10.1;
  option dhcp-server-identifier 10.0.10.1;
  renew 4 2026/12/17 18:40:54;
  rebind 4 2026/12/17 18:44:53;
  expire 4 2026/12/17 18:46:08;
}
lease {
  interface "enp0s3";
  fixed-address 10.0.10.101;
  option subnet-mask 255.255.255.0;
  option routers 10.0.10.1;
  option dhcp-lease-time 600;
  option dhcp-message-type 5;
  option domain-name-servers 10.0.10.1;
  option dhcp-server-identifier 10.0.10.1;
  renew 4 2026/12/17 18:45:31;
  rebind 4 2026/12/17 18:49:40;
  expire 4 2026/12/17 18:50:55;
}
lease {
  interface "enp0s3";
  fixed-address 10.0.10.101;
  option subnet-mask 255.255.255.0;
  option routers 10.0.10.1;
  option dhcp-lease-time 600;
  option dhcp-message-type 5;
  option domain-name-servers 10.0.10.1;
  option dhcp-server-identifier 10.0.10.1;
  renew 4 2026/12/17 18:49:25;
  rebind 4 2026/12/17 18:54:16;
  expire 4 2026/12/17 18:55:31;
}
===== dhclient -v enp0s3 =====

Listening on LPF/enp0s3/08:00:27:4b:61:ae
Sending on   LPF/enp0s3/08:00:27:4b:61:ae
Sending on   Socket/fallback
xid: warning: no netdev with useable HWADDR found for seed's uniqueness enforcement
xid: rand init seed (0x6b5815af) built using gethostid
DHCPDISCOVER on enp0s3 to 255.255.255.255 port 67 interval 3 (xid=0xe3239c60)
DHCPOFFER of 10.0.10.101 from 10.0.10.1
DHCPREQUEST for 10.0.10.101 on enp0s3 to 255.255.255.255 port 67 (xid=0x609c23e3)
DHCPACK of 10.0.10.101 from 10.0.10.1 (xid=0xe3239c60)
Setting LLMNR support level "yes" for "2", but the global support level is "no".
bound to 10.0.10.101 -- renewal in 289 seconds.
===== ping -c 3 10.0.10.1 =====
PING 10.0.10.1 (10.0.10.1) 56(84) bytes of data.
64 bytes from 10.0.10.1: icmp_seq=1 ttl=64 time=1.08 ms
64 bytes from 10.0.10.1: icmp_seq=2 ttl=64 time=0.984 ms
64 bytes from 10.0.10.1: icmp_seq=3 ttl=64 time=0.883 ms

--- 10.0.10.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
rtt min/avg/max/mdev = 0.883/0.983/1.082/0.081 ms
===== ping -c 3 10.0.20.10 =====
PING 10.0.20.10 (10.0.20.10) 56(84) bytes of data.
64 bytes from 10.0.20.10: icmp_seq=1 ttl=63 time=1.43 ms
64 bytes from 10.0.20.10: icmp_seq=2 ttl=63 time=1.18 ms
64 bytes from 10.0.20.10: icmp_seq=3 ttl=63 time=1.91 ms

--- 10.0.20.10 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 1.180/1.505/1.908/0.302 ms

STDERR:
bash: line 1: 1234: command not found
```

### client-static
![client-static commands](screenshots/client-static-commands.png)

```text
===== ip a show enp0s3 =====
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:11:c5:de brd ff:ff:ff:ff:ff:ff
    inet 10.0.20.10/24 brd 10.0.20.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe11:c5de/64 scope link 
       valid_lft forever preferred_lft forever
===== ip r =====
default via 10.0.20.1 dev enp0s3 proto static 
default via 10.0.3.2 dev enp0s8 proto dhcp src 10.0.3.15 metric 100 
10.0.3.0/24 dev enp0s8 proto kernel scope link src 10.0.3.15 metric 100 
10.0.3.2 dev enp0s8 proto dhcp scope link src 10.0.3.15 metric 100 
10.0.20.0/24 dev enp0s3 proto kernel scope link src 10.0.20.10 
192.168.0.1 via 10.0.3.2 dev enp0s8 proto dhcp src 10.0.3.15 metric 100 
===== ping -c 3 10.0.20.1 =====
PING 10.0.20.1 (10.0.20.1) 56(84) bytes of data.
64 bytes from 10.0.20.1: icmp_seq=1 ttl=64 time=0.552 ms
64 bytes from 10.0.20.1: icmp_seq=2 ttl=64 time=2.50 ms
64 bytes from 10.0.20.1: icmp_seq=3 ttl=64 time=0.547 ms

--- 10.0.20.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2009ms
rtt min/avg/max/mdev = 0.547/1.199/2.500/0.919 ms
===== ping -c 3 10.0.10.101 =====
PING 10.0.10.101 (10.0.10.101) 56(84) bytes of data.
64 bytes from 10.0.10.101: icmp_seq=1 ttl=63 time=2067 ms
64 bytes from 10.0.10.101: icmp_seq=2 ttl=63 time=1026 ms
64 bytes from 10.0.10.101: icmp_seq=3 ttl=63 time=3.65 ms

--- 10.0.10.101 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2065ms
rtt min/avg/max/mdev = 3.646/1032.443/2067.422/842.544 ms, pipe 3

STDERR:
bash: line 1: 1234: command not found
```

## 3. Результат

- [x] `client-dhcp` получил адрес из диапазона `10.0.10.100–150` по DHCP (`10.0.10.101`, lease от `10.0.10.1`).
- [x] `client-static` имеет адрес `10.0.20.10/24`, шлюз `10.0.20.1`.
- [x] `client-dhcp` пингует `10.0.10.1` и `10.0.20.10`.
- [x] `client-static` пингует `10.0.20.1` и `10.0.10.101`.
- [x] Пинги между клиентами проходят через роутер (`ip_forward=1`, ttl=63, ICMP виден на enp0s8 роутера).

## 4. Примечание

ВМ развёрнуты на `D:\KT6` (VirtualBox 7.2.24, Ubuntu 24.04 cloud image + cloud-init). Настроены Internal Network `net-dhcp`/`net-static`, адреса `10.0.10.1/24` и `10.0.20.1/24`, `ip_forward=1`, `isc-dhcp-server` (10.0.10.100–150, router 10.0.10.1). Доп. NAT-адаптер использован только для управления/установки пакетов.
