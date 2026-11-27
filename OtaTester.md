---
name: OTA_Tester
version: 2.0.0
description: "OTA升级测试完整解决方案，分为三部分：1. 测试环境配置（服务器部署、目录结构、升级包放置）；2. 配置文件配置（ota_execute_config.json模板、SN验证、字段规则）；3. 其他技能设置（Qcom高通平台刷机包制作、日志路径记录、交互规则）。当用户需要部署OTA测试环境、配置升级链路、管理多服务器测试或了解手机挂载和版本区分规则时使用。"
updated: "2026-07-31"
changelog:
  - "v2.0.0 (2026-07-31): 全面重构SKILL结构，按用户要求分为三部分：测试环境配置、配置文件配置、其他技能设置；所有经验教训按类别归入对应部分；项目案例的部署场景和配置场景分离"
  - "v1.9.0 (2026-07-31): 新增CN6c项目部署案例；新增ota_execute_config.json必须严格遵循模板结构的经验教训；强化SN验证规则——必须逐台adb验证，不能凭SN前缀判断；新增配置模板路径参考"
  - "v1.8.0 (2026-07-31): 新增日志路径记录规则——每次OTA测试任务完成后，必须将项目日志路径追加记录到网络共享文件 OTA_log_path.txt"
  - "v1.6.0 (2026-07-28): 修复刷机包复制到 Fastboot 目录的方式——复制整个版本目录而非单个文件；新增X6878 MR15刷机包制作案例"
  - "v1.5.0 (2026-07-27): 新增SN分配前需验证手机实际版本的经验教训"
  - "v1.4.0 (2026-07-27): 新增CN5c项目多链路配置案例，补充ota_step_list/base_build配置规则、日志路径大小写验证等经验教训"
  - "v1.3.0 (2026-07-07): 新增Qcom高通平台刷机包制作流程（target_files.zip + OTA_TOOLS → device_update刷机）"
  - "v1.2.0 (2026-07-07): 新增NFS挂载失效恢复流程（showmount + mount -t nfs），解决服务器重启后挂载失效问题"
  - "v1.1.0 (2026-06-25): 新增X6871-V双链路配置案例，完善复杂链路场景文档"
  - "v1.0.1 (2026-06-25): 新增X6871-V单链路案例，添加xxx.xxx.xxx.238服务器，补充重要经验教训"
  - "v1.0.0: 初始版本"
metadata:
  requires:
    bins: ["ssh", "scp", "bash"]
---

# OTA_Tester - OTA升级测试技能

> **注意：** 本skill提供OTA升级测试相关的工具、服务器和环境信息。技能内容分为三部分：测试环境配置、配置文件配置、其他技能设置。

## 用户背景

用户是测试工程师，日常工作以软件测试为主，专注于OTA升级测试。

## 核心资源

### 1. OTA测试工具路径
- **网络路径**: `\\10.205.101.xxx\OTA\01_resource\5.OTA升级工具\ota_test_refactor`
- **说明**: 这是OTA升级功能测试所需的核心工具，测试工作依赖此路径下的资源。

### 2. SSH服务器列表
可通过SSH免密登录的服务器（root用户）：
- **xxx.xxx.xxx.** — 主机名 j1-1-0x
- **xxx.xxx.xxx.** — 主机名 j1-1-0x
- **xxx.xxx.xxx.** — 已配置SSH密钥
- **xxx.xxx.xxx.** — 主机名 dv-01-xx
- **xxx.xxx.xxx.** — OTA测试服务器（路径：/home/ota/）
- **xxx.xxx.xxx.** — OTA测试服务器（路径：/home/ota/）⚠️ 需专用SSH密钥

**连接命令**:
```bash
ssh root@xxx.xxx.xxx.xx
ssh root@xxx.xxx.xxx.xx
ssh root@xxx.xxx.xxx.xx
ssh root@xxx.xxx.xxx.xx
ssh root@xxx.xxx.xxx.xx
ssh -i ~/.ssh/id_rsa_linux root@xxx.xxx.xxx.xxx
```

---

# 第一部分：测试环境配置

> 测试环境配置包括：服务器前置检查、NFS挂载恢复、项目部署、升级包放置、目录结构搭建等。

## 1.1 前置环境检查（针对所有服务器）

1. **检查可用空间**:
   ```bash
   df -h /home
   ```
   - 要求：可用空间需 >=50G

2. **检查共享挂载**:
   ```bash
   ls /mnt/10.205.101.xxx/
   ```
   - 确认已挂载 ota、OTA_Version、OTALog1、OTALog2 等目录

## 1.2 NFS挂载失效恢复

服务器重启后 NFS 挂载失效时使用。

**Step 1: 查看NFS服务器导出的卷**
```bash
showmount -e 10.205.101.xxx
```

**Step 2: 根据卷名挂载**
挂载格式: `mount -t nfs 10.205.101.xxx:/volumeX/路径名 /mnt/10.205.101.xxx/挂载点名`

**常用挂载命令（一键恢复）**:
```bash
mount -t nfs 10.205.101.xxx:/volume4/OTA_Version /mnt/10.205.101.xxx/OTA_Version
mount -t nfs 10.205.101.xxx:/volume4/OTA /mnt/10.205.101.xxx/ota
mount -t nfs 10.205.101.xxx:/volume1/OTALOG1 /mnt/10.205.101.xxx/OTALog1
mount -t nfs 10.205.101.xxx:/volume2/OTALOG2 /mnt/10.205.101.xxx/OTALog2
```

**验证挂载**:
```bash
df -h | grep 10.205.101.xxx
```

## 1.3 部署步骤

1. **创建项目目录**:
   ```bash
   mkdir -p /home/ota/项目名
   ```

2. **复制工具**:
   ```bash
   cp -r /mnt/10.205.101.xxx/ota/01_resource/5.OTA升级工具/ota_test_refactor /home/ota/项目名/
   ```

3. **重命名Package目录**:
   ```bash
   mv Package/原文件夹名 Package/项目名
   ```

4. **创建目录结构**（根据升级链路）:
   - `Version/`：基础版本刷机包，从0开始编号，每条链路只有一个基础版本
   - `Tcard/`：升级包，从1开始编号，Tcard编号与Version对应（Version/0升级的版本就是Tcard/1）
   - `Origin/`：降级包，仅在刷机不可用时使用，从0开始（使用刷机方式时不需要）

5. **版本包来源**:
   - 路径：`/mnt/10.205.101.xxx/OTA_Version/01_外发版本/项目名/`
   - 按MR版本分类

## 1.4 升级包放置规则

### Version目录（基础版本刷机包）
- **路径**: `Version/数字/版本号文件夹/解压文件`
- **文件夹命名**: 版本号文件夹名与刷机包.zip同名（去掉.zip后缀）
- **示例**: `X6895B-16.2.0.120SP09(OP002PF001AZ)`
- **要求**: 基础版本刷机包需要**解压**后放入

### Tcard目录（升级差分包）
- **路径**: `Tcard/数字/目标版本号文件夹/差分包.zip`
- **文件夹命名**: 
  - **普通升级包**: 从差分包名中取"-"分隔的目标版本号和构建号，格式 `项目名-版本号(构建号)`
  - **OTATest包**: 最后一个目标版本如果是OTATest，文件夹名为差分包名去掉时间戳部分
- **示例**:
  - 差分包: `X6895B-16.2.0.130SP05-OP006PF001AZ-16.2.0.130SP09-OP007PF001AZ_*.zip`
  - 文件夹名: `X6895B-16.2.0.130SP09(OP007PF001AZ)`
  - OTATest包: `X6895B-16.2.0.130SP09-OP007PF001AZ-16.2.0.130SP09-OP007PF001AZ-OTA_20260421212401.zip`
  - OTATest文件夹: `X6895B-16.2.0.130SP09-OP007PF001AZ-16.2.0.130SP09-OP007PF001AZ-OTA`
- **要求**: 升级包**不解压**

### Origin目录（降级包）
- **要求**: 降级包**不解压**，直接放压缩包

## 1.5 升级链路规则

- **每条链路都是完整的测试循环**：Version/0 → Tcard/1 → Tcard/2 → ... → Tcard/N → (刷机/降级) → Version/0
- **链路起点**：Version目录中的刷机起点版本
- **升级路径**：按Tcard编号顺序应用差分包
- **循环测试**：完成一轮升级后，回退到起点版本开始下一轮测试
- 多条链路共享同一个Tcard编号体系，Tcard/N对应升级到Version/N那个版本
- **示例**: 链路1 MR1->MR2->MR3->OTATest，链路2 MR2->MR3
  - Version/0=MR1, Version/1=MR2
  - Tcard/1=MR1->MR2, Tcard/2=MR2->MR3, Tcard/3=MR3->OTATest
  - 链路2的MR2->MR3就是Tcard/2，不需要重复

## 1.6 项目部署案例

### 1.6.1 X6877项目链路案例

#### 链路1：MR1->MR2
- **起点版本**：Version/1 (MR1-16.2.0.120SP04)
- **升级路径**：Tcard/2 (MR1->MR2差分包)
- **测试循环**：Version/1 → Tcard/2 → (刷机/降级) → Version/1

#### 全链路：FR->MR1->MR2->OTA test
- **起点版本**：Version/0 (FR-16.2.0.110SP06)
- **升级路径**：Tcard/1 (FR->MR1) → Tcard/2 (MR1->MR2) → Tcard/3 (MR2->OTA test)
- **测试循环**：Version/0 → Tcard/1 → Tcard/2 → Tcard/3 → (刷机/降级) → Version/0

#### 目录结构
```
/home/ota/X6877/ota_test_refactor/Package/X6877/
├── Version/0/X6877-16.2.0.110SP06(OP001PF001AZ)/  # FR刷机起点
├── Version/1/X6877-16.2.0.120SP04(OP001PF001AZ)/  # MR1刷机起点
├── Tcard/1/X6877-16.2.0.120SP04(OP001PF001AZ)/    # FR->MR1差分包
├── Tcard/2/X6877-16.2.0.130(OP001PF001AZ)/        # MR1->MR2差分包
├── Tcard/3/X6877-16.2.0.130-OP001PF001AZ-16.2.0.130-OP001PF001AZ-OTA/  # MR2->OTA test
└── Origin/0/                                      # 降级包目录
```

### 1.6.2 X6871-V单链路案例

#### 链路：MR5(15.1.2.145SP02)->MR8(15.1.2.180SP05)
- **服务器**：xxx.xxx.xxx.238
- **路径**：/home/ota/X6871-V/ota_test_refactor/
- **起点版本**：Version/0 (X6871-15.1.2.145SP02(OP001PF001AZ))
- **升级路径**：Tcard/1 (MR5->MR8差分包)

#### 目录结构
```
/home/ota/X6871-V/ota_test_refactor/Package/X6871-V/
├── Version/0/X6871-15.1.2.145SP02(OP001PF001AZ)/  # MR5刷机起点（已解压）
├── Tcard/1/X6871-15.1.2.180SP05(OP001PF001AZ)/    # MR5→MR8差分包（未解压）
│   └── X6871-15.1.2.145SP02-OP001PF001AZ-15.1.2.180SP05-OP001PF001AZ_20260623111621.zip
└── Origin/0/                                      # 降级包目录（备用）
```

### 1.6.3 X6871-V双链路案例

#### 复杂链路场景：MR7→MR8 + MR6→MR7→MR8→OTATest
- **服务器**: xxx.xxx.xxx.237
- **路径**: /home/ota/X6871-V/ota_test_refactor/
- **链路配置**:
  1. **链路1**: MR7 → MR8
     - 起点: Version/1/ (MR7刷机包)
     - 升级: Tcard/2/ (MR7→MR8差分包)
  2. **链路2**: MR6 → MR7 → MR8 → OTATest
     - 起点: Version/0/ (MR6刷机包)
     - 升级路径: Tcard/1/ → Tcard/2/ → Tcard/3/
       - Tcard/1/: MR6→MR7差分包
       - Tcard/2/: MR7→MR8差分包 (与链路1共享)
       - Tcard/3/: MR8→OTATest差分包

#### 目录结构
```
/home/ota/X6871-V/ota_test_refactor/Package/X6871-V/
├── Version/0/X6871-15.1.2.165SP05(OP001PF001AZ)/          # MR6刷机起点
├── Version/1/X6871-15.1.2.170SP05(OP001PF001AZ)/          # MR7刷机起点
├── Tcard/1/X6871-15.1.2.170SP05(OP001PF001AZ)/            # MR6→MR7差分包
│   └── X6871-15.1.2.165SP05-OP001PF001AZ-15.1.2.170SP05-OP001PF001AZ_*.zip
├── Tcard/2/X6871-15.1.2.180SP05(OP001PF001AZ)/            # MR7→MR8差分包 (共享)
│   └── X6871-15.1.2.170SP05-OP001PF001AZ-15.1.2.180SP05-OP001PF001AZ_*.zip
├── Tcard/3/X6871-15.1.2.180SP05-OP001PF001AZ-15.1.2.180SP05-OP001PF001AZ-OTA/ # MR8→OTATest
│   └── X6871-15.1.2.180SP05-OP001PF001AZ-15.1.2.180SP05-OP001PF001AZ-OTA_*.zip
└── Origin/0/                                              # 降级包目录
```

### 1.6.4 CN5c项目多链路部署案例

#### 场景：MR7→MR10（跳升） + MR9→MR10（顺升） + MR8→MR9→MR10→OTATest（连升）

- **服务器**:
  - xxx.xxx.xxx.80 — 链路1: MR7→MR10（跳升）
  - xxx.xxx.xxx.238 — 链路2+3: MR9→MR10（顺升）+ MR8→MR9→MR10→OTATest（连升）

#### 链路配置

| 服务器 | 链路 | 节点 | 步骤(ota_step_list) | 起点 | 升级路径 |
|--------|------|------|---------------------|------|----------|
| 80 | ①跳升 MR7→MR10 | CN5c0/1/2 | `0,1` | Version/0 (MR7) | Tcard/1 (MR10) |
| 238 | ②顺升 MR9→MR10 | CN5c0/1/2 | `1,2` | Version/1 (MR9) | Tcard/2 (MR10) |
| 238 | ③连升 MR8→MR9→MR10→OTATest | CN5c3 | `0,1,2,3` | Version/0 (MR8) | Tcard/1→Tcard/2→Tcard/3 |

#### 目录结构
```
# 服务器80 Package/CN5c/
├── Version/0/CN5c-16.2.0.140SP10(OP005PF001AZ)/  # MR7刷机起点（已解压）
├── Tcard/1/CN5c-16.3.0.140SP09(OP003PF001AZ)/    # MR7→MR10差分包
│   └── CN5c-16.2.0.140SP10-OP005PF001AZ-16.3.0.140SP09-OP003PF001AZ_*.zip
└── Origin/0/

# 服务器238 Package/CN5c/
├── Version/0/CN5c-16.2.0.145SP02(OP003PF001AZ)/  # MR8刷机起点（已解压）
├── Version/1/CN5c-16.2.0.150SP07(OP004PF001AZ)/  # MR9刷机起点（已解压）
├── Tcard/1/CN5c-16.2.0.150SP07(OP004PF001AZ)/    # MR8→MR9差分包
├── Tcard/2/CN5c-16.3.0.140SP09(OP003PF001AZ)/    # MR9→MR10差分包（与链路2共享）
├── Tcard/3/CN5c-16.3.0.140SP09-OP003PF001AZ-16.3.0.140SP09-OP003PF001AZ-OTA/  # MR10→OTATest
└── Origin/0/
```

### 1.6.5 KN4项目部署案例

#### 场景：MR3→MR6 跳升
- **服务器**: xxx.xxx.xxx.240（需SSH密钥 `-i ~/.ssh/id_rsa_linux`）
- **路径**: `/home/ota/KN4/ota_test_refactor/`
- **链路**: MR3→MR6 跳升
- **起点版本**: Version/0 (KN4-16.2.0.145SP02(OP002PF001AZ))
- **升级路径**: Tcard/1 (MR3→MR6差分包)
- **目标版本**: Version/1 (KN4-16.3.0.140SP10(OP004PF001AZ))

#### 目录结构
```
/home/ota/KN4/ota_test_refactor/Package/KN4/
├── Version/0/KN4-16.2.0.145SP02(OP002PF001AZ)/           # MR3刷机起点（已解压）
├── Version/1/KN4-16.3.0.140SP10(OP004PF001AZ)/           # MR6目标版本（已解压）
├── Tcard/1/KN4-16.3.0.140SP10(OP004PF001AZ)/             # MR3→MR6差分包
│   └── KN4-16.2.0.145SP02-OP002PF001AZ-16.3.0.140SP10-OP004PF001AZ_*.zip
└── Origin/0/                                              # 降级包目录
```

#### 部署步骤
1. 通过SSH密钥连接：`ssh -i ~/.ssh/id_rsa_linux root@xxx.xxx.xxx.240`
2. 从X6878项目复制框架工具
3. 放置MR3刷机包到 Version/0/（解压）
4. 放置MR6刷机包到 Version/1/（解压）
5. 放置MR3→MR6差分包到 Tcard/1/（不解压）
6. 配置 `ota_execute_config.json`（见第二部分）
7. 使用 `device_update` 将所有手机刷到MR3基础版本
   - ✅ 正确格式：`./device_update -s SN1 SN2 SN3 ... -p '<scatter_path>' -stage Open`
   - 刷机前需确认手机已通过adb连接

### 1.6.6 CN6c项目多链路部署案例

#### 场景：MR2→MR3（顺升）+ MR1→MR2→MR3→OTATest（连升）+ FR→MR3（跳升）

- **服务器**:
  - xxx.xxx.xxx.238 — 链路1顺升(MR2→MR3) + 全链路连升(MR1→MR2→MR3→OTATest)
  - xxx.xxx.xxx.240（需SSH密钥 `-i ~/.ssh/id_rsa_linux`）— 链路3跳升(FR→MR3)
- **平台**: MTK MT6789
- **市场**: Open（构建号前缀 `OP`）
- **路径**: `/home/ota/CN6c/ota_test_refactor/`

#### 链路配置

| 服务器 | 链路 | 节点Key | 步骤(ota_step_list) | 起点 | 升级路径 |
|--------|------|---------|---------------------|------|----------|
| 238 | ①顺升 MR2→MR3 | CN6c0/1/2 | `1,2` | Version/1 (MR2) | Tcard/2 (MR3) |
| 238 | ②连升 MR1→MR2→MR3→OTATest | CN6c3 | `0,1,2,3` | Version/0 (MR1) | Tcard/1→Tcard/2→Tcard/3 |
| 240 | ③跳升 FR→MR3 | CN6c0/1/2 | `0,1` | Version/0 (FR) | Tcard/1 (MR3) |

#### 目录结构

**服务器238 Package/CN6c/**:
```
├── Version/0/CN6c-16.3.0.115SP08(OP005PF001AZ)/  # MR1刷机起点（已解压，连升用）
├── Version/1/CN6c-16.3.0.130SP06(OP002PF001AZ)/  # MR2刷机起点（已解压，顺升用）
├── Tcard/1/CN6c-16.3.0.130SP06(OP002PF001AZ)/    # MR1→MR2差分包
├── Tcard/2/CN6c-16.3.0.144SP01(OP002PF001AZ)/    # MR2→MR3差分包（共享）
├── Tcard/3/CN6c-16.3.0.144SP01-OP002PF001AZ-16.3.0.144SP01-OP002PF001AZ-OTA/  # MR3→OTATest
└── Origin/0/
```

**服务器240 Package/CN6c/**:
```
├── Version/0/CN6c-16.3.0.115SP05(OP004PF001AZ)/  # FR刷机起点（已解压）
├── Tcard/1/CN6c-16.3.0.144SP01(OP004PF001AZ)/    # FR→MR3差分包
└── Origin/0/
```

## 1.7 完整测试流程

### 测试前准备
1. **环境检查**：
   ```bash
   ssh root@xxx.xxx.xxx.112 "df -h /home && ls /mnt/10.205.101.xxx/"
   ```

2. **项目部署**：
   ```bash
   # 创建项目目录
   ssh root@xxx.xxx.xxx.112 "mkdir -p /home/ota/X6877"
   
   # 复制测试工具
   ssh root@xxx.xxx.xxx.112 "cp -r /mnt/10.205.101.xxx/ota/01_resource/5.OTA升级工具/ota_test_refactor /home/ota/X6877/"
   
   # 重命名Package目录
   ssh root@xxx.xxx.xxx.112 "mv /home/ota/X6877/ota_test_refactor/Package/X6878 /home/ota/X6877/ota_test_refactor/Package/X6877"
   ```

3. **配置升级包结构**：
   ```bash
   # 创建目录结构
   ssh root@xxx.xxx.xxx.112 "cd /home/ota/X6877/ota_test_refactor/Package/X6877 && mkdir -p Version/0 Version/1 Tcard/1 Tcard/2 Tcard/3 Origin/0"
   
   # 放置FR基础版本
   ssh root@xxx.xxx.xxx.112 "mkdir -p '/home/ota/X6877/ota_test_refactor/Package/X6877/Version/0/X6877-16.2.0.110SP06(OP001PF001AZ)' && unzip -o '/mnt/10.205.101.xxx/ota_version/01_外发版本/X6877/FR/X6877-16.2.0.110SP06(OP001PF001AZ).zip' -d '/home/ota/X6877/ota_test_refactor/Package/X6877/Version/0/X6877-16.2.0.110SP06(OP001PF001AZ)'"
   
   # 放置MR1基础版本
   ssh root@xxx.xxx.xxx.112 "mkdir -p '/home/ota/X6877/ota_test_refactor/Package/X6877/Version/1/X6877-16.2.0.120SP04(OP001PF001AZ)' && unzip -o '/mnt/10.205.101.xxx/ota_version/01_外发版本/X6877/MR1/X6877-16.2.0.120SP04(OP001PF001AZ).zip' -d '/home/ota/X6877/ota_test_refactor/Package/X6877/Version/1/X6877-16.2.0.120SP04(OP001PF001AZ)'"
   
   # 放置FR->MR1差分包
   ssh root@xxx.xxx.xxx.112 "mkdir -p '/home/ota/X6877/ota_test_refactor/Package/X6877/Tcard/1/X6877-16.2.0.120SP04(OP001PF001AZ)' && cp '/mnt/10.205.101.xxx/ota_version/01_外发版本/X6877/MR1/X6877-16.2.0.110SP06-OP001PF001AZ-16.2.0.120SP04-OP001PF001AZ-no_stream_20260317114858.zip' '/home/ota/X6877/ota_test_refactor/Package/X6877/Tcard/1/X6877-16.2.0.120SP04(OP001PF001AZ)/'"
   ```

### 测试执行流程
1. **全链路测试循环**：
   - 刷机：从Version/0 (FR)开始
   - 升级：依次应用Tcard/1 → Tcard/2 → Tcard/3
   - 回退：刷机或使用降级包回到Version/0
   - 重复：开始下一轮测试循环

2. **部分链路测试循环**：
   - 刷机：从Version/1 (MR1)开始
   - 升级：依次应用Tcard/2 → Tcard/3
   - 回退：刷机回到Version/1
   - 重复：开始下一轮测试循环

### 多服务器协同测试
```bash
# 在.80服务器上部署链路1测试
ssh root@xxx.xxx.xxx.80 "mkdir -p /home/ota/X6877 && cp -r /mnt/10.205.101.xxx/ota/01_resource/5.OTA升级工具/ota_test_refactor /home/ota/X6877/"

# 在.90服务器上部署全链路测试
ssh root@xxx.xxx.xxx.90 "mkdir -p /home/ota/X6877 && cp -r /mnt/10.205.101.xxx/ota/01_resource/5.OTA升级工具/ota_test_refactor /home/ota/X6877/"

# 在.112服务器上部署完整环境（示例）
ssh root@xxx.xxx.xxx.112 "mkdir -p /home/ota/X6877 && cp -r /mnt/10.205.101.xxx/ota/01_resource/5.OTA升级工具/ota_test_refactor /home/ota/X6877/"
```

## 1.8 经验教训（环境配置相关）

### 1.8.1 Version目录规范
- Version目录只应包含初始版本刷机包，一条升级链路只有一个基础版本，不要创建多余的目标版本目录
- 示例：对于MR5→MR8升级链路，只需Version/0/MR5刷机包，不需要Version/1/MR8目录
- 目标版本的刷机包不应放入Version目录，除非它是其他链路的起点

### 1.8.2 避免冗余配置
- 严格按用户提供的链路配置，不要创建额外链路
- 每条链路应有明确的起点和终点，Tcard编号按链路顺序递增

### 1.8.3 240服务器专用SSH密钥
- 连接命令：`ssh -i ~/.ssh/id_rsa_linux root@xxx.xxx.xxx.240`
- 不使用密钥时会报错：`Permission denied (publickey)`
- 此服务器用户名就是 `root`，不需要 `ota` 用户

## 1.9 故障排查

1. **SSH连接失败**:
   - 检查网络连通性: `ping xxx.xxx.xxx.112`
   - 确认SSH免密配置: 检查 `~/.ssh/config` 或 `~/.ssh/authorized_keys`

2. **工具路径不可访问 / NFS挂载失效**:
   - **症状**: `/mnt/10.205.101.xxx/` 下目录存在但为空
   - **原因**: 服务器重启后 NFS 挂载失效
   - **解决**: 见 1.2 NFS挂载失效恢复
   - 检查权限: `ls -la /mnt/10.205.101.xxx/`

3. **空间不足**:
   - 清理旧项目: `rm -rf /home/ota/旧项目名`
   - 扩展空间或使用其他服务器

4. **测试工具报错**:
   - 检查目录结构是否符合规范
   - 检查版本包命名是否正确
   - 查看测试工具日志获取详细错误信息

5. **链路测试失败**:
   - 确认Version和Tcard目录对应关系正确
   - 检查差分包是否完整可用
   - 验证刷机起点版本是否可正常刷机

6. **目录结构错误**:
   - 检查Version目录是否有多余的子目录
   - 确认Tcard目录命名是否与差分包目标版本一致
   - 验证目录结构是否符合SKill规范

---

# 第二部分：配置文件配置（ota_execute_config.json）

> 配置文件配置包括：模板路径、模板结构、字段修改规则、SN分配验证、各项目配置案例等。

## 2.1 模板路径

- **模板文件存放路径**: `\\10.205.101.xxx\OTA_Version\05_个人备份\mulin.feng\module_ota_execute_config\`
- **子目录**:
  - `连升+顺升\` — 连升+顺升链路模板（参考X6887项目）
  - `跳升\` — 跳升链路模板（参考X6877项目）

## 2.2 模板结构说明

### 顺升+连升模板（4条目）
| 条目 | 测试用例组合 | 模式 | 固定SN数 | 说明 |
|------|-------------|------|----------|------|
| X68770 | TC_OTA_Func_001, 008 | local | 拿剩余 | 所有其他组合分配完毕后剩下的都放这里 |
| X68771 | TC_OTA_Func_009, 004 | online | 2个 | 分配含"Online"标识的SN |
| X68772 | TC_OTA_Func_007, 013 | local | 2个 | 固定2个本地SN |
| X68773 | TC_OTA_Func_005（连升） | local | 2个 | **连升专用**，base_build不同 |

### 纯跳升模板（3条目）
| 条目 | 测试用例组合 | 模式 | 固定SN数 |
|------|-------------|------|----------|
| X68770 | TC_OTA_Func_001, 008 | local | 拿剩余 |
| X68771 | TC_OTA_Func_009, 004 | online | 2个 |
| X68772 | TC_OTA_Func_007, 013 | local | 2个 |

**关键规则**：模板中的 X68773（5连升/TC_OTA_Func_005）对应连升链路，**只有存在连升链路时才需要**。纯跳升场景不需要连升条目。

## 2.3 需要修改的字段

| 字段 | 说明 |
|------|------|
| `tester` | 测试人员邮箱 |
| `sn_list` | 设备SN号列表，逗号分隔，无空格 |
| `project` | 项目名，即版本号第一个'-'之前的字符 |
| `mtk_or_sprd` | 平台类型：mtk/gt(高通)/sprd(展锐) |
| `base_build` | 基础版本号，连升用version0 |
| `stage_version` | 市场：Open/IN，仅mtk需要填 |
| `ota_update_mode` | 升级方式：local(本地)/online(在线) |
| `ota_step_list` | 升级步骤：1,2(顺升) / 0,1,2,3(连升) / 0,1(跳升) |
| `result_dir` | 日志导出路径 |
| `packages_dir` | 刷机包路径(一般只需改项目名) |
| 所有key名称 | 如 X68870 → 项目名0（如 CN6c0） |

## 2.4 不可修改的字段

| 字段 | 原因 |
|------|------|
| `case_dict` | 模板已覆盖所有测试场景需求，直接使用 |
| `smoke_attrs` | 固定值，无需修改 |
| `resource_dir` | 固定值 |

**模板结构、条目数量、节点数量、SN数量不可修改。**

## 2.5 SN分配与验证规则

### 2.5.1 分配前必须逐台adb验证
- 配置 `sn_list` 前，必须通过 `adb shell getprop ro.build.display.id` 对**每台手机逐一**检查其实际版本号
- **严禁**凭SN前缀（如 `174182563K*` 开头）或其他主观判断推断手机版本，必须逐台验证
- 将手机分配到 `base_build` 与其实际版本一致的节点
- **重要**：同一台服务器上的 连升 和 顺升 手机可能是**混插**的，即使SN前缀相同也可能版本不同，不能仅凭设备列表顺序分配 SN
- 验证命令：
  ```bash
  # 查看所有已连接手机的版本
  for sn in $(adb devices | grep -w device | awk '{print $1}'); do
    echo "$sn  →  $(adb -s $sn shell getprop ro.build.display.id)"
  done
  ```

### 2.5.2 分配规则
1. **CN61（在线节点）** — 分配2个含"Online"的SN，`ota_update_mode: "online"`
2. **CN62（007+013节点）** — 分配2个本地SN
3. **CN63（连升节点）** — 分配2个本地SN，base_build 填 Version/0 的版本
4. **CN60（001+008节点）** — 剩余所有SN都分配到该节点（覆盖最广，用最多设备）

### 2.5.3 ota_step_list 与 base_build 对应关系
| 升级类型 | ota_step_list | 起点版本 | base_build |
|----------|--------------|----------|------------|
| 跳升 | `0,1` | Version/0 | 填 Version/0 的版本 |
| 顺升 | `1,2` | Version/1 | 填 Version/1 的版本 |
| 连升 | `0,1,2,3` | Version/0 | 填 Version/0 的版本 |

> ❌ **错误**：所有节点填同一个 base_build，必须根据各节点起始步骤逐一确认

### 2.5.4 日志路径大小写敏感
- NFS 共享路径（`/mnt/10.205.101.xxx/`）严格区分大小写
- 正确路径：`OTALog1`、`OTALog2`（不是 `otalog1`、`OTALOG1`）
- 配置 `result_dir` 前必须：
  ```bash
  # 1. 检查可用日志目录
  ls /mnt/10.205.101.xxx/ | grep -i ota
  # 2. 检查日期子目录是否存在
  ls /mnt/10.205.101.xxx/OTALog2/ | grep 2026_07_27
  # 3. 如果不存在，创建项目子目录
  mkdir -p /mnt/10.205.101.xxx/OTALog2/2026_07_27/项目名/链路名
  ```

## 2.6 项目配置案例

### 2.6.1 CN5c配置案例

**服务器80（跳升，3条目）**:
```json
{
  "CN5c0": {
    "ota_step_list": "0,1",
    "base_build": "CN5c-16.2.0.140SP10(OP005PF001AZ)",
    "ota_update_mode": "local",
    "result_dir": "/mnt/10.205.101.xxx/OTALog2/2026_07_27/CN5c/MR7-MR10"
  },
  "CN5c1": {
    "ota_step_list": "0,1",
    "base_build": "CN5c-16.2.0.140SP10(OP005PF001AZ)",
    "ota_update_mode": "online"
  },
  "CN5c2": {
    "ota_step_list": "0,1",
    "base_build": "CN5c-16.2.0.140SP10(OP005PF001AZ)",
    "ota_update_mode": "local"
  }
}
```

**服务器238（顺升+连升，4条目）**:
```json
{
  "CN5c0": {
    "ota_step_list": "1,2",
    "base_build": "CN5c-16.2.0.150SP07(OP004PF001AZ)",
    "ota_update_mode": "local"
  },
  "CN5c1": {
    "ota_step_list": "1,2",
    "base_build": "CN5c-16.2.0.150SP07(OP004PF001AZ)",
    "ota_update_mode": "online"
  },
  "CN5c2": {
    "ota_step_list": "1,2",
    "base_build": "CN5c-16.2.0.150SP07(OP004PF001AZ)",
    "ota_update_mode": "local"
  },
  "CN5c3": {
    "ota_step_list": "0,1,2,3",
    "base_build": "CN5c-16.2.0.145SP02(OP003PF001AZ)",
    "ota_update_mode": "local"
  }
}
```

### 2.6.2 KN4配置案例

**服务器240（跳升，3条目）**:
```json
{
  "KN40": {
    "ota_step_list": "0,1",
    "base_build": "KN4-16.2.0.145SP02(OP002PF001AZ)",
    "ota_update_mode": "local",
    "sn_list": "KN4PR00000000A07,KN4PR00000000A12,KN4PR20000000011,KN4PR20000000018",
    "result_dir": "/mnt/10.205.101.xxx/otalog1/2026_07_29/KN4/MR3-MR6"
  },
  "KN41": {
    "ota_step_list": "0,1",
    "base_build": "KN4-16.2.0.145SP02(OP002PF001AZ)",
    "ota_update_mode": "online",
    "sn_list": "KN4PR0Online0A03,KN4PR2Online0001,KN4PR2Online0007,TOS1603Online008"
  },
  "KN42": {
    "ota_step_list": "0,1",
    "base_build": "KN4-16.2.0.145SP02(OP002PF001AZ)",
    "ota_update_mode": "local",
    "sn_list": "KN4PR00000000011,KN4PR00000000A06"
  }
}
```

### 2.6.3 CN6c配置案例

**服务器238（顺升+连升，4条目）**:
```json
{
  "CN6c0": {  // 1,8本地（模板X68870）
    "ota_step_list": "1,2",
    "base_build": "CN6c-16.3.0.130SP06(OP002PF001AZ)",
    "ota_update_mode": "local",
    "sn_list": "174362564A000035,174362564A000093,174362564A000094,174362564A000096,CN6CW00000000001,174182563K000099",
    "result_dir": "/mnt/10.205.101.xxx/OTALog2/2026_07_31/CN6c/MR2-MR3"
  },
  "CN6c1": {  // 9,4 online（模板X68871）
    "ota_step_list": "1,2",
    "base_build": "CN6c-16.3.0.130SP06(OP002PF001AZ)",
    "ota_update_mode": "online",
    "sn_list": "CN6cPR2OPonline2,CN6cPR2OPonline3"
  },
  "CN6c2": {  // 7,13本地（模板X68872）
    "ota_step_list": "1,2",
    "base_build": "CN6c-16.3.0.130SP06(OP002PF001AZ)",
    "ota_update_mode": "local",
    "sn_list": "174362564A000103,174362564A000105"
  },
  "CN6c3": {  // 5连升（模板X68873，base_build不同）
    "ota_step_list": "0,1,2,3",
    "base_build": "CN6c-16.3.0.115SP08(OP005PF001AZ)",
    "ota_update_mode": "local",
    "sn_list": "174182563K000001,174182563K000019",
    "result_dir": "/mnt/10.205.101.xxx/OTALog2/2026_07_31/CN6c/MR1-OTATest"
  }
}
```

**服务器240（跳升，3条目）**:
```json
{
  "CN6c0": {  // 1,8本地（模板X68770）
    "ota_step_list": "0,1",
    "base_build": "CN6c-16.3.0.115SP05(OP004PF001AZ)",
    "ota_update_mode": "local",
    "sn_list": "174362564A000025,174362564A000037,174362564A000041,174362564A000045,174182563K000016,CN6CW00000000002"
  },
  "CN6c1": {  // 9,4 online（模板X68771）
    "ota_step_list": "0,1",
    "base_build": "CN6c-16.3.0.115SP05(OP004PF001AZ)",
    "ota_update_mode": "online",
    "sn_list": "CN6cPR2OPonline1,CN6cPR2OPonline4"
  },
  "CN6c2": {  // 7,13本地（模板X68772）
    "ota_step_list": "0,1",
    "base_build": "CN6c-16.3.0.115SP05(OP004PF001AZ)",
    "ota_update_mode": "local",
    "sn_list": "174362564A000056,174362564A000062"
  }
}
```

## 2.7 经验教训（配置相关）

### 2.7.1 严格遵循模板结构
- 配置 `ota_execute_config.json` 时，必须以模板文件为唯一依据，不可凭主观判断修改结构
- 模板有多少个条目，配置就写多少个条目，**一个不多一个不少**
- 模板中每个条目有几个SN，配置就分配几个SN，**不要擅自增加**
- 模板中带注释说明"有连升链路需要"的条目，先确认当前服务器是否有连升链路，没有则**删除该条目**
- 不确定任何字段含义时，先查模板注释/Skill，不要猜
- **规则优先级：模板 > Skill > 自己的判断**

### 2.7.2 ota_step_list 配置规则
- `ota_step_list` 表示升级的步骤范围，格式为 `起始步骤,结束步骤`
- 步进编号对应 Version/0, Tcard/1, Tcard/2, Tcard/3...
- ❌ 错误示例：跳升链路用 `"1,2"` 表示从 Version/1→Tcard/2，如果 Version/1 不存在会导致路径错误

### 2.7.3 base_build 必须与 Package 起始版本对应
- 不同节点的 base_build 可能不同，需根据 Package 目录实际内容逐一确认

### 2.7.4 日志路径配置前先验证存在
- 路径区分大小写
- 配置前需先创建子目录

### 2.7.5 条目数由链路数量决定
- 配置文件条目数对应测试用例组合，**严禁**擅自简化或自行增加条目
- **顺升+连升（4条目）**：1,8本地 + 9,4 online + 7,13本地 + 5连升
- **纯跳升（3条目）**：1,8本地 + 9,4 online + 7,13本地
- **典型错误**：在只有跳升的服务器上错误添加了连升(5)条目

---

# 第三部分：其他技能设置

> 其他技能包括：Qcom高通平台刷机包制作、日志路径记录规则、交互行为规则等。

## 3.1 Qcom高通平台刷机包制作

> **背景**: Fastboot 仅支持 sparse image 刷机，不支持 unsparse image。Qcom 平台的刷机工具只支持 unsparse image。因此需要通过 `target_files.zip` + `OTA_TOOLS` 工具自行制作刷机包。

### 3.1.1 工具和环境

- **专用服务器**: xxx.xxx.xxx.238
- **工具路径**: `/home/ota/X6878/ota_test_refactor/`
- **OTA_TOOLS 存放路径**: `/home/ota/X6878/tool/device_update/tools/OTA_TOOLS/`
- **device_update 命令**: `/home/ota/X6878/ota_test_refactor/tools/device_update/device_update`（V6.1_20251230）
- **⚠️ 注意**: 此工具只用作制作高通平台刷机包，不要删除。但每次制作前需删除 Version/0 中的旧刷机包和旧的 OTA_TOOLS 目录。

### 3.1.2 制作流程

**Step 1: 确认手机连接**
```bash
ssh root@xxx.xxx.xxx.238 'adb devices'
```
找到 SN 号中包含项目名的设备（如 X6878），SN 即为 `-s` 参数的值。

**Step 2: 准备源文件**
源文件目录需包含两个文件（通常在 `\\10.205.101.xxx\OTA_Version\03_专项版本\项目名\`）：
- `target_files.zip` — 目标系统镜像包（通常 20GB+）
- `OTA_TOOLS.zip` — Qcom 平台刷机工具包（约 500MB）

若目录中还有差分包（如 `X6878-xxx-xxx-TMP*.zip`），差分包的文件名中**第一个版本号**用于命名 Version/0 文件夹。

**Step 3: 删除旧刷机包**
```bash
ssh root@xxx.xxx.xxx.238 'rm -rf /home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/*'
```

**Step 4: 更新 OTA_TOOLS**
```bash
ssh root@xxx.xxx.xxx.238 '
# 创建工具目录（如果不存在）
mkdir -p /home/ota/X6878/tool/device_update/tools/

# 复制新版 OTA_TOOLS.zip
cp "/mnt/10.205.101.xxx/OTA_Version/03_专项版本/<项目目录>/OTA_TOOLS.zip" /home/ota/X6878/tool/device_update/tools/

# 删除旧版并解压
cd /home/ota/X6878/tool/device_update/tools/
rm -rf OTA_TOOLS
unzip -q OTA_TOOLS.zip -d OTA_TOOLS

# 将解压后的 OTA_TOOLS 复制回网络路径（供其他服务器使用或存档）
DST="/mnt/10.205.101.xxx/OTA_Version/03_专项版本/<项目目录>/"
rm -rf "$DST/OTA_TOOLS"
cp -r OTA_TOOLS "$DST/"
echo "已复制解压后的 OTA_TOOLS/ 到网络路径"
'
```

> **说明**: `device_update` 运行时会自动引用 `ota_test_refactor/tools/device_update/tools/OTA_TOOLS/` 下的工具（如 `build_super_image`），因此 OTA_TOOLS 需要放在正确的路径。

**Step 5: 放置 target_files.zip**
根据差分包文件名中的第一个版本号命名文件夹：
```bash
# 差分包名示例: X6878-16.2.0.150SP02-OP003PF001AZ-16.2.0.152-OP001PF001AZ-TMP*.zip
# 取第一个版本号: X6878-16.2.0.150SP02(OP003PF001AZ)

FOLDER_NAME="X6878-16.2.0.150SP02(OP003PF001AZ)"
VER_DIR="/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0"

ssh root@xxx.xxx.xxx.238 "
mkdir -p '${VER_DIR}/${FOLDER_NAME}'
cp '/mnt/10.205.101.xxx/OTA_Version/03_专项版本/<项目目录>/target_files.zip' '${VER_DIR}/${FOLDER_NAME}/target_files.zip'
"
```
> 如果无从得知差分包中的版本号，则默认用 `target_files.zip` 名作为文件夹名。

**Step 6: 执行刷机制作**
```bash
ssh root@xxx.xxx.xxx.238 '
/home/ota/X6878/ota_test_refactor/tools/device_update/device_update \
  -icp q \
  -izp "/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/<版本文件夹>/target_files.zip" \
  -bsi \
  -s <SN号>
'
```

**参数说明**:
| 参数 | 含义 |
|------|------|
| `-icp q` | 芯片平台为 Qualcomm |
| `-izp <path>` | target_files.zip 路径 |
| `-bsi` | 跳过解压 zip 包（使用已解压的） |
| `-s <SN>` | 手机的序列号 |

**制作过程**（约 1 小时）:
1. 生成 super.img（约 17 分钟）
2. 解压 target_files.zip
3. 识别所有分区镜像
4. 手机重启进入 fastboot 模式
5. 解锁 bootloader → 刷入所有分区 → 锁定 bootloader
6. 重启手机，跳过 OOBE
7. 刷机成功

**Step 7: 将制作好的刷机包复制回网络路径**
> **重要：** 必须复制**整个版本目录**（包含 `partition_info.json`、`super.img`、`target_files/`、`target_files.zip` 等所有文件），而不是复制目录下的单个文件。目标路径为 `Fastboot/` 下，结果应为 `Fastboot/<版本文件夹名>/`。

```bash
ssh root@xxx.xxx.xxx.238 "
SRC='/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/<版本文件夹>/'
DST='/mnt/10.205.101.xxx/OTA_Version/03_专项版本/<项目目录>/Fastboot/'
mkdir -p '$DST'
cp -r '$SRC' '$DST/'
"
```

**正确结果示例**（`Fastboot/` 目录结构）：
```
Fastboot/<版本文件夹名>/
├── partition_info.json
├── super.img
├── target_files/
└── target_files.zip
```

> ❌ **错误做法**：`cp -r '$SRC'* '$DST/'` — 这会复制版本目录下的所有**文件**到 Fastboot/ 根目录，而不是整个目录

### 3.1.3 完整案例：X6878-tOS17 刷机包制作

```bash
# 1. 检查手机
ssh root@xxx.xxx.xxx.238 'adb devices'
# → X6878Online00F09

# 2. 删除旧刷机包
ssh root@xxx.xxx.xxx.238 'rm -rf /home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/X6878-17.0.0.012*'

# 3. 更新 OTA_TOOLS（含解压后复制回网络路径）
ssh root@xxx.xxx.xxx.238 '
mkdir -p /home/ota/X6878/tool/device_update/tools/
SRC="/mnt/10.205.101.xxx/OTA_Version/03_专项版本/X6878-tOS17-3594问题验证"
cp "$SRC/OTA_TOOLS.zip" /home/ota/X6878/tool/device_update/tools/
cd /home/ota/X6878/tool/device_update/tools/
rm -rf OTA_TOOLS
unzip -q OTA_TOOLS.zip -d OTA_TOOLS

# 将解压后的 OTA_TOOLS 复制回网络路径
rm -rf "$SRC/OTA_TOOLS"
cp -r OTA_TOOLS "$SRC/"
echo "已复制解压后的 OTA_TOOLS/ 到网络路径"
'

# 4. 放置 target_files.zip（差分包首版本号: X6878-16.2.0.150SP02(OP003PF001AZ)）
ssh root@xxx.xxx.xxx.238 '
VER_DIR="/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0"
FOLDER="X6878-16.2.0.150SP02(OP003PF001AZ)"
SRC="/mnt/10.205.101.xxx/OTA_Version/03_专项版本/X6878-tOS17-3594问题验证"
mkdir -p "$VER_DIR/$FOLDER"
cp "$SRC/target_files.zip" "$VER_DIR/$FOLDER/"
'

# 5. 执行制作
ssh root@xxx.xxx.xxx.238 '
/home/ota/X6878/ota_test_refactor/tools/device_update/device_update \
  -icp q \
  -izp "/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/X6878-16.2.0.150SP02(OP003PF001AZ)/target_files.zip" \
  -bsi \
  -s X6878Online00F09
'

# 6. 复制到网络 Fastboot 目录（复制整个版本目录，而非单个文件）
ssh root@xxx.xxx.xxx.238 '
SRC="/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/X6878-16.2.0.150SP02(OP003PF001AZ)/"
DST="/mnt/10.205.101.xxx/OTA_Version/03_专项版本/X6878-tOS17-3594问题验证/Fastboot/"
mkdir -p "$DST"
cp -r "$SRC" "$DST/"
'
```

### 3.1.4 目录结构总览（xxx.xxx.xxx.238）

```
/home/ota/X6878/
├── ota_test_refactor/                  # OTA 测试工具主目录
│   ├── tools/device_update/            # device_update 可执行文件
│   │   ├── device_update               # 主程序（ELF 64-bit）
│   │   ├── tools/
│   │   │   ├── fastboot/               # fastboot 工具
│   │   │   └── OTA_TOOLS/              # Qcom 刷机工具集
│   │   │       └── bin/build_super_image
│   │   └── configs/
│   └── Package/X6878/
│       ├── Version/0/<版本文件夹>/     # 刷机包（target_files.zip + super.img + 解压文件）
│       ├── Tcard/                      # 差分包目录
│       └── Origin/                     # 降级包目录
└── tool/device_update/tools/           # OTA_TOOLS.zip 存放和更新位置
    ├── OTA_TOOLS.zip
    └── OTA_TOOLS/                      # 解压后的工具（每次制作前覆盖更新）
```

### 3.1.5 完整案例：X6878 MR15 外发版本刷机包制作

> **场景**：为外发版本（`01_外发版本`）制作 Fastboot 刷机包，复制到 `\\10.205.101.xxx\OTA_Version\01_外发版本\X6878\MR15\Fastboot\`。

**背景**：
- 源版本目录：`/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/X6878-16.3.0.140SP11(OP005PF001AZ)/`
- 目标路径：`/mnt/10.205.101.xxx/OTA_Version/01_外发版本/X6878/MR15/Fastboot/`
- 版本文件夹名：`X6878-16.3.0.140SP11(OP005PF001AZ)`
- 包含文件：`partition_info.json`、`super.img`（12G）、`target_files/`（434条目）、`target_files.zip`（21G）
- 总计：约 33G

**Step 1: 检查源目录**
```bash
ssh root@xxx.xxx.xxx.238 'ls /home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/X6878-16.3.0.140SP11(OP005PF001AZ)/'
# → partition_info.json  super.img  target_files  target_files.zip
```

**Step 2: 复制整个版本目录**
```bash
ssh root@xxx.xxx.xxx.238 '
SRC="/home/ota/X6878/ota_test_refactor/Package/X6878/Version/0/X6878-16.3.0.140SP11(OP005PF001AZ)/"
DST="/mnt/10.205.101.xxx/OTA_Version/01_外发版本/X6878/MR15/Fastboot/"
mkdir -p "$DST"
cp -r "$SRC" "$DST/"
'
```

**Step 3: 验证结果**
```bash
ssh root@xxx.xxx.xxx.238 'ls -lh "/mnt/10.205.101.xxx/OTA_Version/01_外发版本/X6878/MR15/Fastboot/"'
```

**正确结果**：
```
Fastboot/
└── X6878-16.3.0.140SP11(OP005PF001AZ)/
    ├── partition_info.json
    ├── super.img          (12G)
    ├── target_files/      (434个条目)
    └── target_files.zip   (21G)
```

> **⚠️ 注意**：外发版本的 Fastboot 目录结构不同于专项版本（03_专项版本），但复制方式相同——都是复制整个版本目录。

### 3.1.6 经验教训（刷机包制作相关）

**复制整个版本目录而非单个文件**：
- **正确做法**：`cp -r '$SRC' '$DST/'` — 版本目录本身作为子目录进入 Fastboot/
- **结果结构**：`Fastboot/<版本文件夹名>/partition_info.json`, `Fastboot/<版本文件夹名>/super.img`, ...
- ❌ **错误做法**：`cp -r '$SRC'* '$DST/'` — 这会复制所有文件到 Fastboot/ 根目录，丢失了版本目录层次
- **原因**：刷机包以版本文件夹为单位组织，必须保持目录结构完整

**解压后的 OTA_TOOLS 目录也需要复制回网络路径**：
- **原因**：`device_update` 运行后会在本地生成 `OTA_TOOLS/` 目录（解压自 `OTA_TOOLS.zip`），网络路径上只有 `.zip` 包，没有解压后的目录。为了其他服务器直接使用或存档，需要将解压后的 `OTA_TOOLS/` 也复制回网络路径的项目目录下。
- **正确做法**：在 `unzip -q OTA_TOOLS.zip -d OTA_TOOLS` 之后，执行：
  ```bash
  rm -rf "$项目网络路径/OTA_TOOLS"
  cp -r OTA_TOOLS "$项目网络路径/"
  ```
- **结果路径**：`/mnt/10.205.101.xxx/OTA_Version/03_专项版本/<项目目录>/OTA_TOOLS/`

**device_update -s 参数的正确格式**：
- `-s` 参数接受**空格分隔**的多个SN号，**不加引号**，放在同一个 `-s` 后面
- ✅ **正确**：`./device_update -s SN1 SN2 SN3 -p '<scatter路径>' -stage Open`
- ❌ **错误**：`./device_update -s SN1,SN2,SN3 ...`（逗号分隔，会当作一个整体SN）
- ❌ **错误**：`./device_update -s SN1 -s SN2 -s SN3 ...`（多个 -s 参数，后面的会覆盖前面的）
- ❌ **错误**：`./device_update -s 'SN1 SN2 SN3' ...`（引号括起来，会当作一个整体SN）
- **原因**：`device_update` 工具内部通过 `-s` 后面的参数逐个收集SN，shell 的单词分割机制让空格分隔的多个SN成为多个参数，工具才能正确识别全部手机

## 3.2 日志路径记录规则

- **规则**：每次完成OTA测试任务（包括部署、执行测试、结果分析等）后，必须将项目的日志路径追加记录到网络共享文件 `\\10.205.101.xxx\OTA_Version\05_个人备份\mulin.feng\OTA_log_path.txt` 中
- **格式**：每行一个项目，只记录到项目级别，不包含后面的链路文件夹
  - ✅ 正确示例：`\\10.205.101.xxx\otalog1\2026_07_29\KN4`
  - ❌ 错误示例：`\\10.205.101.xxx\otalog1\2026_07_29\KN4\MR3-MR6`
- **写入方式**：追加写入（不覆盖已有内容），每条记录一行
- **执行时机**：每次OTA测试任务结束后，作为收尾步骤执行
- **原因**：方便后续追踪和查阅各项目的日志路径，避免遗漏或忘记路径

## 3.3 交互行为规则

- 有不确认或不确定的参数时，**先查模板**、**先查Skill**，如果模板和Skill中有明确规则，按规则执行，不要问用户
- 只有模板和Skill中都没有明确说明时，才询问用户确认
- 绝对不能凭主观判断擅自决定，不能自作主张改变模板结构（如减少条目数量、更改SN数量等）
- **典型错误**：看到模板连升有2个SN，却因为"觉得有3台手机"就改成3个，应先查模板严格按模板执行
- **规则优先级：模板 > Skill > 自己的判断**

## 3.4 注意事项

1. **空间要求**: 确保服务器有足够的存储空间（>=50G）
2. **权限**: 使用root用户登录，确保有足够的权限创建目录和复制文件
3. **网络**: 确保服务器可以访问共享存储 `10.205.101.xxx`
4. **命名规范**: 严格遵循文件夹命名规则，否则测试工具可能无法识别
5. **版本对应**: 确保Tcard编号与Version版本正确对应
6. **差分包确认**：确保基础版本升级目标版本的差分包正确
