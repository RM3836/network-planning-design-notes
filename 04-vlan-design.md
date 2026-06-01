# 04 - VLAN 规划

## 一、VLAN 基础

### 1.1 VLAN 作用

```
┌─────────────────────────────────────────────┐
│              物理交换机                      │
│  ┌─────────────────────────────────────┐   │
│  │ VLAN 10 (办公)                       │   │
│  │  PC1 ←→ PC2 ←→ PC3                 │   │
│  └─────────────────────────────────────┘   │
│  ┌─────────────────────────────────────┐   │
│  │ VLAN 20 (财务)                       │   │
│  │  PC4 ←→ PC5                         │   │
│  └─────────────────────────────────────┘   │
│  ┌─────────────────────────────────────┐   │
│  │ VLAN 30 (访客)                       │   │
│  │  Phone1 ←→ Phone2                   │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

### 1.2 VLAN 类型

| 类型 | 说明 | 使用场景 |
|------|------|---------|
| 静态VLAN | 基于端口划分 | 最常用，按部门/区域 |
| 动态VLAN | 基于MAC/IP划分 | 大型企业，自动识别 |
| 管理VLAN | 交换机管理地址 | VLAN 1 或专用VLAN |
| Native VLAN | Trunk口未标记VLAN | 通常用VLAN 1 |

## 二、VLAN 规划原则

```
1. 按部门/功能划分：办公、财务、研发、访客
2. 预留VLAN号：不要用尽，预留50%以上
3. 避免VLAN 1：安全考虑，管理VLAN单独设置
4. 统一命名：便于管理和排错
5. 控制范围：单个VLAN不超过500台主机
```

## 三、VLAN 规划表模板

### 3.1 按部门划分

| VLAN ID | 名称 | 用途 | 网段 | 网关 | 可用主机 |
|---------|------|------|------|------|---------|
| 1 | default | 默认VLAN（不使用） | - | - | - |
| 10 | Office | 办公区 | 192.168.10.0/24 | .1 | 254 |
| 20 | Finance | 财务部 | 192.168.20.0/24 | .1 | 254 |
| 30 | R&D | 研发部 | 192.168.30.0/24 | .1 | 254 |
| 40 | Guest | 访客网络 | 192.168.40.0/24 | .1 | 254 |
| 50 | Server | 服务器区 | 192.168.50.0/24 | .1 | 254 |
| 100 | Manage | 网络管理 | 192.168.100.0/24 | .1 | 254 |
| 999 | Native | Trunk本征VLAN | - | - | - |

### 3.2 按楼层划分

| VLAN ID | 名称 | 用途 | 网段 |
|---------|------|------|------|
| 101 | Floor1 | 1楼办公 | 10.1.101.0/24 |
| 102 | Floor2 | 2楼办公 | 10.1.102.0/24 |
| 103 | Floor3 | 3楼办公 | 10.1.103.0/24 |
| 201 | Dorm1 | 1号楼宿舍 | 10.1.201.0/24 |
| 202 | Dorm2 | 2号楼宿舍 | 10.1.202.0/24 |

## 四、VLAN 配置命令（华为）

### 4.1 创建 VLAN

```bash
# 进入系统视图
system-view

# 创建单个VLAN
vlan 10
 name Office
 description 办公区网络
 quit

# 批量创建VLAN
vlan batch 10 20 30 40 50

# 批量创建连续VLAN
vlan batch 10 to 20
```

### 4.2 配置 Access 端口

```bash
# 进入接口
interface GigabitEthernet0/0/1

# 设置为Access模式
port link-type access

# 加入VLAN 10
port default vlan 10

# 退出
quit
```

### 4.3 配置 Trunk 端口

```bash
# 进入接口
interface GigabitEthernet0/0/24

# 设置为Trunk模式
port link-type trunk

# 允许VLAN通过
port trunk allow-pass vlan 10 20 30

# 或允许所有VLAN
port trunk allow-pass vlan all

# 设置Native VLAN
port trunk pvid vlan 999

# 退出
quit
```

### 4.4 配置 Hybrid 端口

```bash
# 进入接口
interface GigabitEthernet0/0/1

# 设置为Hybrid模式
port link-type hybrid

# 设置PVID（untagged VLAN）
port hybrid pvid vlan 10

# 允许VLAN tagged通过
port hybrid tagged vlan 20 30

# 允许VLAN untagged通过
port hybrid untagged vlan 10

# 退出
quit
```

### 4.5 查看 VLAN 配置

```bash
# 查看VLAN信息
display vlan

# 查看VLAN摘要
display vlan summary

# 查看接口VLAN配置
display port vlan

# 查看指定VLAN详情
display vlan 10
```

## 五、VLAN 间路由

### 5.1 三层交换机实现

```bash
# 创建VLAN接口
interface Vlanif10
 ip address 192.168.10.1 255.255.255.0
 description 办公区网关
 quit

interface Vlanif20
 ip address 192.168.20.1 255.255.255.0
 description 财务部网关
 quit

# 开启路由功能（默认开启）
ip routing
```

### 5.2 单臂路由实现

```bash
# 路由器子接口
interface GigabitEthernet0/0/1.10
 dot1q termination vid 10
 ip address 192.168.10.1 255.255.255.0
 arp broadcast enable
 quit

interface GigabitEthernet0/0/1.20
 dot1q termination vid 20
 ip address 192.168.20.1 255.255.255.0
 arp broadcast enable
 quit
```

## 六、VLAN 安全配置

### 6.1 端口隔离

```bash
# 进入接口
interface GigabitEthernet0/0/1

# 开启端口隔离
port-isolate enable group 1

# 同组端口不能互通，但都能访问上行口
quit
```

### 6.2 MAC地址限制

```bash
# 限制端口最大MAC地址数
interface GigabitEthernet0/0/1
 port-security enable
 port-security max-mac-num 2
 port-security protect-action restrict
 quit
```

## 七、常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| VLAN间不通 | 没有配置VLAN接口 | 配置Vlanif接口IP |
| Trunk不通 | 未放行VLAN | `port trunk allow-pass vlan` |
| 访客能访问服务器 | ACL未配置 | 配置VLAN间ACL |
| Native VLAN不匹配 | 两端不一致 | 统一Native VLAN |

---

*实战建议：先画VLAN规划表，再配置设备，最后测试验证*