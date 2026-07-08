# 实战案例集

---

## 案例1：推送课程大作业到 GitHub

**日期**：2026-06-01

**场景**：备份「网络规划与设计」大作业文档

### 操作步骤

```bash
# 1. 找到文件（微信文件路径）
ls -la "/mnt/d/software/xwechat_files/wxid_fmd2e6dobxkw22_bb0e/msg/file/2026-06/202310012730YURM+网络规划和设计大作业PDF.doc"

# 2. 创建项目目录并复制文件
mkdir -p ~/network-planning-assignment
cd ~/network-planning-assignment
cp "/mnt/d/software/xwechat_files/wxid_fmd2e6dobxkw22_bb0e/msg/file/2026-06/202310012730YURM+网络规划和设计大作业PDF.doc" .

# 3. 初始化 Git 并提交
git init
git add .
git commit -m "添加网络规划与设计大作业文档"

# 4. 创建 GitHub 仓库并推送（一步完成）
gh repo create network-planning-assignment \
  --public \
  --description "网络规划与设计大作业 - YURM 广州应用科技学院" \
  --source=. \
  --remote=origin \
  --push
```

### 结果

```
仓库地址：https://github.com/RM3836/network-planning-assignment
文件名：202310012730YURM+网络规划和设计大作业PDF.doc
文件大小：约20MB
页数：62页
创建工具：WPS Office
```

### 关键点

1. **微信文件路径**：`D:\software\xwechat_files\` 对应 WSL 路径 `/mnt/d/software/xwechat_files/`
2. **gh repo create**：一行命令搞定创建仓库 + 推送
3. **中文文件名**：Git 会自动处理，无需担心

---

## 案例2：创建知识库仓库

**日期**：2026-06-01

**场景**：将网络规划与设计课程整理成结构化知识库

### 操作步骤

```bash
# 1. 创建本地知识库目录
mkdir -p ~/network-planning-design-notes/configs
cd ~/network-planning-design-notes

# 2. 创建文件（按模块组织）
# - README.md（总览）
# - 01-requirements-analysis.md（需求分析）
# - 02-topology-design.md（拓扑设计）
# - 03-ip-addressing.md（IP规划）
# - 04-vlan-design.md（VLAN规划）
# - 05-routing-protocol.md（路由协议）
# - 06-switching-technologies.md（交换技术）
# - 07-security-design.md（安全设计）
# - 08-wireless-design.md（无线设计）
# - 09-device-selection.md（设备选型）
# - 10-redundancy-design.md（冗余设计）
# - 11-course-insights.md（课程心得）
# - 12-knowledge-summary.md（知识总结）
# - cheatsheet.md（命令速查）
# - practice-cases.md（实战案例）
# - configs/（配置模板）

# 3. 初始化并推送
git init
git add .
git commit -m "初始化网络规划与设计知识库"
gh repo create network-planning-design-notes --public \
  --description "📡 网络规划与设计 - 命令速查 + 设计案例 + 配置模板 - YURM" \
  --source=. --push
```

### 结果

```
仓库地址：https://github.com/RM3836/network-planning-design-notes
文件数量：18个
目录结构：
├── README.md
├── 01-12 主题文件
├── cheatsheet.md
├── practice-cases.md
└── configs/
    ├── ospf-template.txt
    ├── vlan-template.txt
    ├── acl-template.txt
    └── stp-template.txt
```

### 知识库特点

```
1. 按模块组织：每个文件一个主题
2. 命令速查：cheatsheet.md 一页纸
3. 配置模板：configs/ 目录可复用
4. 实战案例：包含踩坑记录
5. 课程心得：学习感悟和建议
```

---

*持续更新中... 每次实战后补充新案例*