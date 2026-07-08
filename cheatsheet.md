# 华为设备命令速查表

## 一、基础命令

```bash
# 进入系统视图
system-view

# 退出到用户视图
return  或  Ctrl+Z

# 退出一层
quit

# 查看当前配置
display current-configuration

# 保存配置
save

# 查看版本
display version

# 查看设备信息
display device

# 查看接口状态
display interface brief

# 查看路由表
display ip routing-table

# 查看ARP表
display arp

# 查看MAC地址表
display mac-address
```

## 二、VLAN 命令

```bash
# 创建VLAN
vlan batch 10 20 30
vlan 10
 name Office

# Access端口
interface GigabitEthernet0/0/1
 port link-type access
 port default vlan 10

# Trunk端口
interface GigabitEthernet0/0/24
 port link-type trunk
 port trunk allow-pass vlan 10 20 30
 port trunk pvid vlan 999

# 查看VLAN
display vlan
display port vlan
```

## 三、STP 命令

```bash
# 设置STP模式
stp mode rstp

# 设置根桥
stp root primary
stp priority 0

# 启用STP
stp enable

# 查看STP状态
display stp brief

# 端口保护
interface GigabitEthernet0/0/1
 stp edged-port enable
 stp bpdu-protection
```

## 四、链路聚合命令

```bash
# 创建Eth-Trunk
interface Eth-Trunk1
 mode lacp-static
 quit

# 添加成员接口
interface GigabitEthernet0/0/1
 eth-trunk 1

# 查看Eth-Trunk
display eth-trunk 1
display lacp neighbor
```

## 五、VRRP 命令

```bash
# 配置VRRP
interface Vlanif10
 vrrp vrid 1 virtual-ip 192.168.10.1
 vrrp vrid 1 priority 120
 vrrp vrid 1 preempt-mode timer delay 30

# 查看VRRP
display vrrp
display vrrp interface Vlanif10
```

## 六、路由命令

```bash
# 静态路由
ip route-static 192.168.20.0 255.255.255.0 10.0.0.2
ip route-static 0.0.0.0 0.0.0.0 10.0.0.1

# OSPF
ospf 1 router-id 1.1.1.1
 area 0.0.0.0
  network 192.168.10.0 0.0.0.255
  network 10.0.0.0 0.0.0.3

# 查看OSPF
display ospf peer brief
display ospf routing
display ospf interface
```

## 七、ACL 命令

```bash
# 基本ACL
acl 2000
 rule 5 permit source 192.168.10.0 0.0.0.255
 rule 100 deny source any
 quit

# 高级ACL
acl 3000
 rule 5 deny tcp source 192.168.40.0 0.0.0.255 destination any destination-port eq 22
 rule 100 permit ip source any destination any
 quit

# 应用ACL
interface GigabitEthernet0/0/1
 traffic-filter outbound acl 2000

# 查看ACL
display acl 2000
```

## 八、安全命令

```bash
# 端口安全
interface GigabitEthernet0/0/1
 port-security enable
 port-security max-mac-num 2
 port-security protect-action restrict

# DHCP Snooping
dhcp snooping enable
interface GigabitEthernet0/0/24
 dhcp snooping trusted

# ARP防护
arp anti-attack check user-bind enable
```

## 九、管理命令

```bash
# 配置管理IP
interface Vlanif100
 ip address 192.168.100.1 255.255.255.0

# 配置SSH
stelnet server enable
ssh user admin
ssh user admin authentication-type password
ssh user admin service-type stelnet

# 配置SNMP
snmp-agent sys-info version v3

# 配置NTP
ntp-service unicast-server 192.168.100.10
```

## 十、排错命令

```bash
# Ping测试
ping 192.168.10.1
ping -c 100 -s 1000 192.168.10.1

# Tracert
tracert 192.168.10.1

# 查看接口统计
display interface GigabitEthernet0/0/1

# 查看日志
display logbuffer

# 查看CPU/内存
display cpu-usage
display memory
```

## 十一、无线命令

```bash
# 查看AP状态
display ap all

# 查看射频信息
display radio all

# 查看用户信息
display station all

# 查看SSID信息
display vap all
```

---

*打印此表，配置时随时查阅*