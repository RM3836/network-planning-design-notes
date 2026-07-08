# 07 - 安全设计

## 一、安全设计原则

```
1. 纵深防御：多层安全措施
2. 最小权限：只开放必要访问
3. 默认拒绝：未明确允许即拒绝
4. 分权制衡：管理权限分离
5. 审计追踪：日志记录一切
```

## 二、ACL 访问控制列表

### 2.1 ACL 类型

| 类型 | 编号范围 | 匹配依据 | 适用场景 |
|------|---------|---------|---------|
| 基本ACL | 2000-2999 | 源IP | 简单过滤 |
| 高级ACL | 3000-3999 | 五元组 | 精确控制 |
| 二层ACL | 4000-4999 | MAC/VLAN | 二层过滤 |

### 2.2 基本 ACL 配置

```bash
# 创建ACL
acl 2000
 rule 5 permit source 192.168.10.0 0.0.0.255
 rule 10 permit source 192.168.20.0 0.0.0.255
 rule 100 deny source any
 quit

# 应用到接口
interface GigabitEthernet0/0/1
 traffic-filter outbound acl 2000
 quit
```

### 2.3 高级 ACL 配置

```bash
# 禁止财务部访问外网
acl 3000
 rule 5 deny ip source 192.168.20.0 0.0.0.255 destination any
 rule 10 permit ip source any destination any
 quit

# 禁止访问特定端口
acl 3001
 rule 5 deny tcp source 192.168.40.0 0.0.0.255 destination any destination-port eq 22
 rule 10 deny tcp source 192.168.40.0 0.0.0.255 destination any destination-port eq 3389
 rule 100 permit ip source any destination any
 quit

# 应用
interface Vlanif40
 traffic-filter inbound acl 3001
 quit
```

### 2.4 ACL 命名方式

```bash
acl number 3000 name Finance-Restrict
 rule 5 deny ip source 192.168.20.0 0.0.0.255 destination any
 rule 100 permit ip source any destination any
 quit
```

## 三、防火墙区域设计

### 3.1 安全区域划分

```
┌──────────────────────────────────────────────┐
│                  Trust (85)                   │
│         内网：核心交换 ←→ 服务器区           │
├──────────────────────────────────────────────┤
│                  DMZ (50)                     │
│         Web服务器 ←→ 邮件服务器              │
├──────────────────────────────────────────────┤
│                  Untrust (5)                  │
│         互联网 ←→ 访客区                      │
└──────────────────────────────────────────────┘
```

### 3.2 华为防火墙配置

```bash
# 创建安全区域
firewall zone trust
 set priority 85
 add interface GigabitEthernet0/0/1
 quit

firewall zone dmz
 set priority 50
 add interface GigabitEthernet0/0/2
 quit

firewall zone untrust
 set priority 5
 add interface GigabitEthernet0/0/3
 quit

# 配置安全策略
security-policy
 rule name Trust-to-DMZ
  source-zone trust
  destination-zone dmz
  source-address 192.168.10.0 mask 255.255.255.0
  destination-address 10.0.0.0 mask 255.255.255.0
  action permit
  quit
 quit
```

## 四、端口安全

### 4.1 MAC地址绑定

```bash
interface GigabitEthernet0/0/1
 port-security enable
 port-security max-mac-num 1
 port-security mac-address sticky
 quit
```

### 4.2 DHCP Snooping

```bash
# 全局开启
dhcp snooping enable

# 信任接口（连接DHCP服务器）
interface GigabitEthernet0/0/24
 dhcp snooping trusted
 quit

# 非信任接口（连接用户）
interface GigabitEthernet0/0/1
 dhcp snooping untrusted
 quit
```

### 4.3 ARP 防护

```bash
# 动态ARP检测
arp anti-attack check user-bind enable
arp anti-attack check user-bind alarm enable

# ARP限速
arp anti-attack rate-limit enable
arp anti-attack rate-limit 50
```

## 五、网络设备安全

### 5.1 登录安全

```bash
# 配置SSH
stelnet server enable

# 创建SSH用户
ssh user admin
ssh user admin authentication-type password
ssh user admin service-type stelnet

# 限制登录源IP
acl 2999
 rule 5 permit source 192.168.100.0 0.0.0.255
 rule 100 deny source any
 quit

user-interface vty 0 4
 acl 2999 inbound
 authentication-mode aaa
 protocol inbound ssh
 quit
```

### 5.2 SNMP 安全

```bash
# 配置SNMPv3
snmp-agent sys-info version v3
snmp-agent group v3 admin-group privacy
snmp-agent usm-user v3 admin admin-group
snmp-agent usm-user v3 admin authentication-mode sha cipher Password123
snmp-agent usm-user v3 admin privacy-mode aes256 cipher Password123
```

### 5.3 日志审计

```bash
# 开启信息中心
info-center enable

# 配置日志服务器
info-center loghost 192.168.100.10 facility local7

# 配置日志级别
info-center source default channel loghost log level informational
```

## 六、IDS/IPS 入侵检测

### 6.1 部署模式

```
串联模式（IPS）：实时阻断
旁路模式（IDS）：仅检测告警

         ┌─────────┐
外网 ────┤ 交换机  ├──── 内网
         └────┬────┘
              │ 镜像流量
         ┌────┴────┐
         │   IDS   │
         └─────────┘
```

### 6.2 华为 IPS 配置

```bash
# 开启入侵检测
ips enable

# 配置签名
ips signature-set name Default
 severity high medium
 quit

# 应用到区域
security-policy
 rule name IPS-Rule
  ips signature-set Default
  action deny
  quit
 quit
```

## 七、VPN 安全接入

### 7.1 IPSec VPN

```bash
# 配置IKE提议
ike proposal 1
 encryption-algorithm aes-256
 dh group14
 authentication-algorithm sha2-256
 quit

# 配置IPSec策略
ipsec policy MAP-V1 10 isakmp
 security acl 3000
 ike-peer PEER-1
 proposal 1
 quit

# 应用到接口
interface GigabitEthernet0/0/1
 ipsec policy MAP-V1
 quit
```

## 八、安全设计检查清单

```
□ ACL是否按最小权限原则配置
□ 是否启用端口安全
□ 是否配置DHCP Snooping
□ 是否开启ARP防护
□ 管理接口是否限制访问
□ 是否配置日志审计
□ 是否启用入侵检测
□ 是否配置VPN加密
□ 默认密码是否修改
□ 是否关闭不必要服务
```

---

*实战建议：安全是分层的，不要依赖单一措施*