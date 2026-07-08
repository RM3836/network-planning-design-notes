# 06 - 交换技术

## 一、STP 生成树协议

### 1.1 STP 模式对比

| 模式 | 标准 | 收敛时间 | 兼容性 | 推荐度 |
|------|------|---------|--------|--------|
| STP | 802.1D | 30-50秒 | 所有设备 | ✗ |
| RSTP | 802.1w | 1-2秒 | 大多数设备 | ✓ |
| MSTP | 802.1s | 1-2秒 | 支持多实例 | ✓✓ |

### 1.2 STP 配置

```bash
# 设置STP模式
stp mode rstp

# 设置根桥（优先级最小）
stp root primary
# 或手动设置优先级
stp priority 0

# 设置备份根桥
stp root secondary
# 或
stp priority 4096

# 启用STP
stp enable

# 查看STP状态
display stp brief
display stp
```

### 1.3 STP 端口状态

```
Disabled → Blocking → Listening → Learning → Forwarding
   ↓
  关闭      阻塞       监听       学习       转发

RSTP：
Discarding → Learning → Forwarding
   ↓
   丢弃       学习       转发
```

### 1.4 STP 保护机制

```bash
# BPDU保护（接入层端口）
interface GigabitEthernet0/0/1
 stp bpdu-protection
 stp edged-port enable

# 根保护（防止非法根桥）
interface GigabitEthernet0/0/24
 stp root-protection

# TC保护（防止TC攻击）
stp tc-protection
stp tc-protection threshold 5
```

## 二、链路聚合（Eth-Trunk）

### 2.1 链路聚合模式

| 模式 | 说明 | 协商协议 | 适用场景 |
|------|------|---------|---------|
| 手工模式 | 手动配置 | 无 | 简单场景 |
| LACP | 自动协商 | LACP | 推荐，华为默认 |

### 2.2 手工模式配置

```bash
# 创建Eth-Trunk
interface Eth-Trunk1
 description Uplink-to-Core
 quit

# 添加成员接口
interface GigabitEthernet0/0/1
 eth-trunk 1
 quit

interface GigabitEthernet0/0/2
 eth-trunk 1
 quit

# 查看Eth-Trunk
display eth-trunk 1
display interface Eth-Trunk 1
```

### 2.3 LACP 模式配置

```bash
# 创建Eth-Trunk（LACP模式）
interface Eth-Trunk1
 mode lacp-static
 max active-linknumber 2
 quit

# 添加成员接口
interface GigabitEthernet0/0/1
 eth-trunk 1
 quit

interface GigabitEthernet0/0/2
 eth-trunk 1
 quit

interface GigabitEthernet0/0/3
 eth-trunk 1
 quit

# 设置LACP优先级（决定主动端）
lacp priority 100

# 查看LACP状态
display lacp neighbor
display lacp statistics
```

### 2.4 链路聚合负载均衡

```bash
# 设置负载均衡模式
interface Eth-Trunk1
 load-balance src-dst-mac
 quit

# 可选模式：
# src-mac         源MAC
# dst-mac         目的MAC
# src-dst-mac     源+目的MAC（推荐）
# src-ip          源IP
# dst-ip          目的IP
# src-dst-ip      源+目的IP（推荐）
```

## 三、堆叠（iStack）

### 3.1 堆叠概述

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ 交换机1  │  │ 交换机2  │  │ 交换机3  │
│ (Master) │  │ (Standby)│  │ (Slave) │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │  堆叠线缆   │  堆叠线缆   │
     └─────────────┴─────────────┘
           逻辑上是一台交换机
```

### 3.2 堆叠配置

```bash
# 交换机1配置
stack slot 0 renumber 0
stack slot 0 priority 200
quit
save
reboot

# 交换机2配置
stack slot 0 renumber 1
stack slot 0 priority 100
quit
save
reboot

# 连接堆叠线缆后查看
display stack
display stack configuration
```

### 3.3 堆叠优势

```
1. 简化管理：逻辑上一台设备
2. 提高端口密度：多台设备端口汇总
3. 冗余备份：Master故障Standby接替
4. 简化拓扑：无需STP
```

## 四、VRRP 虚拟路由冗余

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

### 4.2 VRRP 状态

```
Initialize → Backup → Master
    ↓
  初始化    备份状态   主状态

优先级范围：1-254（越大越优先）
默认优先级：100
抢占延迟：防止频繁切换
```

### 4.3 VRRP 查看命令

```bash
display vrrp
display vrrp interface Vlanif10
display vrrp statistics
```

## 五、端口安全

### 5.1 端口安全配置

```bash
interface GigabitEthernet0/0/1
 # 开启端口安全
 port-security enable
 
 # 最大MAC地址数
 port-security max-mac-num 2
 
 # 保护动作
 port-security protect-action restrict
 # shutdown: 关闭端口
 # restrict: 丢弃并告警
 # protect: 静默丢弃
 
 # MAC地址学习方式
 port-security mac-address sticky
 quit
```

### 5.2 端口隔离

```bash
# 创建隔离组
port-isolate mode l2

# 接口加入隔离组
interface GigabitEthernet0/0/1
 port-isolate enable group 1
 quit

interface GigabitEthernet0/0/2
 port-isolate enable group 1
 quit

# 同组端口不能互访，但可访问上行口
```

## 六、端口镜像

### 6.1 本地镜像

```bash
# 配置观察端口
observe-port 1 interface GigabitEthernet0/0/24

# 配置镜像端口
interface GigabitEthernet0/0/1
 port-mirroring to observe-port 1 inbound
 quit
```

### 6.2 远程镜像

```bash
# 源交换机
observe-port 1 destination-ip 10.0.0.2 source-ip 10.0.0.1

interface GigabitEthernet0/0/1
 port-mirroring to observe-port 1 inbound
 quit
```

## 七、常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| STP震荡 | BPDU收发异常 | 检查链路质量 |
| Eth-Trunk不聚合 | 模式不匹配 | 统一模式配置 |
| 堆叠不成立 | 线缆/版本问题 | 检查堆叠线缆和软件版本 |
| VRRP不切换 | 心跳链路中断 | 检查VRRP通告接口 |

---

*实战建议：生产环境用RSTP+LACP+VRRP组合，兼顾性能和冗余*