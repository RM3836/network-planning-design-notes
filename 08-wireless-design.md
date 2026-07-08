# 08 - 无线网络设计

## 一、WLAN 架构

### 1.1 FAT AP（胖AP）

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│  FAT AP │  │  FAT AP │  │  FAT AP │
│  独立配置 │  │  独立配置 │  │  独立配置 │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┴────────────┘
                  │
              核心交换机

适用：小型网络（<10个AP）
缺点：管理困难，配置分散
```

### 1.2 AC+AP（瘦AP）

```
                 ┌─────────┐
                 │    AC   │  无线控制器
                 │ 统一管理 │  集中配置
                 └────┬────┘
                      │
     ┌────────────────┼────────────────┐
     │                │                │
┌────┴────┐     ┌────┴────┐     ┌────┴────┐
│  瘦AP   │     │  瘦AP   │     │  瘦AP   │
│ 自动配置 │     │ 自动配置 │     │ 自动配置 │
└─────────┘     └─────────┘     └─────────┘

适用：中大型网络（>10个AP）
优点：集中管理，自动配置
```

## 二、AP 部署规划

### 2.1 覆盖场景

| 场景 | AP类型 | 部署密度 | 频段 |
|------|--------|---------|------|
| 办公室 | 吸顶AP | 1AP/200m² | 2.4G+5G |
| 会议室 | 吸顶AP | 1AP/100m² | 5G优先 |
| 教室 | 吸顶AP | 1AP/150m² | 5G优先 |
| 走廊 | 面板AP | 1AP/30m | 2.4G |
| 宿舍 | 面板AP | 1AP/4人间 | 2.4G+5G |
| 室外 | 室外AP | 按需 | 2.4G |

### 2.2 信道规划

```
2.4GHz 信道（中国）：
┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
│  1  │  2  │  3  │  4  │  5  │  6  │  7  │  8  │  9  │ 10  │ 11  │ 12  │ 13  │
└─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘
  │                  │                  │                  │
  └── 推荐：1 ───────┴── 推荐：6 ───────┴── 推荐：11 ──────┘
     （不重叠信道）

5GHz 信道：
36, 40, 44, 48, 52, 56, 60, 64, 149, 153, 157, 161, 165
推荐使用：36, 40, 44, 48（低频段，穿墙好）
```

### 2.3 信道规划表

| 位置 | AP | 2.4G信道 | 5G信道 | 功率 |
|------|-----|---------|--------|------|
| 1楼东 | AP-1F-E | 1 | 36 | 中 |
| 1楼西 | AP-1F-W | 6 | 40 | 中 |
| 2楼东 | AP-2F-E | 11 | 44 | 中 |
| 2楼西 | AP-2F-W | 1 | 48 | 中 |
| 3楼东 | AP-3F-E | 6 | 36 | 低 |
| 3楼西 | AP-3F-W | 11 | 40 | 低 |

## 三、AC 配置（华为）

### 3.1 AC 基础配置

```bash
# 配置AC管理地址
interface Vlanif100
 ip address 192.168.100.1 255.255.255.0
 quit

# 开启CAPWAP隧道
capwap source interface vlanif100

# 配置AC源地址
ac protect restore disable
```

### 3.2 AP 上线配置

```bash
# 创建AP组
wlan
 ap-group name Office-Group
  quit
 quit

# 手动添加AP
wlan
 ap-id 1 ap-mac 00e0-fc12-3456 ap-name AP-1F-E
  ap-group Office-Group
  quit
 quit

# 或自动上线
wlan
 ap auto-config enable
 quit
```

### 3.3 射频配置

```bash
wlan
 ap-group name Office-Group
  radio 0
   channel 20mhz 6
   max-power 17
   quit
  radio 1
   channel 40mhz 36
   max-power 20
   quit
  quit
 quit
```

## 四、SSID 配置

### 4.1 创建 SSID

```bash
wlan
 ssid-profile name Office-SSID
  ssid-name Office-WiFi
  quit
 quit

# 配置认证方式
wlan
 security-profile name Office-Security
  security wpa2 psk pass-phrase cipher Password123 aes
  quit
 quit
```

### 4.2 VAP 配置

```bash
wlan
 vap-profile name Office-VAP
  forward-mode direct-forward
  service-vlan vlan-id 40
  ssid-profile Office-SSID
  security-profile Office-Security
  quit
 quit
```

### 4.3 射频绑定

```bash
wlan
 ap-group name Office-Group
  radio 0
   vap-profile Office-VAP wlan 1
   quit
  radio 1
   vap-profile Office-VAP wlan 1
   quit
  quit
 quit
```

## 五、无线安全

### 5.1 认证方式对比

| 方式 | 安全性 | 复杂度 | 适用场景 |
|------|--------|--------|---------|
| Open | 无 | 低 | 临时访客 |
| WEP | 低 | 低 | 已淘汰 |
| WPA/WPA2-PSK | 中 | 低 | 小型网络 |
| WPA2-Enterprise | 高 | 高 | 企业网络 |
| 802.1X | 最高 | 最高 | 高安全要求 |

### 5.2 802.1X 配置

```bash
# 配置RADIUS服务器
radius-server template Office-Rad
 radius-server shared-key cipher RadiusPass123
 radius-server authentication 192.168.100.10 1812
 radius-server accounting 192.168.100.10 1813
 quit

# 配置认证方案
aaa
 authentication-scheme Office-Auth
  authentication-mode radius
  quit
 quit

# 配置安全模板
wlan
 security-profile name Enterprise-Security
  security wpa2 dot1x aes
  quit
 quit
```

### 5.3 访客隔离

```bash
# 开启用户隔离
wlan
 vap-profile name Guest-VAP
  user-isolate l2
  quit
 quit
```

## 六、漫游配置

### 6.1 二层漫游

```
同一VLAN内的AP间漫游
配置：所有AP在同一AP-Group，使用相同SSID和VLAN
```

### 6.2 三层漫游

```bash
# 配置AC间隧道
wlan
 mobility-group name Office-Mobility
  member ip-address 192.168.100.1
  member ip-address 192.168.100.2
  quit
 quit
```

## 七、无线优化

### 7.1 负载均衡

```bash
wlan
 radio-profile name Office-Radio
  smart-antenna enable
  load-balance enable
  load-balance threshold 20
  quit
 quit
```

### 7.2 频谱导航

```bash
wlan
 ssid-profile name Office-SSID
  freq-navigation enable
  quit
 quit
```

## 八、查看命令

```bash
# 查看AP状态
display ap all
display ap online

# 查看射频信息
display radio all

# 查看用户信息
display station all

# 查看SSID信息
display vap all
```

---

*实战建议：先规划信道和功率，再配置设备，最后测试覆盖*