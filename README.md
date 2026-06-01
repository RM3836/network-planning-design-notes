# 📡 网络规划与设计 - 知识库

> YURM | 广州应用科技学院 网络工程专业
> 更新时间：2026-06-01

## 📚 目录结构

```
network-planning-design-notes/
├── README.md                      # 本文件 - 总览
├── 01-requirements-analysis.md    # 网络需求分析
├── 02-topology-design.md          # 网络拓扑设计
├── 03-ip-addressing.md            # IP 地址规划
├── 04-vlan-design.md              # VLAN 规划
├── 05-routing-protocol.md         # 路由协议配置
├── 06-switching-technologies.md   # 交换技术
├── 07-security-design.md          # 安全设计
├── 08-wireless-design.md          # 无线网络设计
├── 09-device-selection.md         # 设备选型
├── 10-redundancy-design.md        # 冗余设计
├── 11-course-insights.md          # 课程心得
├── 12-knowledge-summary.md        # 知识总结
├── cheatsheet.md                  # 华为命令速查表
├── practice-cases.md              # 实战案例
└── configs/                       # 配置模板
    ├── ospf-template.txt
    ├── vlan-template.txt
    ├── acl-template.txt
    └── stp-template.txt
```

## 🎯 知识库定位

**不是教材搬运**，而是：
- 课程大作业的精华提炼
- 华为设备命令实战速查
- 设计思路 + 踩坑记录
- 可复用的配置模板

## 🔥 快速导航

| 我要做什么 | 看哪个文件 |
|------------|-----------|
| 做需求分析 | 01-requirements-analysis.md |
| 画拓扑图 | 02-topology-design.md |
| 规划IP地址 | 03-ip-addressing.md |
| 配置VLAN | 04-vlan-design.md |
| 配置OSPF | 05-routing-protocol.md |
| 配置STP/链路聚合 | 06-switching-technologies.md |
| 配置ACL/防火墙 | 07-security-design.md |
| 配置WLAN | 08-wireless-design.md |
| 选设备型号 | 09-device-selection.md |
| 设计冗余 | 10-redundancy-design.md |
| 查命令 | cheatsheet.md |
| 找配置模板 | configs/ 目录 |

## 📋 华为设备命令速记

```bash
# 进入系统视图
system-view

# 退出到用户视图
return  或  Ctrl+Z

# 查看当前配置
display current-configuration

# 保存配置
save

# 查看接口状态
display interface brief

# 查看路由表
display ip routing-table

# 查看ARP表
display arp

# 查看MAC地址表
display mac-address
```

## 💡 核心设计原则

```
1. 模块化：核心层/汇聚层/接入层职责分离
2. 冗余：关键设备和链路双备份
3. 安全：分层防御，ACL+VLAN隔离
4. 可扩展：预留IP和VLAN空间
5. 可管理：统一命名，文档化
```

---

*本知识库基于「网络规划与设计」课程大作业整理，持续更新中。*