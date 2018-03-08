### prerequisites:
 centos 7.3

### 执行命令
```
# install bind
yum install -y bind bind-chroot bind-utils
# 修改配置文件
    #按下面的文件


# 日志
mkdir -p /var/named/chroot/var/log/named/
mkdir -p /var/log/named/
ln -sf /var/named/chroot/var/log/named/default.log /var/log/named/default.log
ln -sf /var/named/chroot/var/log/named/query.log /var/log/named/query.log
ln -sf /var/named/chroot/var/log/named/lamer.log /var/log/named/lamer.log
ln -sf /var/named/chroot/var/log/named/security.log /var/log/named/security.log
chown -R named:named /var/named/chroot/var/log/named/
chmod 755  /var/named/chroot/var/log/named/*.log

#重启服务
systemctl restart named-chroot
```
### 配置文件
**/etc/named.conf**
```
// named.conf
//
// Provided by Red Hat bind package to configure the ISC BIND named(8) DNS
// server as a caching only nameserver (as a localhost DNS resolver only).
//
// See /usr/share/doc/bind*/sample/ for example named configuration files.
//
// See the BIND Administrator's Reference Manual (ARM) for details about the
// configuration located in /usr/share/doc/bind-{version}/Bv9ARM.html
 
key "rndc-key" {
        algorithm hmac-md5;
        secret "************************";
};
controls {
        inet 127.0.0.1 port 953
        allow { 127.0.0.1; } keys { "rndc-key"; };
};
 
options {
        listen-on port 53 { any; };
        listen-on-v6 port 53 { ::1; };
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
        allow-query     { any; };
        /*
         - If you are building an AUTHORITATIVE DNS server, do NOT enable recursion.
         - If you are building a RECURSIVE (caching) DNS server, you need to enable
           recursion.
         - If your recursive DNS server has a public IP address, you MUST enable access
           control to limit queries to your legitimate users. Failing to do so will
           cause your server to become part of large scale DNS amplification
           attacks. Implementing BCP38 within your network would greatly
           reduce such attack surface
        */
        recursion yes;
        dnssec-enable yes;
        dnssec-validation yes;
        /* Path to ISC DLV key */
        bindkeys-file "/etc/named.iscdlv.key";
        managed-keys-directory "/var/named/dynamic";
        pid-file "/run/named/named.pid";
        session-keyfile "/run/named/session.key";
};
/*
logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};
*/
 
logging {
        channel default_log {
                file "/var/log/named/default.log" versions 3 size 30m;
                severity debug;
        };
        channel lamer_log {
                file "/var/log/named/lamer.log" versions 3 size 30m;
                severity info;
                print-severity yes;
                print-time yes;
                print-category yes;
        };
        channel query_log {
                file "/var/log/named/query.log" versions 3 size 1200m;
                severity info;
                print-severity yes;
                print-time yes;
                print-category yes;
        };
        channel security_log {
                file "/var/log/named/security.log" versions 3 size 30m;
                severity info;
                print-severity yes;
                print-time yes;
                print-category yes;
        };
        category lame-servers { lamer_log; };
        category security{ security_log; };
        category queries { query_log; };
        category default { default_log; };
};
 
/*
zone "." IN {
        type hint;
        file "named.ca";
};
*/
include "/var/named/named.default";
zone "example.com" IN {
        type master;
        file "example.com.db";
        allow-update { 127.0.0.1; };
};
/*
zone "23.18.172.in-addr.arpa" IN {
  type master;
  file "example.com.rr.zone";
  allow-update { none; };
};
*/
#include "/etc/named.rfc1912.zones";
#include "/etc/named.root.key";
```

**/var/named/chroot/var/named/example.com.db**
```
$ORIGIN .
$TTL 86400      ; 1 day
example.com             IN SOA  ns1.example.com. wangxn.example.com. (
                                2          ; serial
                                86400      ; refresh (1 day)
                                3600       ; retry (1 hour)
                                604800     ; expire (1 week)
                                10800      ; minimum (3 hours)
                                )
                        NS      ns1.example.com.
                        MX      10 mail1.example.com.
$ORIGIN example.com.
mail1                   A       172.18.23.72
master                  A       172.18.23.69
master1                 CNAME   master
node1                   A       172.18.23.70
node2                   A       172.18.23.71
ns1                     A       172.18.23.72
$ORIGIN rd.example.com.
*                       A       172.18.23.68
```
**/var/named/chroot/var/named/example.com.rr.zone**
```
$ORIGIN 23.18.172.in-addr.arpa.
$TTL 86400
@  IN  SOA  ns1.example.com.  wangxn.example.com. (
       2001062501  ; serial
       21600       ; refresh after 6 hours
       3600        ; retry after 1 hour
       604800      ; expire after 1 week
       86400 )     ; minimum TTL of 1 day
;
@  IN  NS   ns1.example.com.
;
72  IN  PTR  ns1.example.com.
;
69  IN  PTR  master.example.com.
70  IN  PTR  node1.example.com.
71  IN  PTR  node2.example.com.
``` 

**/var/named/named.default**
```
zone "." { type hint; file "named.ca"; };
// RFC 1912
zone "localhost"        { type master; file "named.localhost"; };
zone "127.in-addr.arpa" { type master; file "named.loopback"; };
zone "255.in-addr.arpa" { type master; file "named.empty"; };
// RFC 1912-style zone for IPv6 localhost address
zone "0.ip6.arpa"       { type master; file "named.loopback"; };
// "This" Network (RFCs 1912 and 3330)
zone "0.in-addr.arpa"           { type master; file "named.empty"; };
// IANA Reserved - Unlikely to ever be assigned
zone "1.in-addr.arpa"           { type master; file "named.empty"; };
zone "2.in-addr.arpa"           { type master; file "named.empty"; };
zone "223.in-addr.arpa"         { type master; file "named.empty"; };
// Public Data Networks (RFC 3330)
zone "14.in-addr.arpa"          { type master; file "named.empty"; };
// Private Use Networks (RFC 1918)
zone "10.in-addr.arpa"          { type master; file "named.empty"; };
zone "16.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "17.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "18.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "19.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "20.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "21.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "22.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "23.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "24.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "25.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "26.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "27.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "28.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "29.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "30.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "31.172.in-addr.arpa"      { type master; file "named.empty"; };
zone "168.192.in-addr.arpa"     { type master; file "named.empty"; };
// Link-local/APIPA (RFCs 3330 and 3927)
zone "254.169.in-addr.arpa"     { type master; file "named.empty"; };
// TEST-NET for Documentation (RFC 3330)
zone "2.0.192.in-addr.arpa"     { type master; file "named.empty"; };
// Router Benchmark Testing (RFC 3330)
zone "18.198.in-addr.arpa"      { type master; file "named.empty"; };
zone "19.198.in-addr.arpa"      { type master; file "named.empty"; };
// IANA Reserved - Old Class E Space
zone "240.in-addr.arpa"         { type master; file "named.empty"; };
zone "241.in-addr.arpa"         { type master; file "named.empty"; };
zone "242.in-addr.arpa"         { type master; file "named.empty"; };
zone "243.in-addr.arpa"         { type master; file "named.empty"; };
zone "244.in-addr.arpa"         { type master; file "named.empty"; };
zone "245.in-addr.arpa"         { type master; file "named.empty"; };
zone "246.in-addr.arpa"         { type master; file "named.empty"; };
zone "247.in-addr.arpa"         { type master; file "named.empty"; };
zone "248.in-addr.arpa"         { type master; file "named.empty"; };
zone "249.in-addr.arpa"         { type master; file "named.empty"; };
zone "250.in-addr.arpa"         { type master; file "named.empty"; };
zone "251.in-addr.arpa"         { type master; file "named.empty"; };
zone "252.in-addr.arpa"         { type master; file "named.empty"; };
zone "253.in-addr.arpa"         { type master; file "named.empty"; };
zone "254.in-addr.arpa"         { type master; file "named.empty"; };
// IPv6 Unassigned Addresses (RFC 4291)
zone "1.ip6.arpa"               { type master; file "named.empty"; };
zone "3.ip6.arpa"               { type master; file "named.empty"; };
zone "4.ip6.arpa"               { type master; file "named.empty"; };
zone "5.ip6.arpa"               { type master; file "named.empty"; };
zone "6.ip6.arpa"               { type master; file "named.empty"; };
zone "7.ip6.arpa"               { type master; file "named.empty"; };
zone "8.ip6.arpa"               { type master; file "named.empty"; };
zone "9.ip6.arpa"               { type master; file "named.empty"; };
zone "a.ip6.arpa"               { type master; file "named.empty"; };
zone "b.ip6.arpa"               { type master; file "named.empty"; };
zone "c.ip6.arpa"               { type master; file "named.empty"; };
zone "d.ip6.arpa"               { type master; file "named.empty"; };
zone "e.ip6.arpa"               { type master; file "named.empty"; };
zone "0.f.ip6.arpa"             { type master; file "named.empty"; };
zone "1.f.ip6.arpa"             { type master; file "named.empty"; };
zone "2.f.ip6.arpa"             { type master; file "named.empty"; };
zone "3.f.ip6.arpa"             { type master; file "named.empty"; };
zone "4.f.ip6.arpa"             { type master; file "named.empty"; };
zone "5.f.ip6.arpa"             { type master; file "named.empty"; };
zone "6.f.ip6.arpa"             { type master; file "named.empty"; };
zone "7.f.ip6.arpa"             { type master; file "named.empty"; };
zone "8.f.ip6.arpa"             { type master; file "named.empty"; };
zone "9.f.ip6.arpa"             { type master; file "named.empty"; };
zone "a.f.ip6.arpa"             { type master; file "named.empty"; };
zone "b.f.ip6.arpa"             { type master; file "named.empty"; };
zone "0.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "1.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "2.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "3.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "4.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "5.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "6.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "7.e.f.ip6.arpa"           { type master; file "named.empty"; };
// IPv6 ULA (RFC 4193)
zone "c.f.ip6.arpa"             { type master; file "named.empty"; };
zone "d.f.ip6.arpa"             { type master; file "named.empty"; };
// IPv6 Link Local (RFC 4291)
zone "8.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "9.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "a.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "b.e.f.ip6.arpa"           { type master; file "named.empty"; };
// IPv6 Deprecated Site-Local Addresses (RFC 3879)
zone "c.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "d.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "e.e.f.ip6.arpa"           { type master; file "named.empty"; };
zone "f.e.f.ip6.arpa"           { type master; file "named.empty"; };
// IP6.INT is Deprecated (RFC 4159)
zone "ip6.int"                  { type master; file "named.empty"; };
```

```
#登录DNS服务器

  nsudpate

    #增加A记录        
    server 127.0.0.1
    update add 需要解析的域名 86400 IN A IP
    send

    #增加CNAME记录        
    server 127.0.0.1
    update add 需要解析的域名 86400 IN CNAME  完整域名
    send

    #删除A记录        
    server 127.0.0.1
    update delete 需要删除解析的域名 86400 IN A  IP
    send

    #删除CNAME记录        
    server 127.0.0.1
    update delete 需要删除解析的域名 86400 IN CNAME  完整域名
    send
```