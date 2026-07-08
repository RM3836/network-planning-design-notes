# 05 - 路由协议配置

## 一、路由协议对比

| 协议 | 类型 | 适用场景 | 复杂度 | 收敛速度 |
|------|------|---------|--------|---------|
| 静态路由 | 手动 | 小型网络/末梢网络 | 低 | 无收敛 |
| OSPF | 链路状态 | 中大型企业网 | 中 | 快 |
| IS-IS | 链路状态 | 大型ISP/骨干网 | 高 | 快 |
| BGP | 路径向量 | 互联网/多ISP | 高 | 慢 |
| RIP | 距离向量 | 小型网络（已淘汰） | 低 | 慢 |

## 二、静态路由

### 2.1 基本配置

```bash
# 配置静态路由
ip route-static 目的网络 子网掩码 下一跳地址

# 示例
ip route-static 192.168.20.0 255.255.255.0 10.0.0.2
ip route-static 192.168.30.0 255.255.255.0 10.0.0.6

# 默认路由
ip route-static 0.0.0.0 0.0.0.0 10.0.0.1

# 浮动路由（备份）
ip route-static 192.168.20.0 255.255.255.0 10.0.0.2 preference 60
ip route-static 192.168.20.0 255.255.255.0 10.0.0.6 preference 100
```

### 2.2 查看路由

```bash
display ip routing-table
display ip routing-table protocol static
```

## 三、OSPF 配置

### 3.1 OSPF 基础

```
Router ID：唯一标识，通常用Loopback接口IP
Area：区域，骨干区域必须是 Area 0
Cost：开销，基于带宽计算

Cost = 参考带宽 / 接口带宽
默认参考带宽 = 100Mbps
GE接口 Cost = 100M / 1000M = 1（实际取1）
```

### 3.2 单区域 OSPF

```bash
# 启动OSPF进程
ospf 1 router-id 1.1.1.1

# 进入骨干区域
area 0.0.0.0

# 宣告网络（反掩码）
network 192.168.10.0 0.0.0.255
network 192.168.20.0 0.0.0.255
network 10.0.0.0 0.0.0.3

# 退出
quit
quit
```

### 3.3 多区域 OSPF

```
        ┌─────────────────┐
        │    Area 0       │
        │   (骨干区域)     │
        │  ABR1      ABR2 │
        └───┬─────────┬───┘
            │         │
    ┌───────┴───┐ ┌───┴───────┐
    │  Area 1   │ │  Area 2   │
    │ (办公区)  │ │ (服务器区) │
    └───────────┘ └───────────┘
```

```bash
# ABR 配置（区域边界路由器）
ospf 1 router-id 1.1.1.1
 area 0.0.0.0
  network 10.0.0.0 0.0.0.3
 area 0.0.0.1
  network 192.168.10.0 0.0.0.255
  network 192.168.20.0 0.0.0.255
```

### 3.4 OSPF 特殊区域

```bash
# Stub区域（不接收外部路由）
ospf 1
 area 0.0.0.1
  stub

# Totally Stub区域（只接收默认路由）
ospf 1
 area 0.0.0.1
  stub no-summary

# NSSA区域（可有ASBR）
ospf 1
 area 0.0.0.1
  nssa
```

### 3.5 OSPF 查看命令

```bash
# 查看OSPF邻居
display ospf peer brief

# 查看OSPF路由
display ospf routing

# 查看OSPF接口
display ospf interface

# 查看OSPF LSDB
display ospf lsdb

# 查看OSPF配置
display current-configuration | section ospf
```

### 3.6 OSPF 认证

```bash
# 接口认证（推荐）
interface GigabitEthernet0/0/1
 ospf authentication-mode md5 1 cipher Password123

# 区域认证
ospf 1
 area 0.0.0.0
  authentication-mode md5 1 cipher Password123
```

## 四、BGP 配置

### 4.1 BGP 基础

```
AS（自治系统）：一个管理域
IBGP：同一AS内部的BGP
EBGP：不同AS之间的BGP

AS号范围：
- 公有AS：1 - 64511
- 私有AS：64512 - 65535
```

### 4.2 基本配置

```bash
# 启动BGP进程
bgp 65001

# 配置Router ID
router-id 1.1.1.1

# 指定邻居（IBGP）
peer 10.0.0.2 as-number 65001
peer 10.0.0.2 connect-interface LoopBack0

# 指定邻居（EBGP）
peer 203.0.113.1 as-number 65000

# 宣告网络
network 192.168.10.0 255.255.255.0

# 查看BGP邻居
display bgp peer

# 查看BGP路由表
display bgp routing-table
```

## 五、路由重分发

### 5.1 OSPF 重分发静态路由

```bash
ospf 1
 import-route static
 import-route direct
```

### 5.2 OSPF 重分发到 BGP

```bash
bgp 65001
 import-route ospf 1
```

### 5.3 控制重分发路由

```bash
# 使用Route-Policy
route-policy OSPF2BGP permit node 10
 if-match ip-prefix ALLOWED
 apply cost 100

bgp 65001
 import-route ospf 1 route-policy OSPF2BGP
```

## 六、路由汇总

### 6.1 OSPF 区域间汇总

```bash
# 在ABR上汇总
ospf 1
 area 0.0.0.1
  abr-summary 192.168.0.0 255.255.0.0
```

### 6.2 BGP 路由汇总

```bash
bgp 65001
 aggregate 192.168.0.0 255.255.0.0 detail-suppressed
```

## 七、路由策略

### 7.1 使用 Route-Policy

```bash
# 创建Route-Policy
route-policy PREFER permit node 10
 if-match ip-prefix PREFIX1
 apply local-preference 200

route-policy PREFER permit node 20
 if-match ip-prefix PREFIX2
 apply local-preference 100

# 应用到BGP邻居
bgp 65001
 peer 10.0.0.2 route-policy PREFER import
```

### 7.2 使用 IP-Prefix

```bash
# 创建IP前缀列表
ip ip-prefix PREFIX1 index 10 permit 192.168.10.0 24 greater-equal 24 less-equal 32
ip ip-prefix PREFIX1 index 20 permit 192.168.20.0 24

# 拒绝其他
ip ip-prefix PREFIX1 index 1000 deny 0.0.0.0 0 less-equal 32
```

## 八、常见问题

| 问题 | 排查步骤 |
|------|---------|
| OSPF邻居起不来 | 1.检查Router ID冲突 2.检查Area ID 3.检查Hello/Dead时间 4.检查认证 |
| 路由表缺少路由 | 1.检查network宣告 2.检查反掩码 3.检查接口状态 |
| 路由振荡 | 1.检查链路质量 2.检查CPU利用率 3.检查OSPF定时器 |

---

*实战建议：先配OSPF单区域，测试通后再扩展多区域*