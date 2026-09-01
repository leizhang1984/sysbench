# Azure OceanBase 三可用区测试环境与部署架构报告

> 报告日期：2026-09-01  
> 环境性质：测试环境  
> Azure 资源组：`oceanbase-disk-rg`  
> 当前阶段：测试用例 1、2、3 已完成并归档  
> I/O 故障注入状态：**已完成两次 30 秒 `/oblog` 和一次 30 秒 `/obdata` DM 挂起测试**

## 1. 部署架构

### 1.1 报告目的

本文档记录 Azure 上 OceanBase 三可用区测试环境的基础设施、网络、节点拓扑、存储、软件版本、数据库资源、监控、安全配置、基础验收，以及两次 `/oblog` 和一次 `/obdata` 短时 I/O 挂起测试的实测结果。

测试用例 1 在 `log_storage_warning_tolerance_time=5s` 时挂起 `observer01 /oblog`，观察到 LS Leader 转移；测试用例 2 将该集群参数动态调整到 `45s` 后挂起 `observer02 /oblog`，未观察到 Leader 转移，但业务仍出现显著停顿和错误；测试用例 3 将 `data_storage_warning_tolerance_time` 从 `5s` 调整到 `45s` 后挂起 `observer02 /obdata`，没有观察到 Leader 转移、业务停顿或错误。三次测试均使用可恢复的 Device Mapper 模型，未停止 Observer、未分离磁盘、未格式化文件系统。

### 1.2 环境概览

| 项目 | 配置 |
|---|---|
| Azure 订阅 ID | `166157a8-9ce9-400b-91c7-1d42482b83d6` |
| 资源组 | `oceanbase-disk-rg` |
| Azure 区域 | Germany West Central (`germanywestcentral`) |
| 可用区 | Zone 1、Zone 2、Zone 3 |
| VNet | `oceanbase-disk-vnet` |
| 子网 | `vm-subnet` |
| 子网 NSG | `oceanbase-disk-vmsubnet-nsg` |
| 操作系统镜像 | Rocky Linux 9.8，`resf:rockylinux-x86_64:9-base:9.8.20260525` |
| OceanBase 部署名称 | `oceanbase-test` |
| OceanBase 集群名称 | `obcluster` |
| 测试租户 | `obmysql`，MySQL 兼容模式 |
| 内部负载均衡地址 | `10.220.0.12:2883` |

VNet、子网和 NSG 是已有资源，OceanBase 基础设施通过 Bicep 复用这些资源。VM、NIC、数据盘、内部负载均衡器及安全规则由项目中的基础设施代码声明。

### 1.3 整体部署架构

#### 1.3.1 架构图

```mermaid
flowchart LR
    subgraph ClientLayer["客户端"]
        Client["obclient01<br/>10.220.0.11 · AZ1<br/>跳板机 / OBClient"]
    end

    subgraph AccessLayer["接入层"]
        direction LR
        ILB["Azure Standard ILB<br/>10.220.0.12:2883"]
        subgraph ProxyPool["OBProxy 4.3.5.0 高可用池"]
            direction TB
            P1["AZ1<br/>obproxy01<br/>10.220.0.7<br/>SQL 2883 · Metrics 2884"]
            P2["AZ2<br/>obproxy02<br/>10.220.0.8<br/>SQL 2883 · Metrics 2884"]
            P3["AZ3<br/>obproxy03<br/>10.220.0.9<br/>SQL 2883 · Metrics 2884"]
            P1 ~~~ P2 ~~~ P3
        end
        ILB -->|"TCP 2883<br/>健康探测与流量分发"| ProxyPool
    end

    subgraph DatabaseLayer["数据库层"]
        subgraph ObserverCluster["OceanBase 4.3.5.6 三副本集群"]
            direction TB
            O1["AZ1<br/>observer01<br/>10.220.0.4<br/>SQL 2881 · RPC 2882 · OBAgent"]
            O2["AZ2<br/>observer02<br/>10.220.0.5<br/>SQL 2881 · RPC 2882 · OBAgent"]
            O3["AZ3<br/>observer03<br/>10.220.0.6<br/>SQL 2881 · RPC 2882 · OBAgent"]
            O1 ~~~ O2 ~~~ O3
        end
    end

    subgraph OpsLayer["管理与监控"]
        Management["obd01<br/>10.220.0.10 · AZ1<br/>OBD 4.6.0<br/>Prometheus + Grafana"]
    end

    Client -->|"SQL 2883"| ILB
    ProxyPool -->|"SQL 2881<br/>任一 Observer"| ObserverCluster
    ProxyPool -.-|"SSH / OBD 管理"| Management
    ObserverCluster -.-|"SSH / OBD 管理<br/>OBAgent 8088/8089 监控"| Management

    classDef client fill:#CFE4FA,stroke:#0078D4,color:#000000,stroke-width:2px
    classDef access fill:#FFF4CE,stroke:#F7630C,color:#000000,stroke-width:2px
    classDef database fill:#DFF6DD,stroke:#107C10,color:#000000,stroke-width:2px
    classDef operations fill:#E8DAEF,stroke:#5C2D91,color:#000000,stroke-width:2px
    class Client client
    class ILB,P1,P2,P3 access
    class O1,O2,O3 database
    class Management operations
    style ProxyPool fill:#FFFCF2,stroke:#F7630C,stroke-width:2px
    style ObserverCluster fill:#F5FFF5,stroke:#107C10,stroke-width:2px
```

为避免展开 3 个 OBProxy 到 3 个 Observer 的 9 条 SQL 连线，以及 Observer 之间的 Paxos 全连接，图中按“高可用池”和“三副本集群”进行逻辑分组。实际环境中，每台 OBProxy 均可访问任一 Observer，三个 Observer 通过 2882/RPC 进行副本复制与共识通信。

#### 1.3.2 架构说明

环境共包含 8 台 Azure VM：

- 3 台 Observer 跨 Zone 1、2、3 部署，构成 OceanBase 三副本集群。
- 3 台 OBProxy 跨 Zone 1、2、3 部署，为客户端提供代理接入。
- 1 台 `obd01` 负责 OBD 集群管理，并承载 Prometheus 和 Grafana。
- 1 台 `obclient01` 作为跳板机和数据库测试客户端，是唯一配置公网 IP 的节点。
- Azure Standard Internal Load Balancer 将 `10.220.0.12:2883` 的客户端流量分发到 3 台 OBProxy。

数据库层采用多副本 Paxos 架构，不是固定的全局 Master/Slave。每个日志流（LS）独立选举 Leader，其余 FULL 副本为 Follower。Leader 可以在故障、选举或负载均衡后发生变化。

### 1.4 VM 节点配置

| VM | 角色 | 可用区 | VM 规格 | 私网 IP | 主要服务 |
|---|---|---:|---|---|---|
| `observer01` | Observer | 1 | `Standard_D8s_v6` | `10.220.0.4` | OceanBase、OBAgent |
| `observer02` | Observer | 2 | `Standard_D8s_v6` | `10.220.0.5` | OceanBase、OBAgent |
| `observer03` | Observer | 3 | `Standard_D8s_v6` | `10.220.0.6` | OceanBase、OBAgent |
| `obproxy01` | OBProxy | 1 | `Standard_D8s_v6` | `10.220.0.7` | OBProxy |
| `obproxy02` | OBProxy | 2 | `Standard_D8s_v6` | `10.220.0.8` | OBProxy |
| `obproxy03` | OBProxy | 3 | `Standard_D8s_v6` | `10.220.0.9` | OBProxy |
| `obd01` | 管理和监控 | 1 | `Standard_D4s_v6` | `10.220.0.10` | OBD、Prometheus、Grafana |
| `obclient01` | 跳板和测试客户端 | 1 | `Standard_D4s_v6` | `10.220.0.11` | OBClient |

所有 VM 使用 Rocky Linux 9.8 Marketplace 镜像。NIC 启用 Accelerated Networking。只有 `obclient01` 配置 Standard 静态公网 IP，其余节点仅使用私网地址。

2026-09-01 的已完成验收显示，8 台 VM 的 Azure provisioning state 均为 `Succeeded`。

### 1.5 Observer 存储架构

#### 1.5.1 每台 Observer 的磁盘配置

每台 Observer 配置 1 块 OS 盘和 3 块独立数据盘。

| 类型 | Azure 磁盘命名 | LUN | 容量 | SKU | IOPS | 吞吐 | Host Cache | 用途 |
|---|---|---:|---:|---|---:|---:|---|---|
| OS 盘 | `observer0x-osdisk` | — | 128 GiB | Premium SSD | 镜像默认 | 镜像默认 | ReadWrite | Rocky Linux 系统盘 |
| 数据盘 1 | `observer0x-datadisk01` | 1 | 1 TiB | Premium SSD v2 | 3000 | 125 MB/s | None | `/obdata` |
| 数据盘 2 | `observer0x-datadisk02` | 2 | 1 TiB | Premium SSD v2 | 3000 | 125 MB/s | None | `/oblog` |
| 数据盘 3 | `observer0x-datadisk03` | 3 | 1 TiB | Premium SSD v2 | 3000 | 125 MB/s | None | `/home/admin` |

其中 `observer0x` 分别对应 `observer01`、`observer02` 和 `observer03`。三台机器总计配置 9 块 1 TiB OceanBase 数据盘。

#### 1.5.2 Azure 托管磁盘属性

数据盘统一配置为：

- Azure SKU：`PremiumV2_LRS`
- 单盘容量：1024 GiB
- 单盘性能：3000 IOPS、125 MB/s
- 缓存模式：`None`
- Public Network Access：Disabled
- Network Access Policy：`DenyAll`
- VM 删除时的数据盘行为：`Detach`
- 数据盘与所属 VM 位于同一可用区

#### 1.5.3 Linux 文件系统与挂载

2026-09-01 对 Azure 来宾系统执行的只读检查显示，`observer01`、`observer02` 和 `observer03` 的 NVMe 设备与挂载结构一致：

| Azure 磁盘 | LUN | 挂载点 | 实际挂载源 | Linux NVMe 设备 | 文件系统 | 系统识别容量 | 状态 |
|---|---:|---|---|---|---|---:|---|
| OS 盘 | — | `/` | `/dev/nvme0n1p4` | `/dev/nvme0n1` | XFS | 126.9 GiB | 已挂载，读写 |
| 数据盘 1 | 1 | `/obdata` | `/dev/mapper/obdata-linear` | `/dev/nvme0n2` | XFS | 1023.5 GiB | 已挂载，DM `Active`，读写 |
| 数据盘 2 | 2 | `/oblog` | `/dev/mapper/oblog-linear` | `/dev/nvme0n3` | XFS | 1023.5 GiB | 已挂载，DM `Active`，读写 |
| 数据盘 3 | 3 | `/home/admin` | `/dev/nvme0n4` | `/dev/nvme0n4` | XFS | 1023.5 GiB | 已挂载，读写 |

OS 盘总容量为 128 GiB，其中 `/dev/nvme0n1p2` 是挂载到 `/boot/efi` 的 100 MiB VFAT 分区，`/dev/nvme0n1p3` 是挂载到 `/boot` 的 1000 MiB XFS 分区，根分区为 `/dev/nvme0n1p4`。

三个数据盘的实际存储路径为：

```text
/obdata    -> /dev/mapper/obdata-linear -> /dev/nvme0n2 -> Azure LUN 1
/oblog     -> /dev/mapper/oblog-linear  -> /dev/nvme0n3 -> Azure LUN 2
/home/admin -> /dev/nvme0n4                         -> Azure LUN 3
```

三台 Observer 上的 `obdata-linear` 和 `oblog-linear` 均为 `Active`；`obdata-dm.service` 与 `oblog-dm.service` 均为 `active`、`enabled`。`/home/admin` 通过文件系统 UUID 在 `/etc/fstab` 中持久化挂载。三处挂载均已通过 VM 重启后的独立检查。

### 1.6 OceanBase 软件版本

| 组件 | 版本 | 部署节点 |
|---|---|---|
| OceanBase CE | 4.3.5.6 | `observer01`、`observer02`、`observer03` |
| OBProxy CE | 4.3.5.0 | `obproxy01`、`obproxy02`、`obproxy03` |
| OBAgent | 4.2.4 | 3 台 Observer |
| OBD | 4.6.0 | `obd01` |
| Prometheus | 2.37.1 | `obd01` |
| Grafana | 7.5.17 | `obd01` |
| OBClient | 2.2.10 | `obd01`、`obclient01` |

OBD 使用 Linux 用户 `admin` 通过 Ed25519 SSH 密钥管理所有节点。OceanBase、OBProxy、OBAgent、Prometheus 和 Grafana 均由 OBD 部署和管理。

### 1.7 OceanBase 集群参数

#### 1.7.1 Observer 全局配置

| 参数 | 当前值 |
|---|---|
| OBD deployment | `oceanbase-test` |
| OceanBase appname | `obcluster` |
| Observer home | `/home/admin/observer` |
| 数据目录 | `/obdata` |
| redo/log 目录 | `/oblog` |
| SQL 端口 | 2881 |
| RPC 端口 | 2882 |
| 网卡 | `eth0` |
| `memory_limit` | 24G |
| `system_memory` | 6G |
| `datafile_size` | 256G |
| `log_disk_size` | 128G |
| `enable_syslog_wf` | false |
| `max_syslog_file_count` | 16 |

显式配置 `devname: eth0` 是为了适配 Azure Accelerated Networking。系统可能同时显示合成网卡和 VF 网卡，指定 `eth0` 可避免 OBD 在同一私网 IP 对应多个接口时无法确定网络设备。

Observer 还持久化了 OBD 启动检查要求的内核参数：

```text
vm.min_free_kbytes = 2097152
```

#### 1.7.2 三可用区配置

| Observer | Zone | SQL 地址 | RPC 地址 |
|---|---|---|---|
| `observer01` | `zone1` | `10.220.0.4:2881` | `10.220.0.4:2882` |
| `observer02` | `zone2` | `10.220.0.5:2881` | `10.220.0.5:2882` |
| `observer03` | `zone3` | `10.220.0.6:2881` | `10.220.0.6:2882` |

三个 Zone 均部署一个 FULL 副本。集群当前使用多数派协议提供高可用，同一时间只允许对一个 Observer 进行故障演练。

### 1.8 `obmysql` 租户配置

`obmysql` 是用于验证和后续故障测试的 MySQL 兼容租户。

#### 1.8.1 资源单元

| 配置 | 值 |
|---|---:|
| Unit 名称 | `obmysql_unit` |
| `MAX_CPU` | 4 |
| `MIN_CPU` | 2 |
| `MEMORY_SIZE` | 8G |
| `MAX_IOPS` | 10000 |
| `MIN_IOPS` | 1024 |
| `IOPS_WEIGHT` | 1 |
| `LOG_DISK_SIZE` | 32G |

#### 1.8.2 资源池与副本

| 配置 | 值 |
|---|---|
| Resource Pool | `obmysql_pool` |
| Unit | `obmysql_unit` |
| `UNIT_NUM` | 每个 Zone 1 个 |
| Zone List | `zone1`、`zone2`、`zone3` |
| 租户兼容模式 | MySQL |
| `PRIMARY_ZONE` | `RANDOM` |
| `ob_tcp_invited_nodes` | `%` |

`PRIMARY_ZONE=RANDOM` 表示日志流 Leader 可以分布在不同 Observer 上，不存在固定的全局主节点。

#### 1.8.3 2026-09-01 Leader 分布快照

以下只代表查询时刻，不是永久绑定关系：

| 租户 | LS | Leader | Followers |
|---|---:|---|---|
| `sys` | 1 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1001 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1002 | `observer02` | `observer01`、`observer03` |
| `obmysql` | 1003 | `observer03` | `observer01`、`observer02` |

后续 I/O 故障测试必须在注入前重新查询 `CDB_OB_LS_LOCATIONS`，按实时 Leader 选择目标节点，不应依赖此快照硬编码 Observer。

### 1.9 OBProxy 与内部负载均衡配置

#### 1.9.1 OBProxy 配置

| 节点 | 地址 | SQL 端口 | Prometheus 端口 | RPC 监听端口 |
|---|---|---:|---:|---:|
| `obproxy01` | `10.220.0.7` | 2883 | 2884 | 2885 |
| `obproxy02` | `10.220.0.8` | 2883 | 2884 | 2885 |
| `obproxy03` | `10.220.0.9` | 2883 | 2884 | 2885 |

#### 1.9.2 Internal Load Balancer

| 项目 | 配置 |
|---|---|
| 名称 | `oceanbase-obproxy-ilb` |
| SKU | Standard Regional |
| Frontend | `10.220.0.12` |
| 前端端口 | 2883/TCP |
| 后端端口 | 2883/TCP |
| 后端池 | 3 台 OBProxy NIC 的 `ipconfig1` |
| 健康探针 | TCP/2883 |
| 探针间隔 | 5 秒 |
| 不健康阈值 | 2 次 |
| TCP Reset | Enabled |
| Idle Timeout | 15 分钟 |

已执行的基础 HA 验证表明：临时停止 `obproxy01` 后，通过 ILB 的 SQL 请求仍可由其他 OBProxy 正常处理；恢复后 `obproxy01` 重新加入服务。

### 1.10 端口与网络安全配置

| 服务 | 端口 | 允许来源/用途 |
|---|---:|---|
| SSH | 22/TCP | 管理节点到所有私网节点；受限公网地址到 `obclient01` |
| Observer SQL | 2881/TCP | OBProxy、OBD 和测试客户端 |
| Observer RPC | 2882/TCP | Observer 之间的复制和共识通信 |
| OBShell | 2886/TCP | 管理与测试节点 |
| OBProxy SQL | 2883/TCP | VNet 客户端和 ILB |
| OBProxy metrics | 2884/TCP | OBD/Prometheus |
| OBProxy RPC | 2885/TCP | OBD 管理 |
| OBAgent monagent | 8088/TCP | Prometheus 抓取 |
| OBAgent mgragent | 8089/TCP | 管理通信 |
| Grafana | 3000/TCP | `obclient01` |
| Prometheus | 9090/TCP | `obclient01` |

NSG 在显式允许这些流量后，使用优先级 4095 的规则拒绝其他未声明的 VNet 入站流量。

### 1.11 监控配置

#### 1.11.1 OBAgent

OBAgent 4.2.4 部署在三个 Observer 上：

- monagent HTTP：8088
- mgragent HTTP：8089

#### 1.11.2 Prometheus

- 节点：`obd01`
- 地址：`http://10.220.0.10:9090`
- 版本：2.37.1
- 数据目录：`/home/admin/prometheus/data`

#### 1.11.3 Grafana

- 节点：`obd01`
- 地址：`http://10.220.0.10:3000/d/oceanbase`
- 版本：7.5.17

已完成的健康检查显示 Prometheus 和 Grafana 进程、监听端口和 HTTP 服务均正常。

### 1.12 凭据与敏感信息管理

- Azure VM 管理员密码使用 Bicep secure parameter 传递，不保存在仓库中。
- OceanBase root、OBProxy、OBAgent、监控、Grafana 和 `obmysql` 密码在 `obd01` 本地生成。
- 密码文件仅保存在 `/home/admin/.obd/oceanbase-test.secrets`。
- 密码文件和生成后的 OBD 配置权限均为 `0600`，归属 `admin`。
- 本报告不包含密码、私钥、完整认证连接命令或其他凭据。
- `obd cluster display` 可能打印密码；保存或共享其输出前必须脱敏。

### 1.13 已完成的基础验收

截至 2026-09-01，项目已完成以下基础验证：

| 验证项 | 结果 |
|---|---|
| 8 台 Azure VM provisioning state | `Succeeded` |
| 3 台 Observer | `ACTIVE` |
| OceanBase 版本 | 4.3.5.6 |
| 3 台 Observer SQL/RPC 端口 | 2881/2882 正常监听 |
| 3 台 Observer OBAgent | 8088/8089 正常监听 |
| 3 台 OBProxy | Active |
| OBProxy 端口 | 2883/2884/2885 正常监听 |
| Prometheus | Active、HTTP 可达 |
| Grafana | Active、HTTP 可达 |
| `/obdata`、`/oblog`、`/home/admin` | 三台 Observer 均已挂载 |
| `obmysql` 租户状态 | `NORMAL` |
| Observer SQL | 验证成功 |
| `obproxy01` SQL | 验证成功 |
| `obproxy02` SQL | 验证成功 |
| `obproxy03` SQL | 验证成功 |
| ILB `10.220.0.12:2883` SQL | 验证成功 |
| 单 OBProxy 故障下的 ILB 可用性 | 验证成功 |
| `nvme_core.io_timeout` | 三台均为 4294967295，已立即生效并通过滚动重启验证 |

### 1.14 后续 I/O 等待测试范围

> 本节记录测试用例 1 的设计边界。测试已于 2026-09-01 执行，实测结果见第 2 章。

#### 1.14.1 拟复现的问题

目标日志特征：

- `OB_ERR_TOO_MUCH_TIME (-4389)`
- `io result wait too long`
- READ、WRITE 或 SLOG I/O 等待约 6～11 秒
- I/O 最终完成：`io_ret_=0`、`fs_errno_=0`
- 目标 LS Leader 可能从受影响 Observer 切换到健康副本

#### 1.14.2 候选注入工具

| 工具 | 故障模型 | 本环境适用性 |
|---|---|---|
| `dm-delay` | 为 READ、WRITE、FLUSH 增加固定毫秒延迟 | 与慢 I/O 日志接近；本次未使用 |
| `dmsetup suspend/resume` | 在固定窗口内暂停设备 I/O，恢复后继续完成 | 测试用例 1 已使用预置的 `oblog-linear` |
| cgroup v2 `io.max` | 限制 IOPS/吞吐 | 风险较低，但不能精确控制单次 I/O 延迟 |
| `fio` 竞争 | 通过负载制造队列和长尾 | 不确定性高，不应直接操作 OceanBase 数据文件或裸盘 |
| `dm-flakey` | 返回 EIO、丢写或破坏数据 | 与当前日志不符，本测试禁止使用 |

#### 1.14.3 测试安全边界

后续执行前必须满足：

1. 同一时间只扰动一个 Observer。
2. 另外两个 FULL 副本必须健康且同步。
3. 注入前实时确认目标业务 LS Leader 所在节点。
4. 不对 `/home/admin` 注入 I/O 故障。
5. 不执行 `mkfs`、`xfs_repair`、磁盘 detach、磁盘删除或 VM 重建。
6. 不直接对 OceanBase 数据文件或裸数据盘运行破坏性 `fio`。
7. 在 OS 盘上预先注册独立的自动恢复 watchdog。
8. watchdog 未验证成功时禁止开始注入。
9. 业务负载必须通过 ILB/OBProxy 访问，持续记录成功率、延迟和错误码。
10. 测试完成后验证三副本恢复、租户 `NORMAL`、数据一致性以及 XFS/内核无错误。

#### 1.14.4 测试状态

| 阶段 | 状态 |
|---|---|
| 环境和架构记录 | 已完成 |
| 基础服务验收 | 已完成 |
| Device Mapper 预置 | 已完成并通过三台 VM 滚动重启验证 |
| 持续业务负载准备 | 已完成，32 张表、每表 100 万行 |
| I/O 故障注入 | 已完成，`observer01 /oblog` 挂起 30.025827 秒 |
| Leader 切换观测 | 已完成，1 秒级采样 |
| 恢复与一致性验证 | 已完成 |

## 2. 测试用例 1：`observer01 /oblog` 挂起 30 秒

### 2.1 测试目标与方法

测试目标是验证在持续 OLTP 读写负载下，`observer01` 的 redo/log 设备短时不完成 I/O 时：

1. OceanBase 是否进行 LS Leader 转移；
2. 客户端吞吐、尾延迟和错误如何变化；
3. 是否存在已确认提交事务丢失；
4. resume 后三副本是否恢复健康。

本次使用默认 `dmsetup suspend oblog-linear`，它会执行 Device Mapper 默认的文件系统锁定/flush 语义，因此属于**受控 DM I/O 挂起**，不完全等价于 Azure 物理磁盘突然停止响应。独立 systemd watchdog 在 OS 盘上运行，主流程中断时仍可恢复映射。

执行测试前，`observer01`、`observer02`、`observer03` 的 `nvme_core.io_timeout` 原始值均为 **30 秒**，且内核启动参数没有显式覆盖。按照本测试用例要求，三台节点均先将运行时值修改为 **4294967295**，并通过 `grubby` 写入全部内核启动项，使修改立即生效且重启后继续保留。随后逐台重启三台 Observer，确认 `/sys/module/nvme_core/parameters/io_timeout` 和 `/proc/cmdline` 均为 4294967295，再开始正式测试。

实际修改由 [scripts/28-set-nvme-timeout.sh](scripts/28-set-nvme-timeout.sh) 在 `obd01` 上统一执行。管理侧调用命令如下；脚本再以 `admin` 用户通过 SSH 连接三台 Observer，并在远端使用 `sudo bash` 执行修改：

```powershell
az vm run-command invoke `
    --subscription 166157a8-9ce9-400b-91c7-1d42482b83d6 `
    --resource-group oceanbase-disk-rg `
    --name obd01 `
    --command-id RunShellScript `
    --scripts '@D:\Work\GitHub\sysbench\oceanbase\scripts\28-set-nvme-timeout.sh' `
    --parameters '4294967295'
```

三台 Observer 上实际执行的核心 Linux 命令相同。第一条写入当前已加载的 `nvme_core` 模块参数，使新值立即生效；第二条先删除全部内核启动项中的旧参数，再为全部已安装内核写入新值：

```bash
timeout_value=4294967295
param=/sys/module/nvme_core/parameters/io_timeout

# 立即修改当前运行内核中的值
printf '%s' "$timeout_value" >"$param"
test "$(cat "$param")" = "$timeout_value"

# 持久化到所有已安装内核的启动参数
grubby --update-kernel=ALL \
    --remove-args='nvme_core.io_timeout' \
    --args="nvme_core.io_timeout=$timeout_value"

# 确认每个内核项都只包含目标配置
configured="$(grubby --info=ALL | grep -c "nvme_core.io_timeout=$timeout_value" || true)"
kernels="$(grubby --info=ALL | grep -c '^kernel=' || true)"
test "$kernels" -gt 0
test "$configured" -eq "$kernels"
```

脚本按以下固定清单逐台执行上述远端命令：

```text
observer01  10.220.0.4
observer02  10.220.0.5
observer03  10.220.0.6
```

修改后使用 [scripts/30-reboot-validate-observer.sh](scripts/30-reboot-validate-observer.sh) 逐台停止 Observer、重启 VM、验证配置，再通过 OBD 启动 Observer；只有集群重新恢复为三节点健康后才处理下一台。每台重启后的关键验证命令如下：

```bash
# 运行时值必须正确
test "$(cat /sys/module/nvme_core/parameters/io_timeout)" = '4294967295'

# 当前启动命令行必须携带持久化参数
cmdline_timeout="$(sed -n 's/.*nvme_core\.io_timeout=\([^ ]*\).*/\1/p' /proc/cmdline | head -1)"
test "$cmdline_timeout" = '4294967295'

# 同时确认 /oblog 的持久化 DM 映射已正常恢复
test "$(systemctl is-active oblog-dm.service)" = 'active'
test "$(dmsetup info -c --noheadings -o suspended oblog-linear | xargs)" = 'Not suspended'
```

该调整用于避免底层 NVMe 请求在 30 秒附近先触发驱动超时，从而让本用例主要观察 30 秒 DM suspend 对 OceanBase 的影响。DM suspend 位于 NVMe 设备之上，本身并不依赖 NVMe timeout；将该值设为 4294967295 也不等同于绝对“永不超时”。该配置在测试完成后按要求继续保留，代价是真实 NVMe 路径故障可能长时间不触发超时恢复。

### 2.2 测试参数

| 参数 | 实际值 |
|---|---|
| Run ID | `20260901T103636Z` |
| Sysbench | 1.0.20 |
| Workload | `oltp_read_write` |
| 访问路径 | `obclient01 -> 10.220.0.12:2883 -> ILB -> OBProxy -> OceanBase` |
| 数据规模 | 32 张表，每表 1,000,000 行，共 32,000,000 行 |
| 并发 | 50 线程 |
| 配置负载时长 | 300 秒 |
| 注入时点 | 负载启动约 60 秒后 |
| 注入目标 | `observer01 /dev/mapper/oblog-linear`，对应 `/oblog` |
| suspend 确认 | 2026-09-01 10:37:59.238602 UTC |
| resume 确认 | 2026-09-01 10:38:29.264429 UTC |
| 实际挂起时长 | 30.025827 秒 |
| 监控粒度 | 1 秒 |
| NVMe I/O timeout | 三台均为 4294967295 |

Prepare 前先校准一张 100 万行表，实际耗时 10 秒；随后完整 Prepare 32 张表并逐表执行精确行数校验，耗时 140 秒。正式注入前，32 张表分布如下：

| LS | Leader | Sysbench 表数 | Tablet 数 |
|---:|---|---:|---:|
| 1001 | `observer01` | 10 | 10 |
| 1002 | `observer02` | 11 | 11 |
| 1003 | `observer03` | 11 | 11 |

因此 `observer01` 在注入前确实承载 workload-bearing LS 1001，不需要人为迁移 Leader。

### 2.3 注入前 Leader/Follower

| 租户 | LS | Leader | Followers |
|---|---:|---|---|
| `sys` | 1 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1001 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1002 | `observer02` | `observer01`、`observer03` |
| `obmysql` | 1003 | `observer03` | `observer01`、`observer02` |

### 2.4 注入后 Leader/Follower

以下为 `/oblog` 处于挂起状态、相关 LS 完成 Failover 后且执行 resume 前的稳定角色快照：

| 租户 | LS | 注入后 Leader | 注入后 Followers | 相比注入前的变化 |
|---|---:|---|---|---|
| `sys` | 1 | `observer02` | `observer01`、`observer03` | Leader 从 `observer01` 切换到 `observer02` |
| `obmysql` | 1 | `observer02` | `observer01`、`observer03` | Leader 从 `observer01` 切换到 `observer02` |
| `obmysql` | 1001 | `observer02` | `observer01`、`observer03` | Leader 从 `observer01` 切换到 `observer02` |
| `obmysql` | 1002 | `observer02` | `observer01`、`observer03` | 无变化 |
| `obmysql` | 1003 | `observer03` | `observer01`、`observer02` | 无变化 |

注入前，`observer01` 同时承载 `sys` LS 1、`obmysql` LS 1 和 workload LS 1001 的 Leader。`/oblog` 挂起后，这三个 LS 分别在约 6.274～7.945 秒内将 Leader 转移到 `observer02`。`observer01` 并未退出集群，其三个副本角色由 Leader 降为 Follower；`observer03` 在这些 LS 中继续保持 Follower。

LS 1002 原本已由 `observer02` 领导，LS 1003 原本已由 `observer03` 领导，因此二者没有发生切换。Failover 完成后，`observer02` 在挂起窗口内临时同时承载 `sys` LS 1、`obmysql` LS 1、LS 1001 和 LS 1002 的 Leader。

执行 resume 后，`obmysql` LS 1 和 LS 1001 分别在约 1.305 秒和 6.427 秒后回到 `observer01`；`sys` LS 1 没有切回，测试结束后仍由 `observer02` 领导。因此“注入后快照”是挂起窗口中的角色状态，不等同于测试完成后的最终状态。

### 2.5 Leader 切换时间线

| UTC 时间 | LS | 事件 | 距 suspend 确认 |
|---|---|---|---:|
| 10:37:59.238602 | — | `observer01 /oblog` 确认为 `SUSPENDED` | 0 秒 |
| 10:38:05.512595 | `sys` LS 1 | `observer01 -> observer02` | 约 6.274 秒 |
| 10:38:07.183334 | `obmysql` LS 1 | `observer01 -> observer02` | 约 7.945 秒 |
| 10:38:07.183334 | `obmysql` LS 1001 | `observer01 -> observer02` | 约 7.945 秒 |
| 10:38:29.264429 | — | `/oblog` 确认为 `ACTIVE` | 30.026 秒 |
| 10:38:30.569911 | `obmysql` LS 1 | `observer02 -> observer01` | resume 后约 1.305 秒 |
| 10:38:34.659285 | `obmysql` LS 1001 | 一个采样周期未观测到 Leader | resume 后约 5.395 秒 |
| 10:38:35.691781 | `obmysql` LS 1001 | `observer02 -> observer01` | resume 后约 6.427 秒 |

`obmysql` LS 1002 始终由 `observer02` 领导，LS 1003 始终由 `observer03` 领导。`sys` LS 1 在测试结束后仍由 `observer02` 领导。

`observer01` 的 Observer PID、SQL 端口 2881 和 RPC 端口 2882 在整个挂起窗口的采样中始终存在。因此本次观察到的是 **LS Leader Failover**，不是 Observer 进程退出或 VM 故障转移。

### 2.6 Sysbench 业务影响

以下数据由前 300 个一秒 interval 样本聚合。由于 Sysbench 在结束阶段未输出标准最终汇总，事务数和错误数为 interval 聚合近似值。

| 阶段 | 样本 | Avg TPS | Avg QPS | Max p99 | Errors | Reconnects | 零 TPS 样本 |
|---|---:|---:|---:|---:|---:|---:|---:|
| suspend 前 | 60 | 2,098.889 | 41,987.127 | 167.44 ms | 0 | 0 | 0 |
| suspend 窗口 | 31 | 1,233.673 | 24,703.372 | 7,615.89 ms | 46 | 0 | 5 |
| resume 后至第 300 秒 | 209 | 1,894.859 | 37,897.135 | 802.05 ms | 0 | 0 | 0 |
| 完整 300 秒 | 300 | 1,867.342 | 37,351.778 | 7,615.89 ms | 46 | 0 | 5 |

完整窗口约完成 560,203 个事务。客户端在 10:38:00.245 至 10:38:04.245 UTC 出现连续 5 个零 TPS interval；随后两个 interval 分别报告 3 和 43 个错误。没有记录到重连。

上述业务影响与 workload LS 1001 的故障检测和 Leader 转移窗口高度吻合。`/oblog` 挂起后，发往 LS 1001 的事务首先等待日志 I/O；OceanBase 随后识别日志存储异常，并在 suspend 确认后约 7.945 秒完成 `observer01 -> observer02` 的 Leader 转移。零 TPS、错误和最高 7.616 秒 p99 均集中在这一阶段。影响并非仅来自选举动作本身，而是由日志 I/O 阻塞、存储异常检测、LS 选举、OBProxy 路由更新以及在途事务超时或回滚共同造成。整台 `observer01` 没有退出，发生的是 LS 级故障转移。

配置的 300 秒业务生成窗口到期后，Sysbench 仍有 41 个线程等待在途数据库调用。安全外层给予 30 秒退出宽限后，于第 330 秒终止进程，返回码为 124。第 300 秒后的 29 个零 TPS interval 不纳入业务性能统计；测试后确认活动 Sysbench 数据库会话为 0。该现象说明在 I/O 挂起恢复后，部分客户端调用的完成时间仍可显著超过业务负载窗口。

### 2.7 事务一致性

并行审计 canary 通过同一 ILB/OBProxy 路径提交唯一事务，并将客户端结果与恢复后的数据库记录进行集合比较：

| 指标 | 数量 |
|---|---:|
| SENT | 281 |
| ACKED | 280 |
| UNKNOWN | 1 |
| 数据库最终记录 | 280 |
| `ACKED - DB` | 0 |
| `DB - ACKED` | 0 |
| `UNKNOWN ∩ DB` | 0 |
| `SENT - DB` | 1 |

唯一 UNKNOWN 事务发生于 10:38:05.728733 UTC，客户端收到 `Transaction result is unknown`，恢复后数据库中不存在该事务。结论是：

- **未发现已确认提交事务丢失**，因为 280 个 ACKED 事务全部存在；
- 存在 1 个提交结果未知且最终未提交的事务；
- Sysbench 的 46 个错误反映业务失败，不等同于已提交数据丢失。

### 2.8 OceanBase 与内核日志

`observer01` 记录了 6 条 `OB_ERR_TOO_MUCH_TIME (-4389)` / `io result wait too long`：

- 均为 WRITE；
- `result_delay` 约 29.918～30.038 秒；
- 均为 `io_ret_=0`、`fs_errno_=0`；
- 全部集中在 resume 时刻附近。

这与“设备暂停后 I/O 最终成功完成”的故障模型一致。`observer02` 和 `observer03` 对应告警均为 0。三台 Observer 在测试窗口新增内核日志中均未匹配到 NVMe timeout/reset、I/O error 或 XFS error。

### 2.9 测试后三节点状态

| Observer | 最终状态 | `obmysql` Leader | Follower 角色 | `/oblog` |
|---|---|---|---|---|
| `observer01` | ACTIVE | LS 1、LS 1001 | LS 1002、LS 1003；`sys` LS 1 | DM `ACTIVE` |
| `observer02` | ACTIVE | LS 1002；`sys` LS 1 | LS 1、LS 1001、LS 1003 | DM `ACTIVE` |
| `observer03` | ACTIVE | LS 1003 | LS 1、LS 1001、LS 1002；`sys` LS 1 | DM `ACTIVE` |

最终每个 LS 均恢复三份 FULL 副本且只有一个 Leader，`obmysql` 和 `sys` 均为 `NORMAL`。三台 `nvme_core.io_timeout` 均保持 4294967295，并已通过内核启动参数持久化。

### 2.10 结论与限制

1. 30 秒 `/oblog` DM 挂起成功触发了 `observer01` 上 `sys`、`obmysql` 元数据 LS 和 workload LS 1001 的 Leader 转移，首次切换耗时约 6.3～7.9 秒。
2. 集群仍可处理其他 LS 的业务，但出现约 5 秒零 TPS、46 个 Sysbench 错误及 p99 最高 7.616 秒。
3. 未发现已确认提交事务丢失；存在一个最终未提交的 UNKNOWN 事务。
4. Observer 进程和端口没有退出，说明 OceanBase 能在存储路径阻塞时通过 LS 选举隔离受影响 Leader。
5. 默认 `dmsetup suspend` 的 flush/lock 语义与真实 Azure 设备层突然 hang 并不完全相同，结论只能代表本次受控模型。
6. 将 `nvme_core.io_timeout` 从 30 秒调整为 4294967295，**未能避免本次 `/oblog` 挂起引发的 LS Leader 转移**。故障由位于 NVMe 之上的 Device Mapper 层注入，测试期间没有出现内核 NVMe timeout 或 controller reset，但相关 LS 仍在 suspend 后约 6.274～7.945 秒完成 Leader 转移。因此，该参数对避免本次 DM suspend 模型下的故障转移无效；这一结论不能直接外推到真实 NVMe 超时、复位、链路中断或其他硬件故障。
7. `nvme_core.io_timeout=4294967295` 已按测试要求永久保留；真实 NVMe 路径故障可能因此长期不超时，这是持续运维风险。

本地摘要和时间线：

- [results/test-case-01/20260901T103636Z/summary.md](results/test-case-01/20260901T103636Z/summary.md)
- [results/test-case-01/20260901T103636Z/timeline.csv](results/test-case-01/20260901T103636Z/timeline.csv)

完整原始证据保存在 `obd01:/home/admin/oceanbase-test-results/20260901T103636Z`，包括 1 秒级 Leader/Server 时间线、Sysbench 原始 interval、审计集合、三台 Observer 的 iostat/vmstat/DM/内核/OceanBase 日志和文件校验清单。最终归档为 `obd01:/home/admin/oceanbase-test-results/oceanbase-test-case-01-20260901T103636Z.tar.gz`，大小 4,329,219 bytes，SHA-256 为 `0a9a531dbfb29d5e5e85938d5fe38067c1b0051be40a77e4fe4a75d05e5f096e`；归档内 `checksums.sha256` 覆盖 54 个证据文件且排除了自身。

## 3. 测试用例 2：`log_storage_warning_tolerance_time=45s` 时挂起 `observer02 /oblog` 30 秒

> 测试开始前，`observer01`、`observer02`、`observer03` 的 `nvme_core.io_timeout` 均已修改为 **4294967295**，修改已立即生效并持久化。

### 3.1 测试目标与方法

测试目标是验证将集群参数 `log_storage_warning_tolerance_time` 从 5 秒增加到 45 秒后，在持续 OLTP 读写期间将 `observer02` 的 redo/log Device Mapper 设备挂起 30 秒时：

1. `observer02` 承载的 LS Leader 是否仍会转移；
2. 保留原 Leader 对业务吞吐、尾延迟和错误的影响；
3. 是否存在已确认提交事务丢失；
4. resume 后三副本、DM 映射和参数是否保持预期状态。

修改参数前，使用 `root@sys` 登录任意一台 Observer，通过系统租户执行快速查询：

```sql
SHOW PARAMETERS LIKE 'log_storage_warning_tolerance_time';
```

确认当前值后执行修改：

```sql
ALTER SYSTEM SET log_storage_warning_tolerance_time='45s' SCOPE=BOTH;
```

其中，`SCOPE` 用于指定本次配置项修改的生效方式：

| `SCOPE` 值 | 含义 |
|---|---|
| `MEMORY` | 仅修改内存值，立即生效，但 OBServer 重启后失效；OceanBase 官方文档注明目前暂无配置项支持该方式 |
| `SPFILE` | 仅修改持久化配置表，当前运行值不变，OBServer 重启后生效 |
| `BOTH` | 同时修改内存值和持久化配置表，修改后立即生效，并且 OBServer 重启后仍然有效；这也是默认值 |

本语句没有指定 `SERVER` 或 `ZONE`，因此集群级配置项的修改作用于整个集群，而不只作用于本次故障注入目标 `observer02`。修改语句中的 `SCOPE=BOTH` 表示“同时修改内存值与持久化配置”；查询结果中的 `SCOPE=CLUSTER` 则表示该配置项属于“集群级配置项”，二者含义不同，并不矛盾。

修改后再次执行快速查询，并通过以下结构化查询确认三台 Observer 均已生效：

```sql
SHOW PARAMETERS LIKE 'log_storage_warning_tolerance_time';

SELECT SVR_IP, SVR_PORT, ZONE, VALUE, SCOPE, EDIT_LEVEL
FROM oceanbase.GV$OB_PARAMETERS
WHERE NAME = 'log_storage_warning_tolerance_time'
ORDER BY SVR_IP;
```

只有查询返回 3 行，且三行均为 `VALUE=45s`、`SCOPE=CLUSTER`、`EDIT_LEVEL=DYNAMIC_EFFECTIVE` 时，才允许启动测试。该值按要求在测试后继续保留。

本次复用测试用例 1 已准备的 32 张 Sysbench 表，不重新执行 Prepare。门禁逐表执行精确 `COUNT(*)`，确认每张表均为 1,000,000 行；同时确认三台 Observer ACTIVE、每个 LS 有三份 FULL 副本和一个 Leader、无残留 Sysbench 会话、三台 `/oblog` DM 映射 ACTIVE、三台 `nvme_core.io_timeout` 仍为 4294967295，以及 `observer02` 当前承载 workload-bearing Leader。

故障模型仍为默认 `dmsetup suspend oblog-linear`。目标节点本地 systemd watchdog 在 OS 盘上运行，管理节点还运行了独立外部恢复 supervisor；只有本地 watchdog 明确写入 ARMED 证据后才请求 suspend，实际挂起计时从 DM 状态确认为 `Suspended` 开始。

### 3.2 测试参数

| 参数 | 实际值 |
|---|---|
| Run ID | `20260901T115423Z` |
| Sysbench | 1.0.20 |
| Workload | `oltp_read_write` |
| 访问路径 | `obclient01 -> 10.220.0.12:2883 -> ILB -> OBProxy -> OceanBase` |
| 数据规模 | 32 张表，每表 1,000,000 行，共 32,000,000 行；复用既有数据 |
| 并发 | 50 线程 |
| 配置负载时长 | 180 秒 |
| 有效 interval 样本 | 180，overrun 为 0 |
| 注入时点 | 负载启动约 60 秒后 |
| 注入目标 | `observer02 /dev/mapper/oblog-linear`，对应 `/oblog` |
| suspend 确认 | 2026-09-01 12:02:13.284805 UTC |
| resume 确认 | 2026-09-01 12:02:43.326797 UTC |
| 实际挂起时长 | 30.041992 秒 |
| 监控粒度 | 1 秒 |
| `log_storage_warning_tolerance_time` | 修改前 `5s`；测试中及测试后 `45s` |
| NVMe I/O timeout | 三台均为 4294967295 |

注入前 workload 分布没有变化：LS 1001 由 `observer01` 领导，包含 10 张表；LS 1002 由 `observer02` 领导，包含 11 张表；LS 1003 由 `observer03` 领导，包含 11 张表。因此目标 `observer02` 确实承载 11 张 Sysbench 表所在的 workload LS 1002。

### 3.3 注入前 Leader/Follower

| 租户 | LS | Leader | Followers |
|---|---:|---|---|
| `sys` | 1 | `observer02` | `observer01`、`observer03` |
| `obmysql` | 1 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1001 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1002 | `observer02` | `observer01`、`observer03` |
| `obmysql` | 1003 | `observer03` | `observer01`、`observer02` |

注入前，`observer02` 同时承载 `sys` LS 1 和 workload LS 1002 的 Leader，满足“目标节点必须具有 workload-bearing Leader”的硬门禁。

### 3.4 注入后 Leader/Follower

挂起期间的角色快照与注入前完全相同：

| 租户 | LS | 挂起期间 Leader | 挂起期间 Followers | 相比注入前的变化 |
|---|---:|---|---|---|
| `sys` | 1 | `observer02` | `observer01`、`observer03` | 无变化 |
| `obmysql` | 1 | `observer01` | `observer02`、`observer03` | 无变化 |
| `obmysql` | 1001 | `observer01` | `observer02`、`observer03` | 无变化 |
| `obmysql` | 1002 | `observer02` | `observer01`、`observer03` | 无变化 |
| `obmysql` | 1003 | `observer03` | `observer01`、`observer02` | 无变化 |

resume 后和最终校验时的 Leader/Follower 也与上表一致。1 秒级时间线没有任何 Leader 地址变化，所有 LS 的无 Leader 样本均为 0，Leader 查询错误为 0。也就是说，在本次 30 秒挂起窗口内，`log_storage_warning_tolerance_time=45s` 确实使 `observer02` 上的两个 Leader 保持原位，没有进行测试用例 1 中观察到的 Failover。

### 3.5 Leader 与故障注入时间线

| UTC 时间 | 事件 | 结果 |
|---|---|---|
| 12:01:10.465497 | Leader 监控开始 | `sys` LS 1 和 `obmysql` LS 1002 由 `observer02` 领导 |
| 12:01:11.396507 | Sysbench 负载开始 | 50 线程、180 秒 |
| 12:02:12.245122 | 本地 watchdog ARMED | OS 盘上的独立恢复路径就绪 |
| 12:02:13.248195 | 发出 suspend 请求 | 目标为 `observer02 oblog-linear` |
| 12:02:13.284805 | DM 确认为 `SUSPENDED` | 挂起计时开始 |
| 12:02:13～12:02:43 | 1 秒级 Leader 观测 | 所有 LS 均无 Leader 切换，也无无 Leader 样本 |
| 12:02:43.287137 | 发出 resume 请求 | 30 秒计划窗口结束 |
| 12:02:43.326797 | DM 确认为 `ACTIVE` | 实际挂起 30.041992 秒 |
| 12:04:11.879900 | Sysbench 结束 | `SYSBENCH_RC=0` |
| 12:04:32.109096 | 编排完成 | 集群连续三个样本稳定，证据收集完成 |
| 12:34:45.120913 | 最终独立校验 | 3 个 ACTIVE Server、坏 LS 为 0、参数三节点均为 `45s` |

`observer02` 的 Observer PID、SQL 端口 2881 和 RPC 端口 2882 在挂起期间始终存在。本地 watchdog 在正常 resume 后自动解除，外部 supervisor 未执行紧急恢复。

### 3.6 Sysbench 业务影响

以下数据由完整的 180 个一秒 interval 样本聚合：

| 阶段 | 样本 | Avg TPS | Avg QPS | Max p99 | Errors | Reconnects | 零 TPS 样本 |
|---|---:|---:|---:|---:|---:|---:|---:|
| suspend 前 | 61 | 1,774.827 | 35,507.406 | 1,069.86 ms | 0 | 0 | 0 |
| suspend 窗口 | 30 | 52.422 | 1,115.573 | 25,911.33 ms | 100 | 0 | 21 |
| resume 后 | 89 | 1,978.044 | 39,558.364 | 29,926.15 ms | 1 | 0 | 0 |
| 完整 180 秒 | 180 | 1,588.239 | 31,778.407 | 29,926.15 ms | 101 | 0 | 21 |

完整窗口约完成 285,882.97 个事务。第一个零 TPS interval 出现在 12:02:14.497222 UTC，即 suspend 确认后的下一个采样周期；挂起窗口共有 21 个零 TPS 样本。第一个错误 interval 出现在 12:02:23.497318 UTC。resume 后首个 interval 仍包含 1 个错误且 p99 达到全程最高的 29,926.15 ms，反映挂起期间阻塞的在途请求在设备恢复后才完成或失败。全程没有重连，50 个线程保持不变。

45 秒容忍时间避免了 30 秒挂起触发 Leader 转移，但业务并未因此保持可用。由于 LS 1002 Leader 被保留在日志设备暂停的 `observer02` 上，涉及该 LS 的事务持续等待；本次表现为挂起窗口 Avg TPS 仅为基线的约 3%、显著尾延迟、100 个窗口内错误和 21 个零 TPS 样本。

与测试用例 1 相比，本次没有 Failover，但零 TPS 样本和错误更多。两次测试的目标节点、负载总时长及当时 Leader 分布不同，因此不能把差异作为严格 A/B 性能结论；可以确认的是，45 秒配置在本次受控模型中将行为从“约 6～8 秒后转移 Leader”改变为“30 秒内保留 Leader 并等待存储恢复”。

### 3.7 事务一致性

| 指标 | 数量 |
|---|---:|
| SENT | 172 |
| ACKED | 172 |
| UNKNOWN | 0 |
| 数据库最终记录 | 172 |
| `ACKED - DB` | 0 |
| `DB - ACKED` | 0 |
| `UNKNOWN ∩ DB` | 0 |
| `SENT - DB` | 0 |

172 个 canary 事务全部得到 ACK，且恢复后的数据库中全部存在。没有 UNKNOWN 事务，也没有客户端集合与数据库集合不一致。因此本次**未发现已确认提交事务丢失，也未发现提交结果未知事务**。Sysbench 报告的 101 个业务错误不等同于已确认提交数据丢失。

### 3.8 OceanBase 与内核日志

`observer02` 记录了 6 条 `OB_ERR_TOO_MUCH_TIME (-4389)` / `io result wait too long`：

- 均为 WRITE；
- `result_delay` 约 29.931～30.032 秒；
- 涉及日志中记录的 tenant ID 1、1001 和 1002；
- 均为 `io_ret_=0`、`fs_errno_=0`；
- 全部集中在 resume 时刻附近。

这表明被暂停的日志写请求在设备恢复后最终成功完成。`observer01` 和 `observer03` 对应告警均为 0。三台 Observer 的新增内核日志均未匹配到 NVMe timeout/reset、I/O error、Device Mapper error 或 XFS error。

### 3.9 测试后三节点状态

| Observer | 最终状态 | `obmysql` Leader | Follower 角色 | `/oblog` | 参数 |
|---|---|---|---|---|---|
| `observer01` | ACTIVE | LS 1、LS 1001 | LS 1002、LS 1003；`sys` LS 1 | DM `ACTIVE` | `45s` |
| `observer02` | ACTIVE | LS 1002；`sys` LS 1 | LS 1、LS 1001、LS 1003 | DM `ACTIVE` | `45s` |
| `observer03` | ACTIVE | LS 1003 | LS 1、LS 1001、LS 1002；`sys` LS 1 | DM `ACTIVE` | `45s` |

最终 3 个 Server 均为 ACTIVE，每个 LS 均为三份 FULL 副本且恰有一个 Leader，`obmysql` 状态为 `NORMAL`，坏 LS 数为 0，活动 Sysbench 会话为 0。三台 Observer 进程、2881/2882 监听、DM 映射均正常，`nvme_core.io_timeout` 仍为 4294967295。`log_storage_warning_tolerance_time` 在三台均为 `45s`、`CLUSTER`、`DYNAMIC_EFFECTIVE`，未恢复为 5 秒。

### 3.10 结论与限制

1. `log_storage_warning_tolerance_time=45s` 在本次 30.041992 秒 `/oblog` 默认 DM suspend 中避免了 LS Leader 转移；`observer02` 上的 `sys` LS 1 和 workload LS 1002 全程保持 Leader。
2. 避免 Failover 不等于业务无影响。挂起窗口 Avg TPS 降至 52.422，出现 21 个零 TPS 样本、100 个窗口内错误，完整测试最高 p99 达 29.926 秒。
3. 未发现已确认提交事务丢失或提交结果未知事务；172 个 ACKED canary 全部存在于数据库。
4. 6 个约 30 秒的日志 WRITE 最终均成功，三台没有 NVMe、XFS 或 Device Mapper 内核错误；resume 后集群和业务恢复。
5. 与 5 秒配置下的测试用例 1 相比，本次实测说明增大容忍时间会延后存储异常触发，使短于阈值的挂起不发生 Failover，但代价是受影响 Leader 可能更长时间阻塞业务。参数选择应在快速故障转移与容忍短时存储抖动之间权衡。
6. 默认 `dmsetup suspend` 具有文件系统锁定/flush 语义，不完全等价于 Azure 物理磁盘突然无响应；本结论只适用于本次受控模型。
7. 本次只有一次运行，且与测试用例 1 的目标节点和总时长不同，不应将两次性能差异外推为通用定量结论。
8. `log_storage_warning_tolerance_time=45s` 已按要求保留；真实持续存储故障的 Leader 转移可能因此延后，这是需要持续评估的可用性风险。

本地摘要和时间线：

- [results/test-case-02/20260901T115423Z/summary.md](results/test-case-02/20260901T115423Z/summary.md)
- [results/test-case-02/20260901T115423Z/timeline.csv](results/test-case-02/20260901T115423Z/timeline.csv)

完整原始证据保存在 `obd01:/home/admin/oceanbase-test-results/20260901T115423Z`，包括参数修改前后快照、1 秒级 Leader/Server 时间线、三阶段角色快照、Sysbench 原始 interval、canary 审计集合、三台 Observer 的 iostat/vmstat/DM/内核/OceanBase 日志和校验清单。最终归档为 `obd01:/home/admin/oceanbase-test-results/oceanbase-test-case-02-20260901T115423Z.tar.gz`，大小 4,133,977 bytes，SHA-256 为 `44dedc0a7facb684c5af19f7cb1ca1c985301610b3883586dd2f5d255afe886c`；归档内 `checksums.sha256` 覆盖 62 个证据文件且排除了自身。

## 4. 测试用例 3：`data_storage_warning_tolerance_time=45s` 时挂起 `observer02 /obdata` 30 秒

> 测试开始前，三台 Observer 的 `/obdata` 均已通过持久化 `obdata-linear` 映射挂载，`nvme_core.io_timeout` 均为 **4294967295**；`log_storage_warning_tolerance_time` 保持 **45s**。

### 4.1 测试目标与方法

测试目标是验证将集群参数 `data_storage_warning_tolerance_time` 从 5 秒增加到 45 秒后，在持续 OLTP 读写期间将承载最多 workload 数据的 Observer 数据设备挂起 30 秒时：

1. 目标节点承载的 LS Leader 是否转移；
2. 数据设备暂停对业务吞吐、尾延迟和错误的影响；
3. 是否存在已确认提交事务丢失；
4. resume 后三副本、DM 映射和参数是否保持预期状态。

`data_storage_warning_tolerance_time` 是集群级配置项，用于控制数据盘状态被设为 `WARNING` 前可容忍的异常时长。OceanBase 4.x 官方定义的默认值为 `5s`，取值范围为 `[1s, 300s]`。本次没有仅凭文档认定运行值，而是使用 `root@sys` 登录任意一台 Observer，通过系统租户执行以下查询，读取三台 Observer 的当前值和默认值：

```sql
SHOW PARAMETERS LIKE 'data_storage_warning_tolerance_time';

SELECT SVR_IP,
       SVR_PORT,
       ZONE,
       NAME,
       VALUE,
       DEFAULT_VALUE,
       ISDEFAULT,
       SCOPE,
       EDIT_LEVEL
FROM oceanbase.GV$OB_PARAMETERS
WHERE NAME = 'data_storage_warning_tolerance_time'
ORDER BY SVR_IP;
```

其中，`DEFAULT_VALUE` 用于读取 OceanBase 定义的默认值，`VALUE` 是各 Observer 当前实际使用的值，`ISDEFAULT` 用于判断当前值是否仍为默认配置。修改前快照返回 3 行，三台 Observer 的 `VALUE` 均为 `5s`，与官方默认值一致；该快照保存为 `data-storage-warning-before.tsv`。

确认修改前状态后，执行以下语句将容忍时间修改为 45 秒：

```sql
ALTER SYSTEM SET data_storage_warning_tolerance_time='45s' SCOPE=BOTH;
```

这里的 `SCOPE=BOTH` 与 3.1 节含义相同：同时修改内存值和持久化配置，因此立即生效，并在 OBServer 重启后继续保留。该语句没有指定 `SERVER` 或 `ZONE`，所以修改作用于整个集群。

修改脚本随后最多检查 30 次、每次间隔 1 秒，并重复执行以下查询：

```sql
SELECT SVR_IP, SVR_PORT, ZONE, VALUE, SCOPE, EDIT_LEVEL
FROM oceanbase.GV$OB_PARAMETERS
WHERE NAME = 'data_storage_warning_tolerance_time'
ORDER BY SVR_IP;
```

只有查询返回 3 行，且三行均为 `VALUE=45s`、`SCOPE=CLUSTER`、`EDIT_LEVEL=DYNAMIC_EFFECTIVE` 时，才允许启动测试。修改后快照保存为 `data-storage-warning-after.tsv`。其中修改语句的 `SCOPE=BOTH` 表示修改的生效方式，查询结果的 `SCOPE=CLUSTER` 表示该参数属于集群级配置项，二者含义不同。该值按要求在测试后未恢复，最终仍为 `45s`；`log_storage_warning_tolerance_time` 没有修改，全程保持 `45s`。

本次复用既有 32 张 Sysbench 表，不重新 Prepare。硬门禁逐表确认每张恰好 1,000,000 行，同时确认三台 Observer ACTIVE、每个 LS 有三份 FULL 副本和一个 Leader、无残留 Sysbench 会话、三台 `/obdata` 与 `/oblog` DM 映射 Active、三台 `nvme_core.io_timeout` 为 4294967295。

目标节点不硬编码。门禁按实时 workload 表数和 tablet 数排序，在并列节点间使用确定性顺序，最终选择 `observer02`。故障模型为默认 `dmsetup suspend obdata-linear`。目标节点本地 systemd watchdog 位于 OS 盘，`obd01` 同时运行外部恢复 supervisor；只有本地 watchdog 明确 ARMED 后才允许 suspend，实际挂起时间从 DM 状态确认为 `Suspended` 开始。

### 4.2 测试参数

| 参数 | 实际值 |
|---|---|
| Run ID | `20260901T140304Z` |
| Sysbench | 1.0.20 |
| Workload | `oltp_read_write` |
| 访问路径 | `obclient01 -> 10.220.0.12:2883 -> ILB -> OBProxy -> OceanBase` |
| 数据规模 | 32 张表，每表 1,000,000 行，共 32,000,000 行；复用既有数据 |
| 并发 | 50 线程 |
| 配置负载时长 | 180 秒 |
| 有效 interval 样本 | 180，overrun 为 0 |
| 注入时点 | 负载启动约 60 秒后 |
| 注入目标 | `observer02 /dev/mapper/obdata-linear`，对应 `/obdata` |
| suspend 确认 | 2026-09-01 14:06:22.994331 UTC |
| resume 确认 | 2026-09-01 14:06:53.062087 UTC |
| 实际挂起时长 | 30.067756 秒 |
| DM Suspended 状态样本 | 29 |
| 监控粒度 | 1 秒 |
| `data_storage_warning_tolerance_time` | 修改前 `5s`；测试中及测试后 `45s` |
| `log_storage_warning_tolerance_time` | 全程 `45s` |
| NVMe I/O timeout | 三台均为 4294967295 |

实时目标排名如下：

| 排名 | Observer | workload 表数 | tablet 数 | 全部 Leader 数 |
|---:|---|---:|---:|---:|
| 1 | `observer02` | 11 | 11 | 1 |
| 2 | `observer03` | 11 | 11 | 1 |
| 3 | `observer01` | 10 | 10 | 3 |

`observer02` 和 `observer03` 的 workload 数据量并列，确定性排序选择 `observer02`。注入前，`observer02` 承载包含 11 张 Sysbench 表的 workload LS 1002 Leader，满足“目标节点承载最多 workload 数据且具有 workload-bearing Leader”的门禁。

### 4.3 注入前 Leader/Follower

| 租户 | LS | Leader | Followers |
|---|---:|---|---|
| `sys` | 1 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1001 | `observer01` | `observer02`、`observer03` |
| `obmysql` | 1002 | `observer02` | `observer01`、`observer03` |
| `obmysql` | 1003 | `observer03` | `observer01`、`observer02` |

### 4.4 注入后 Leader/Follower

挂起期间、resume 后和最终校验时的角色均与注入前一致：

| 租户 | LS | 挂起期间 Leader | 挂起期间 Followers | 相比注入前的变化 |
|---|---:|---|---|---|
| `sys` | 1 | `observer01` | `observer02`、`observer03` | 无变化 |
| `obmysql` | 1 | `observer01` | `observer02`、`observer03` | 无变化 |
| `obmysql` | 1001 | `observer01` | `observer02`、`observer03` | 无变化 |
| `obmysql` | 1002 | `observer02` | `observer01`、`observer03` | 无变化 |
| `obmysql` | 1003 | `observer03` | `observer01`、`observer02` | 无变化 |

180 秒负载期间的 1 秒级 Leader 时间线没有记录任何 Leader 地址变化，Leader 查询错误为 0，也没有无 Leader 样本。`observer02` 上的 workload LS 1002 在 `/obdata` 挂起期间继续由本机领导。

### 4.5 Leader 与故障注入时间线

| UTC 时间 | 事件 | 结果 |
|---|---|---|
| 14:04:26.468379 | 参数修改完成 | 三节点 `data_storage_warning_tolerance_time` 从 `5s` 收敛到 `45s` |
| 14:05:20.530791 | Leader 监控开始 | `observer02` 领导 `obmysql` LS 1002 |
| 14:05:21.102075 | 外部 supervisor ARMED | `obd01` 上的独立恢复路径就绪 |
| 14:05:21.450777 | Sysbench 负载开始 | 50 线程、180 秒 |
| 14:06:21.949138 | 本地 watchdog ARMED | OS 盘上的独立恢复路径就绪 |
| 14:06:22.952843 | 发出 suspend 请求 | 目标为 `observer02 obdata-linear` |
| 14:06:22.994331 | DM 确认为 `Suspended` | 挂起计时开始 |
| 14:06:22～14:06:53 | 1 秒级 Leader 观测 | 所有 LS 均无 Leader 切换或无 Leader 样本 |
| 14:06:52.997948 | 发出 resume 请求 | 30 秒计划窗口结束 |
| 14:06:53.002750 | OceanBase I/O 等待告警 | 4 KiB READ 等待约 9.799 秒后成功完成 |
| 14:06:53.062087 | DM 确认为 `Active` | 实际挂起 30.067756 秒 |
| 14:06:53.499509 | 本地 watchdog 解除 | 正常恢复路径已确认设备 Active |
| 14:08:21.819532 | Sysbench 结束 | `SYSBENCH_RC=0`，canary 最终查询成功 |
| 14:08:28.560823 | 外部 supervisor 停止 | 未执行紧急 resume |
| 14:08:39.149496 | 编排完成 | 集群连续三个样本稳定，证据收集完成 |
| 14:16:15.717096 | 最终独立校验 | 3 个 ACTIVE Server、坏 LS 为 0、两个存储容忍参数均为 `45s` |

目标节点监控在整个采样窗口中没有出现 Observer PID 缺失，也没有 SQL 2881 或 RPC 2882 监听为零的样本。因此本次观察到的是数据设备短时阻塞，不是 Observer 进程退出或节点失联。

### 4.6 Sysbench 业务影响

以下数据由完整的 180 个一秒 interval 样本聚合：

| 阶段 | 样本 | Avg TPS | Avg QPS | Max p99 | Errors | Reconnects | 零 TPS 样本 |
|---|---:|---:|---:|---:|---:|---:|---:|
| suspend 前 | 61 | 1,963.861 | 39,286.642 | 137.35 ms | 0 | 0 | 0 |
| suspend 窗口 | 30 | 1,991.082 | 39,824.718 | 114.72 ms | 0 | 0 | 0 |
| resume 后 | 89 | 1,893.723 | 37,873.241 | 960.30 ms | 0 | 0 | 0 |
| 完整 180 秒 | 180 | 1,933.719 | 38,677.473 | 960.30 ms | 0 | 0 | 0 |

完整窗口约完成 348,069.36 个事务。挂起窗口 Avg TPS 和 Avg QPS 没有下降，最高 p99 为 114.72 ms，未出现错误、重连或零 TPS 样本。本次没有观察到测试用例 1、2 在 `/oblog` 挂起期间出现的业务停顿。

resume 后阶段的最高 p99 为 960.30 ms，阶段平均吞吐略低于挂起前，但没有错误或零 TPS。由于该峰值来自单次测试的阶段最大值，现有证据不能把它确定归因于 resume，也不能据此推断 `/obdata` 挂起必然无业务影响。此次结果只说明在当前数据集、缓存状态和受控 DM 模型下，没有观察到明显的前台业务中断。

### 4.7 事务一致性

| 指标 | 数量 |
|---|---:|
| SENT | 172 |
| ACKED | 172 |
| UNKNOWN | 0 |
| 数据库最终记录 | 172 |
| `ACKED - DB` | 0 |
| `DB - ACKED` | 0 |
| `UNKNOWN ∩ DB` | 0 |
| `SENT - DB` | 0 |

172 个 canary 事务全部得到 ACK，且恢复后的数据库中全部存在。没有 UNKNOWN 事务，也没有客户端集合与数据库集合不一致。因此本次**未发现已确认提交事务丢失，也未发现提交结果未知事务**。

### 4.8 OceanBase 与内核日志

分析脚本在 `observer02` 的测试窗口日志中找到 1 条 `io result wait too long` / `OB_ERR_TOO_MUCH_TIME (-4389)` 告警：

- I/O 模式为 READ；
- `result_delay=9,798,639` 微秒，约 9.799 秒；
- `complete_size=4096`；
- 最终 `io_ret_=0`、`fs_errno_=0`。

`observer01` 和 `observer03` 对应计数为 0。与测试用例 1、2 的 `/oblog` 挂起不同，本次没有出现 6 条约 30 秒日志 WRITE 等待告警，也没有伴随可观测的业务错误或 Leader 转移。

三台 Observer 的新增内核日志均未匹配到 NVMe timeout/reset、I/O error、Device Mapper error 或 XFS error。该现象与“DM 设备恢复后继续服务、底层 NVMe 未发生超时或控制器复位”的受控故障模型一致。

### 4.9 测试后三节点状态

| Observer | 最终状态 | `obmysql` Leader | `/obdata` | `/oblog` | 数据/日志容忍参数 |
|---|---|---|---|---|---|
| `observer01` | ACTIVE | LS 1、LS 1001 | DM `Active` | DM `Active` | `45s` / `45s` |
| `observer02` | ACTIVE | LS 1002 | DM `Active` | DM `Active` | `45s` / `45s` |
| `observer03` | ACTIVE | LS 1003 | DM `Active` | DM `Active` | `45s` / `45s` |

最终 3 个 Server 均为 ACTIVE，每个 LS 均为三份 FULL 副本且恰有一个 Leader，`obmysql` 状态为 `NORMAL`，坏 LS 数为 0，活动 Sysbench 会话为 0。三台 Observer 进程、2881/2882 监听和两个 DM 映射均正常，`/obdata` 的实际挂载源均为 `/dev/mapper/obdata-linear`，`nvme_core.io_timeout` 仍为 4294967295。

`data_storage_warning_tolerance_time` 和 `log_storage_warning_tolerance_time` 在三台均为 `45s`、`CLUSTER`、`DYNAMIC_EFFECTIVE`。数据容忍参数没有恢复为 5 秒。

### 4.10 结论与限制

1. `data_storage_warning_tolerance_time=45s` 时，本次 30.067756 秒 `/obdata` 默认 DM suspend 没有触发 LS Leader 转移；目标 `observer02` 的 workload LS 1002 全程保持 Leader。
2. 本次挂起窗口未观察到前台业务中断：Avg TPS 为 1,991.082，错误、重连和零 TPS 样本均为 0，窗口最高 p99 为 114.72 ms。
3. 未发现已确认提交事务丢失或提交结果未知事务；172 个 ACKED canary 全部存在于数据库。
4. 目标节点有 1 条约 9.799 秒且最终成功的 OceanBase READ 长等待告警，三台没有匹配的 NVMe、XFS 或 Device Mapper 内核错误；resume 后集群和业务保持健康。
5. 同样是 30 秒 DM suspend，`/obdata` 与 `/oblog` 在这三次实测中的前台影响明显不同，但这不是严格 A/B 对比。测试时间、缓存状态、目标节点和参数均不完全相同，不能将差异外推为 OceanBase 数据盘故障的一般性能结论。
6. 默认 `dmsetup suspend` 具有文件系统 freeze/flush 语义，不完全等价于 Azure 物理磁盘突然无响应。当前工作集可能由缓存服务，数据盘后台 I/O 行为也不同于 redo/log 同步路径，因此单次无明显业务影响不代表真实数据盘故障无风险。
7. `data_storage_warning_tolerance_time=45s` 已按要求保留；真实持续数据存储故障的异常处理可能因此延后，需要结合更多故障模型和重复测试继续评估。

本地摘要和时间线：

- [results/test-case-03/20260901T140304Z/summary.md](results/test-case-03/20260901T140304Z/summary.md)
- [results/test-case-03/20260901T140304Z/timeline.csv](results/test-case-03/20260901T140304Z/timeline.csv)

完整原始证据保存在 `obd01:/home/admin/oceanbase-test-results/20260901T140304Z`，包括参数修改前后快照、动态目标排名、1 秒级 Leader/Server 时间线、三阶段角色快照、Sysbench 原始 interval、canary 审计集合、三台 Observer 的 iostat/vmstat/DM/内核/OceanBase 日志和校验清单。最终归档为 `obd01:/home/admin/oceanbase-test-results/oceanbase-test-case-03-20260901T140304Z.tar.gz`，大小 3,405,527 bytes，SHA-256 为 `de0b262f59a81ba370622df38ef9b0dbc05a3f85433581477134c85d4c9eaf49`；归档内 `checksums.sha256` 覆盖 76 个证据文件且排除了自身。

## 5. 配置与证据来源

- [config/inventory.psd1](config/inventory.psd1)：订阅、资源组、节点、IP、Zone、版本和磁盘清单。
- [config/oceanbase.template.yaml](config/oceanbase.template.yaml)：OceanBase、OBProxy、OBAgent、Prometheus 和 Grafana 配置。
- [infra/main.bicep](infra/main.bicep)：VNet 引用、NSG、内部负载均衡器和八节点拓扑。
- [infra/modules/vm.bicep](infra/modules/vm.bicep)：VM、NIC、OS 盘和数据盘定义。
- [scripts/11-init-observer-disks.sh](scripts/11-init-observer-disks.sh)：Azure LUN 发现、XFS 初始化和 UUID 挂载逻辑。
- [scripts/12-prepare-hosts.sh](scripts/12-prepare-hosts.sh)：Rocky Linux 主机基线和内核参数。
- [scripts/24-deploy-oceanbase.sh](scripts/24-deploy-oceanbase.sh)：OBD 组件部署和凭据生成逻辑。
- [scripts/25-check-oceanbase-status.ps1](scripts/25-check-oceanbase-status.ps1)：八节点并行状态检查。
- [scripts/26-configure-tenant-client.sh](scripts/26-configure-tenant-client.sh)：OBClient、资源单元、资源池、租户和 SQL 入口验证。
- [scripts/39-validate-test-case-02-gates.sh](scripts/39-validate-test-case-02-gates.sh)：测试用例 2 的三副本、数据量、目标 Leader、DM 和残留任务门禁。
- [scripts/40-set-log-storage-warning-tolerance.sh](scripts/40-set-log-storage-warning-tolerance.sh)：参数修改前快照、`5s -> 45s` 动态修改和三节点收敛验证。
- [scripts/41-start-test-case-02.sh](scripts/41-start-test-case-02.sh)：180 秒业务负载、T+60 注入、双 watchdog、证据采集和恢复门禁。
- [scripts/43-analyze-test-case-02.sh](scripts/43-analyze-test-case-02.sh)：性能分段、Leader 时间线、canary 和内核/OceanBase 日志分析。
- [scripts/45-archive-test-case-02.sh](scripts/45-archive-test-case-02.sh)：证据校验清单和压缩归档。
- [scripts/48-verify-test-case-02-final.sh](scripts/48-verify-test-case-02-final.sh)：测试后三节点、LS、DM、监听、会话和参数独立校验。
- [scripts/51-configure-obdata-dm.sh](scripts/51-configure-obdata-dm.sh)：三台 `/obdata` 的持久化 identity mapping、回滚和 Observer 恢复保护。
- [scripts/52-reboot-validate-obdata.sh](scripts/52-reboot-validate-obdata.sh)：`/obdata` 与 `/oblog` DM 映射的滚动重启验证。
- [scripts/53-install-obdata-test-workers.sh](scripts/53-install-obdata-test-workers.sh)：数据盘监控、本地 watchdog 和受控注入器。
- [scripts/54-validate-test-case-03-gates.sh](scripts/54-validate-test-case-03-gates.sh)：测试用例 3 的三副本、数据量、动态目标、双 DM 和残留任务门禁。
- [scripts/55-set-data-storage-warning-tolerance.sh](scripts/55-set-data-storage-warning-tolerance.sh)：数据存储容忍参数的 `5s -> 45s` 动态修改和三节点收敛验证。
- [scripts/56-start-test-case-03.sh](scripts/56-start-test-case-03.sh)：180 秒业务负载、T+60 数据盘注入、双恢复保护、证据采集和恢复门禁。
- [scripts/58-analyze-test-case-03.sh](scripts/58-analyze-test-case-03.sh)：性能分段、Leader 时间线、canary 和内核/OceanBase 日志分析。
- [scripts/59-archive-test-case-03.sh](scripts/59-archive-test-case-03.sh)：测试用例 3 的证据校验清单和压缩归档。
- [scripts/60-verify-test-case-03-final.sh](scripts/60-verify-test-case-03-final.sh)：测试后三节点、LS、双 DM、监听、会话、参数和数据量独立校验。
- [README.md](README.md)：部署流程、组件版本及已完成验收记录。

## 6. 当前结论

Azure OceanBase 测试环境已经形成跨三个可用区的三副本数据库层、三节点 OBProxy 接入层、内部负载均衡、集中管理和监控节点以及独立测试客户端。数据库、代理、监控、租户、存储挂载和 SQL 接入路径已完成基础验收。

三台 `/obdata` 和 `/oblog` 现均通过持久化 identity mapping 挂载，分别使用 `obdata-linear` 和 `oblog-linear`，并已完成滚动重启或最终状态验证。测试用例 1 证明在 `log_storage_warning_tolerance_time=5s` 时，30 秒 `/oblog` 挂起会触发约 6.3～7.9 秒的 LS Leader 转移；测试用例 2 证明将该参数提高到 `45s` 后，本次 30 秒 `/oblog` 挂起没有触发 Leader 转移，但保留受影响 Leader 导致更长的业务阻塞、101 个 Sysbench 错误和最高约 29.9 秒 p99；测试用例 3 证明在 `data_storage_warning_tolerance_time=45s` 时，本次约 30.07 秒 `/obdata` 挂起没有触发 Leader 转移，也没有出现 Sysbench 错误、重连或零 TPS 样本。三次 canary 审计均未发现已确认提交事务丢失。

测试完成后，三台 Observer、所有 FULL 副本、租户和两个 DM 映射均保持健康。测试数据、DM 层、`nvme_core.io_timeout=4294967295`、`data_storage_warning_tolerance_time=45s` 和 `log_storage_warning_tolerance_time=45s` 按要求保留。三次结果只代表默认 DM suspend 的受控故障模型；尤其不能将测试用例 3 的单次无明显业务中断外推为真实 Azure 数据盘故障无风险。
