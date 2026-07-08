# 10 - 网络冗余设计

## 一、冗余设计原则

```
1. 消除单点故障：关键设备/链路必须备份
2. 快速切换：故障切换时间<1秒
3. 负载分担：充分利用备份资源
4. 简单可靠：避免过度复杂
5. 可测试：定期演练故障切换
```

## 二、设备冗余

### 2.1 核心层冗余

```
方案1：双机堆叠（推荐）
┌─────────┐  ┌─────────┐
│ 核心1   │  │ 核心2   │
│ (Master) │──│(Standby)│
└─────────┘  └─────────┘
  逻辑上一台设备，自动切换

方案2：双机热备（VRRP）
┌─────────┐  ┌─────────┐
│ 核心1   │  │ 核心2   │
│ (Master) │  │(Backup) │
└─────────┘  └─────────┘
  VRRP虚拟IP，手动/自动切换
```

### 2.2 汇聚层冗余

```
双归属上联：
           ┌─────────┐
           │ 核心1   │
           └────┬────┘
                │
    ┌───────────┴───────────┐
    │                       │
┌───┴───┐             ┌────┴───┐
│汇聚1  │             │ 汇聚2  │
└───────┘             └────────┘
```

## 三、链路冗余

### 3.1 链路聚合（Eth-Trunk）

```bash
# 手工模式
interface Eth-Trunk1
 quit
interface GigabitEthernet0/0/1
 eth-trunk 1
interface GigabitEthernet0/0/2
 eth-trunk 1

# LACP模式（推荐）
interface Eth-Trunk1
 mode lacp-static
 max active-linknumber 2
 quit
interface GigabitEthernet0/0/1
 eth-trunk 1
interface GigabitEthernet0/0/2
 eth-trunk 1
interface GigabitEthernet0/0/3
 eth-trunk 1  # 备用链路
```

### 3.2 双链路上联

```
       ┌─────────┐
       │  核心   │
       └────┬────┘
            │
   ┌────────┴────────┐
   │                 │
┌──┴──┐          ┌───┴─┐
│链路1│          │链路2│
└──┬──┘          └──┬──┘
   │                │
   └────────┬───────┘
        ┌───┴───┐
        │ 汇聚  │
        └───────┘
```

## 四、网关冗余

### 4.1 VRRP 配置

```bash
# 核心交换机1（Master）
interface Vlanif10
 vrrp vrid 1 virtual-ip 192.168.10.1
 vrrp vrid 1 priority 120
 vrrp vrid 1 preempt-mode timer delay 30
 quit

# 核心交换机2（Backup）
interface Vlanif10
 vrrp vrid 1 virtual-ip 192.168.10.1
 vrrp vrid 1 priority 100
 quit
```

### 4.2 VRRP 负载均衡

```bash
# VLAN10走核心1，VLAN20走核心2

# 核心交换机1
interface Vlanif10
 vrrp vrid 1 virtual-ip 192.168.10.1
 vrrp vrid 1 priority 120
interface Vlanif20
 vrrp vrid 2 virtual-ip 192.168.20.1
 vrrp vrid 2 priority 100

# 核心交换机2
interface Vlanif10
 vrrp vrid 1 virtual-ip 192.168.10.1
 vrrp vrid 1 priority 100
interface Vlanif20
 vrrp vrid 2 virtual-ip 192.168.20.1
 vrrp vrid 2 priority 120
```

## 五、路由冗余

### 5.1 浮动静态路由

```bash
# 主路由
ip route-static 0.0.0.0 0.0.0.0 10.0.0.1 preference 60

# 备份路由
ip route-static 0.0.0.0 0.0.0.0 10.0.1.1 preference 100
```

### 5.2 OSPF 等价路由

```bash
# OSPF自动实现等价负载均衡
ospf 1
 area 0.0.0.0
  network 10.0.0.0 0.0.0.3
  network 10.0.0.4 0.0.0.3
  quit
 quit

# 查看等价路由
display ip routing-table 0.0.0.0
```

## 六、出口冗余

### 6.1 双ISP接入

```
       ┌─────────┐    ┌─────────┐
       │  ISP1   │    │  ISP2   │
       └────┬────┘    └────┬────┘
            │              │
    ┌───────┴──────┐ ┌────┴───────┐
    │  出口路由1   │ │  出口路由2  │
    └───────┬──────┘ └────┬───────┘
            │              │
            └──────┬───────┘
               ┌───┴───┐
               │ 核心  │
               └───────┘
```

### 6.2 策略路由

```bash
# 定义ACL
acl 3000
 rule 5 permit ip source 192.168.10.0 0.0.0.255
 quit

acl 3001
 rule 5 permit ip source 192.168.20.0 0.0.0.255
 quit

# 策略路由
policy-based-route PBR permit node 10
 if-match acl 3000
 apply ip-address next-hop 10.0.0.1
 quit

policy-based-route PBR permit node 20
 if-match acl 3001
 apply ip-address next-hop 10.0.1.1
 quit

# 应用到接口
interface Vlanif1
 ip policy-based-route PBR
 quit
```

## 七、N+1 冗余设计

```
设备比例：
- 核心层：N+1（2台核心+1台备用）
- 汇聚层：N+1（每区域2台+1台备用）
- 接入层：N+0（不冗余，靠快速更换）

链路比例：
- 核心-汇聚：2条（主+备）
- 汇聚-接入：1条（成本考虑）
- 出口链路：2条（双ISP）
```

## 八、冗余测试

### 8.1 测试场景

| 测试项 | 操作 | 预期结果 |
|--------|------|---------|
| 核心设备故障 | 关闭主核心 | 备用核心接管，<1秒 |
| 链路故障 | 拔掉主链路 | 备用链路接管，<2秒 |
| 网关故障 | 关闭VRRP主设备 | 备用网关接管，<3秒 |
| 出口故障 | 断开ISP1 | 流量切换到ISP2 |

### 8.2 测试命令

```bash
# 持续ping测试
ping -c 1000 -i 0.1 192.168.10.1

# 查看VRRP状态变化
display vrrp interface Vlanif10

# 查看路由表变化
display ip routing-table

# 查看STP状态变化
display stp brief
```

---

*实战建议：冗余设计要平衡成本和可靠性，关键业务必须冗余*