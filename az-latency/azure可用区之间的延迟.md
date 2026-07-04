# azure可用区之间的延迟

## 各区域可用区间延迟总览

生成时间：2026-07-03 20:37:04

下表为各区域可用区之间的平均往返时延（sockperf TCP full-RTT，单位 us）。同一可用区对取双向均值，整体平均为该区域全部 6 个方向的均值，按整体平均升序排列。

| 国家 | 区域 | AZ1↔AZ2 (us) | AZ1↔AZ3 (us) | AZ2↔AZ3 (us) | 整体平均 (us) |
|---|---|---:|---:|---:|---:|
| 美国 | eastus2 | 277.7 | 257.9 | 332.3 | 289.3 |
| 美国 | centralus | 405.6 | 288.2 | 295.9 | 329.9 |
| 德国 | germanywestcentral | 487.6 | 332.6 | 405.7 | 408.6 |
| 巴西 | brazilsouth | 533.2 | 325.5 | 498.3 | 452.3 |
| 美国 | westus3 | 382.9 | 589.3 | 635.3 | 535.8 |
| 美国 | westus2 | 771.4 | 829.7 | 257.9 | 619.7 |
| 阿联酋 | uaenorth | 624.7 | 664.3 | 626.8 | 638.6 |
| 新加坡 | southeastasia | 644.5 | 708 | 744.5 | 699 |
| 美国 | southcentralus | 534.9 | 664.4 | 922.1 | 707.1 |

## brazilsouth可用区之间的延迟

生成时间：2026-07-03 20:08:45

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：brazilsouth
- 虚拟网络：brazilsouth-vnet（CIDR 10.6.0.0/16）
- 子网：vm-subnet（10.6.1.0/24）
- 网络安全组：brazilsouth-vm-subnet-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：brazilsouth-zone1-vm01（AZ1）、brazilsouth-zone2-vm01（AZ2）、brazilsouth-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：S
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[brazilsouth-zone1-vm01\nAZ1]
  z2[brazilsouth-zone2-vm01\nAZ2]
  z3[brazilsouth-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| brazilsouth-zone2-vm01 | 2 | brazilsouth-zone1-vm01 | 1 | 543.463 | 541.836 | 570.254 | 592.100 | 1228.065 | C:\Users\leizha\network-latency\brazilsouth\results\raw\sockperf-brazilsouth-zone2-vm01-to-brazilsouth-zone1-vm01-20260703-163458.log |
| brazilsouth-zone3-vm01 | 3 | brazilsouth-zone1-vm01 | 1 | 416.899 | 409.909 | 515.392 | 1795.749 | 7718.457 | C:\Users\leizha\network-latency\brazilsouth\results\raw\sockperf-brazilsouth-zone3-vm01-to-brazilsouth-zone1-vm01-20260703-163743.log |
| brazilsouth-zone1-vm01 | 1 | brazilsouth-zone2-vm01 | 2 | 522.956 | 521.173 | 548.192 | 567.868 | 985.541 | C:\Users\leizha\network-latency\brazilsouth\results\raw\sockperf-brazilsouth-zone1-vm01-to-brazilsouth-zone2-vm01-20260703-164029.log |
| brazilsouth-zone3-vm01 | 3 | brazilsouth-zone2-vm01 | 2 | 432.417 | 420.889 | 578.842 | 3040.280 | 7179.324 | C:\Users\leizha\network-latency\brazilsouth\results\raw\sockperf-brazilsouth-zone3-vm01-to-brazilsouth-zone2-vm01-20260703-164318.log |
| brazilsouth-zone1-vm01 | 1 | brazilsouth-zone3-vm01 | 3 | 234.153 | 229.359 | 310.851 | 1253.022 | 7495.421 | C:\Users\leizha\network-latency\brazilsouth\results\raw\sockperf-brazilsouth-zone1-vm01-to-brazilsouth-zone3-vm01-20260703-164608.log |
| brazilsouth-zone2-vm01 | 2 | brazilsouth-zone3-vm01 | 3 | 564.092 | 555.955 | 666.334 | 2059.197 | 7051.229 | C:\Users\leizha\network-latency\brazilsouth\results\raw\sockperf-brazilsouth-zone2-vm01-to-brazilsouth-zone3-vm01-20260703-164856.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\brazilsouth\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\brazilsouth\results\raw

## centralus可用区之间的延迟

生成时间：2026-07-03 20:09:03

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：centralus
- 虚拟网络：central-us-vnet（CIDR 10.6.0.0/16）
- 子网：vm-subnet（10.6.1.0/24）
- 网络安全组：central-us-vm-subnet-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：centralus-zone1-vm01（AZ1）、centralus-zone2-vm01（AZ2）、centralus-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：S
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[centralus-zone1-vm01\nAZ1]
  z2[centralus-zone2-vm01\nAZ2]
  z3[centralus-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| centralus-zone2-vm01 | 2 | centralus-zone1-vm01 | 1 | 386.246 | 383.390 | 443.265 | 504.253 | 4268.861 | C:\Users\leizha\network-latency\central-us\results\raw\sockperf-centralus-zone2-vm01-to-centralus-zone1-vm01-20260701-211910.log |
| centralus-zone3-vm01 | 3 | centralus-zone1-vm01 | 1 | 284.221 | 283.087 | 317.306 | 376.980 | 3951.881 | C:\Users\leizha\network-latency\central-us\results\raw\sockperf-centralus-zone3-vm01-to-centralus-zone1-vm01-20260701-212203.log |
| centralus-zone1-vm01 | 1 | centralus-zone2-vm01 | 2 | 425.020 | 420.564 | 517.891 | 607.969 | 5914.279 | C:\Users\leizha\network-latency\central-us\results\raw\sockperf-centralus-zone1-vm01-to-centralus-zone2-vm01-20260701-212504.log |
| centralus-zone3-vm01 | 3 | centralus-zone2-vm01 | 2 | 287.952 | 286.603 | 329.444 | 350.020 | 1783.097 | C:\Users\leizha\network-latency\central-us\results\raw\sockperf-centralus-zone3-vm01-to-centralus-zone2-vm01-20260701-213110.log |
| centralus-zone1-vm01 | 1 | centralus-zone3-vm01 | 3 | 292.216 | 290.995 | 327.819 | 394.461 | 2555.457 | C:\Users\leizha\network-latency\central-us\results\raw\sockperf-centralus-zone1-vm01-to-centralus-zone3-vm01-20260701-213501.log |
| centralus-zone2-vm01 | 2 | centralus-zone3-vm01 | 3 | 303.839 | 302.167 | 347.431 | 369.916 | 1988.108 | C:\Users\leizha\network-latency\central-us\results\raw\sockperf-centralus-zone2-vm01-to-centralus-zone3-vm01-20260701-213846.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\central-us\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\central-us\results\raw

## eastus2可用区之间的延迟

生成时间：2026-07-03 20:09:21

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：eastus2
- 虚拟网络：eastus2-vnet（CIDR ）
- 子网：vm-subnet（）
- 网络安全组：（已关联到子网）

## 2. 服务器配置
- 虚拟机：eastus2-zone1-vm01（AZ1）、eastus2-zone2-vm01（AZ2）、eastus2-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：eastus2-zone1-vm01=Standard_D2as_v6、eastus2-zone2-vm01=Standard_D2s_v6、eastus2-zone3-vm01=Standard_D2s_v6
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[eastus2-zone1-vm01\nAZ1]
  z2[eastus2-zone2-vm01\nAZ2]
  z3[eastus2-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| eastus2-zone2-vm01 | 2 | eastus2-zone1-vm01 | 1 | 292.698 | 288.851 | 354.309 | 729.716 | 3691.234 | C:\Users\leizha\network-latency\eastus2\results\raw\sockperf-eastus2-zone2-vm01-to-eastus2-zone1-vm01-20260702-213632.log |
| eastus2-zone3-vm01 | 3 | eastus2-zone1-vm01 | 1 | 255.569 | 252.809 | 298.689 | 797.161 | 4298.095 | C:\Users\leizha\network-latency\eastus2\results\raw\sockperf-eastus2-zone3-vm01-to-eastus2-zone1-vm01-20260702-213928.log |
| eastus2-zone1-vm01 | 1 | eastus2-zone2-vm01 | 2 | 262.627 | 258.781 | 324.788 | 738.658 | 3059.198 | C:\Users\leizha\network-latency\eastus2\results\raw\sockperf-eastus2-zone1-vm01-to-eastus2-zone2-vm01-20260702-214221.log |
| eastus2-zone3-vm01 | 3 | eastus2-zone2-vm01 | 2 | 295.109 | 291.992 | 356.763 | 411.088 | 894.041 | C:\Users\leizha\network-latency\eastus2\results\raw\sockperf-eastus2-zone3-vm01-to-eastus2-zone2-vm01-20260702-214516.log |
| eastus2-zone1-vm01 | 1 | eastus2-zone3-vm01 | 3 | 260.303 | 257.037 | 310.515 | 713.687 | 4168.648 | C:\Users\leizha\network-latency\eastus2\results\raw\sockperf-eastus2-zone1-vm01-to-eastus2-zone3-vm01-20260702-214817.log |
| eastus2-zone2-vm01 | 2 | eastus2-zone3-vm01 | 3 | 369.424 | 366.744 | 426.899 | 465.818 | 1206.670 | C:\Users\leizha\network-latency\eastus2\results\raw\sockperf-eastus2-zone2-vm01-to-eastus2-zone3-vm01-20260702-215111.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\eastus2\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\eastus2\results\raw

## germanywestcentral可用区之间的延迟

生成时间：2026-07-03 20:09:34

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：germanywestcentral
- 虚拟网络：germanywestcentral-vnet（CIDR 10.6.0.0/16）
- 子网：vm-subnet（10.6.1.0/24）
- 网络安全组：germanywestcentral-vm-subnet-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：germanywestcentral-zone1-vm01（AZ1）、germanywestcentral-zone2-vm01（AZ2）、germanywestcentral-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：S
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[germanywestcentral-zone1-vm01\nAZ1]
  z2[germanywestcentral-zone2-vm01\nAZ2]
  z3[germanywestcentral-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| germanywestcentral-zone2-vm01 | 2 | germanywestcentral-zone1-vm01 | 1 | 463.922 | 460.358 | 514.323 | 868.571 | 7030.358 | C:\Users\leizha\network-latency\germanywestcentral\results\raw\sockperf-germanywestcentral-zone2-vm01-to-germanywestcentral-zone1-vm01-20260703-163527.log |
| germanywestcentral-zone3-vm01 | 3 | germanywestcentral-zone1-vm01 | 1 | 338.061 | 327.196 | 491.782 | 2609.170 | 7050.300 | C:\Users\leizha\network-latency\germanywestcentral\results\raw\sockperf-germanywestcentral-zone3-vm01-to-germanywestcentral-zone1-vm01-20260703-163815.log |
| germanywestcentral-zone1-vm01 | 1 | germanywestcentral-zone2-vm01 | 2 | 511.274 | 507.215 | 565.258 | 1036.071 | 7068.631 | C:\Users\leizha\network-latency\germanywestcentral\results\raw\sockperf-germanywestcentral-zone1-vm01-to-germanywestcentral-zone2-vm01-20260703-164101.log |
| germanywestcentral-zone3-vm01 | 3 | germanywestcentral-zone2-vm01 | 2 | 367.732 | 352.440 | 695.729 | 2725.153 | 6331.502 | C:\Users\leizha\network-latency\germanywestcentral\results\raw\sockperf-germanywestcentral-zone3-vm01-to-germanywestcentral-zone2-vm01-20260703-164345.log |
| germanywestcentral-zone1-vm01 | 1 | germanywestcentral-zone3-vm01 | 3 | 327.217 | 316.203 | 471.171 | 2409.194 | 6908.078 | C:\Users\leizha\network-latency\germanywestcentral\results\raw\sockperf-germanywestcentral-zone1-vm01-to-germanywestcentral-zone3-vm01-20260703-164629.log |
| germanywestcentral-zone2-vm01 | 2 | germanywestcentral-zone3-vm01 | 3 | 443.594 | 430.968 | 642.318 | 2472.338 | 6583.517 | C:\Users\leizha\network-latency\germanywestcentral\results\raw\sockperf-germanywestcentral-zone2-vm01-to-germanywestcentral-zone3-vm01-20260703-164914.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\germanywestcentral\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\germanywestcentral\results\raw

## southeastasia可用区之间的延迟

生成时间：2026-07-03 20:10:03

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：southeastasia
- 虚拟网络：southeastasia-vnet（CIDR 10.6.0.0/16）
- 子网：vm-subnet（10.6.1.0/24）
- 网络安全组：southeastasia-vm-subnet-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：southeastasia-zone1-vm01（AZ1）、southeastasia-zone2-vm01（AZ2）、southeastasia-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：S
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[southeastasia-zone1-vm01\nAZ1]
  z2[southeastasia-zone2-vm01\nAZ2]
  z3[southeastasia-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| southeastasia-zone2-vm01 | 2 | southeastasia-zone1-vm01 | 1 | 645.642 | 645.389 | 664.860 | 680.110 | 1221.999 | C:\Users\leizha\network-latency\southeastasia\results\raw\sockperf-southeastasia-zone2-vm01-to-southeastasia-zone1-vm01-20260703-163552.log |
| southeastasia-zone3-vm01 | 3 | southeastasia-zone1-vm01 | 1 | 800.181 | 800.057 | 820.929 | 835.464 | 1558.949 | C:\Users\leizha\network-latency\southeastasia\results\raw\sockperf-southeastasia-zone3-vm01-to-southeastasia-zone1-vm01-20260703-163834.log |
| southeastasia-zone1-vm01 | 1 | southeastasia-zone2-vm01 | 2 | 643.377 | 643.054 | 662.467 | 672.793 | 1200.735 | C:\Users\leizha\network-latency\southeastasia\results\raw\sockperf-southeastasia-zone1-vm01-to-southeastasia-zone2-vm01-20260703-164116.log |
| southeastasia-zone3-vm01 | 3 | southeastasia-zone2-vm01 | 2 | 652.078 | 652.232 | 674.282 | 685.935 | 1313.207 | C:\Users\leizha\network-latency\southeastasia\results\raw\sockperf-southeastasia-zone3-vm01-to-southeastasia-zone2-vm01-20260703-164357.log |
| southeastasia-zone1-vm01 | 1 | southeastasia-zone3-vm01 | 3 | 615.740 | 615.393 | 636.381 | 647.196 | 1867.817 | C:\Users\leizha\network-latency\southeastasia\results\raw\sockperf-southeastasia-zone1-vm01-to-southeastasia-zone3-vm01-20260703-164640.log |
| southeastasia-zone2-vm01 | 2 | southeastasia-zone3-vm01 | 3 | 836.860 | 836.990 | 858.539 | 869.465 | 1247.946 | C:\Users\leizha\network-latency\southeastasia\results\raw\sockperf-southeastasia-zone2-vm01-to-southeastasia-zone3-vm01-20260703-164923.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\southeastasia\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\southeastasia\results\raw

## uaenorth可用区之间的延迟

生成时间：2026-07-03 20:10:21

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：uaenorth
- 虚拟网络：uaenorth-vnet（CIDR 10.6.0.0/16）
- 子网：vm-subnet（10.6.1.0/24）
- 网络安全组：uaenorth-vm-subnet-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：uaenorth-zone1-vm01（AZ1）、uaenorth-zone2-vm01（AZ2）、uaenorth-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：S
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[uaenorth-zone1-vm01\nAZ1]
  z2[uaenorth-zone2-vm01\nAZ2]
  z3[uaenorth-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| uaenorth-zone2-vm01 | 2 | uaenorth-zone1-vm01 | 1 | 648.015 | 647.845 | 670.622 | 687.525 | 2328.680 | C:\Users\leizha\network-latency\uaenorth\results\raw\sockperf-uaenorth-zone2-vm01-to-uaenorth-zone1-vm01-20260703-163636.log |
| uaenorth-zone3-vm01 | 3 | uaenorth-zone1-vm01 | 1 | 635.006 | 634.740 | 657.546 | 671.110 | 2431.569 | C:\Users\leizha\network-latency\uaenorth\results\raw\sockperf-uaenorth-zone3-vm01-to-uaenorth-zone1-vm01-20260703-163919.log |
| uaenorth-zone1-vm01 | 1 | uaenorth-zone2-vm01 | 2 | 601.353 | 600.917 | 620.700 | 641.460 | 2252.981 | C:\Users\leizha\network-latency\uaenorth\results\raw\sockperf-uaenorth-zone1-vm01-to-uaenorth-zone2-vm01-20260703-164202.log |
| uaenorth-zone3-vm01 | 3 | uaenorth-zone2-vm01 | 2 | 699.584 | 699.232 | 720.553 | 737.954 | 1290.589 | C:\Users\leizha\network-latency\uaenorth\results\raw\sockperf-uaenorth-zone3-vm01-to-uaenorth-zone2-vm01-20260703-164445.log |
| uaenorth-zone1-vm01 | 1 | uaenorth-zone3-vm01 | 3 | 693.553 | 693.535 | 717.567 | 738.597 | 2309.342 | C:\Users\leizha\network-latency\uaenorth\results\raw\sockperf-uaenorth-zone1-vm01-to-uaenorth-zone3-vm01-20260703-164732.log |
| uaenorth-zone2-vm01 | 2 | uaenorth-zone3-vm01 | 3 | 553.963 | 554.456 | 573.326 | 589.809 | 1672.855 | C:\Users\leizha\network-latency\uaenorth\results\raw\sockperf-uaenorth-zone2-vm01-to-uaenorth-zone3-vm01-20260703-165023.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\uaenorth\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\uaenorth\results\raw

## westus2可用区之间的延迟

生成时间：2026-07-03 20:10:37

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：westus2
- 虚拟网络：westus2-vnet（CIDR 10.6.0.0/16）
- 子网：vm-subnet（10.6.1.0/24）
- 网络安全组：westus2-vm-subnet-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：westus2-zone1-vm01（AZ1）、westus2-zone2-vm01（AZ2）、westus2-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：S
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[westus2-zone1-vm01\nAZ1]
  z2[westus2-zone2-vm01\nAZ2]
  z3[westus2-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| westus2-zone2-vm01 | 2 | westus2-zone1-vm01 | 1 | 725.793 | 701.248 | 1261.097 | 4064.689 | 8291.280 | C:\Users\leizha\network-latency\westus2\results\raw\sockperf-westus2-zone2-vm01-to-westus2-zone1-vm01-20260701-230143.log |
| westus2-zone3-vm01 | 3 | westus2-zone1-vm01 | 1 | 788.474 | 783.135 | 892.082 | 1355.696 | 5918.358 | C:\Users\leizha\network-latency\westus2\results\raw\sockperf-westus2-zone3-vm01-to-westus2-zone1-vm01-20260701-230435.log |
| westus2-zone1-vm01 | 1 | westus2-zone2-vm01 | 2 | 817.091 | 811.980 | 907.745 | 1445.967 | 7459.502 | C:\Users\leizha\network-latency\westus2\results\raw\sockperf-westus2-zone1-vm01-to-westus2-zone2-vm01-20260701-230727.log |
| westus2-zone3-vm01 | 3 | westus2-zone2-vm01 | 2 | 283.587 | 282.153 | 321.235 | 432.834 | 6115.088 | C:\Users\leizha\network-latency\westus2\results\raw\sockperf-westus2-zone3-vm01-to-westus2-zone2-vm01-20260701-231024.log |
| westus2-zone1-vm01 | 1 | westus2-zone3-vm01 | 3 | 871.024 | 866.874 | 949.486 | 1133.904 | 5962.518 | C:\Users\leizha\network-latency\westus2\results\raw\sockperf-westus2-zone1-vm01-to-westus2-zone3-vm01-20260701-231315.log |
| westus2-zone2-vm01 | 2 | westus2-zone3-vm01 | 3 | 232.148 | 229.483 | 275.228 | 483.949 | 4223.329 | C:\Users\leizha\network-latency\westus2\results\raw\sockperf-westus2-zone2-vm01-to-westus2-zone3-vm01-20260701-231612.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\westus2\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\westus2\results\raw

## westus3可用区之间的延迟

生成时间：2026-07-03 20:10:48

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：westus3
- 虚拟网络：westus3-vnet（CIDR 10.0.0.0/16）
- 子网：vm-subnet（10.0.0.0/24）
- 网络安全组：westus3-vm-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：westus3-zone1-vm01（AZ1）、westus3-zone2-vm01（AZ2）、westus3-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-lvm:9.6.20250531
- 规格：S
- 系统盘： GB
- 网卡：已启用 Accelerated Networking

## 3. 架构
~~~mermaid
graph LR
  z1[westus3-zone1-vm01\nAZ1]
  z2[westus3-zone2-vm01\nAZ2]
  z3[westus3-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| westus3-zone2-vm01 | 2 | westus3-zone1-vm01 | 1 | 383.576 | 382.413 | 410.986 | 430.261 | 8730.158 | C:\Users\leizha\network-latency\westus3\results\raw\sockperf-westus3-zone2-vm01-to-westus3-zone1-vm01-20260702-220655.log |
| westus3-zone3-vm01 | 3 | westus3-zone1-vm01 | 1 | 595.229 | 594.726 | 631.960 | 651.304 | 8427.701 | C:\Users\leizha\network-latency\westus3\results\raw\sockperf-westus3-zone3-vm01-to-westus3-zone1-vm01-20260702-220944.log |
| westus3-zone1-vm01 | 1 | westus3-zone2-vm01 | 2 | 382.171 | 381.035 | 408.140 | 428.308 | 9868.726 | C:\Users\leizha\network-latency\westus3\results\raw\sockperf-westus3-zone1-vm01-to-westus3-zone2-vm01-20260702-221234.log |
| westus3-zone3-vm01 | 3 | westus3-zone2-vm01 | 2 | 636.458 | 635.496 | 669.805 | 689.606 | 1028.786 | C:\Users\leizha\network-latency\westus3\results\raw\sockperf-westus3-zone3-vm01-to-westus3-zone2-vm01-20260702-221521.log |
| westus3-zone1-vm01 | 1 | westus3-zone3-vm01 | 3 | 583.278 | 583.587 | 618.986 | 637.051 | 1218.432 | C:\Users\leizha\network-latency\westus3\results\raw\sockperf-westus3-zone1-vm01-to-westus3-zone3-vm01-20260702-221807.log |
| westus3-zone2-vm01 | 2 | westus3-zone3-vm01 | 3 | 634.104 | 633.811 | 662.878 | 683.733 | 1394.697 | C:\Users\leizha\network-latency\westus3\results\raw\sockperf-westus3-zone2-vm01-to-westus3-zone3-vm01-20260702-222048.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现见上表。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\westus3\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\westus3\results\raw


## southcentralus可用区之间的延迟

生成时间：2026-07-03 22:48:36

## 1. 部署环境说明
- 资源组：networklatency-rg
- 区域：southcentralus
- 虚拟网络：southcentralus-vnet（CIDR 10.6.0.0/16）
- 子网：vm-subnet（10.6.1.0/24）
- 网络安全组：southcentralus-vm-subnet-nsg（已关联到子网）

## 2. 服务器配置
- 虚拟机：southcentralus-zone1-vm01（AZ1）、southcentralus-zone2-vm01（AZ2）、southcentralus-zone3-vm01（AZ3）
- 镜像：resf:rockylinux-x86_64:9-base:latest
- 规格：southcentralus-zone1-vm01=Standard_D2s_v6、southcentralus-zone2-vm01=Standard_D2s_v6、southcentralus-zone3-vm01=Standard_D2s_v6
- 系统盘：64 GB
- 网卡：已启用 Accelerated Networking（三台均确认 MANA VF 数据面生效）

## 3. 架构
~~~mermaid
graph LR
  z1[southcentralus-zone1-vm01\nAZ1]
  z2[southcentralus-zone2-vm01\nAZ2]
  z3[southcentralus-zone3-vm01\nAZ3]

  z1 --> z2
  z2 --> z1
  z1 --> z3
  z3 --> z1
  z2 --> z3
  z3 --> z2
~~~

## 4. 测试工具版本与方法
- 工具：sockperf（版本：3.10-33.git3c65ad99cd38）
- 模式：TCP ping-pong，--full-rtt
- 参数：端口=12345，消息大小=350B，时长=101s
- 覆盖范围：3 台 VM 全互测（每台都作为 server）

## 5. 测试结果
| 客户端 | 客户端可用区 | 服务端 | 服务端可用区 | 平均时延(us) | p50(us) | p99(us) | p99.9(us) | 最大值(us) | 原始日志 |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| southcentralus-zone2-vm01 | 2 | southcentralus-zone1-vm01 | 1 | 582.921 | 582.213 | 608.417 | 632.509 | 2627.625 | C:\Users\leizha\network-latency\southcentralus\results\raw\sockperf-southcentralus-zone2-vm01-to-southcentralus-zone1-vm01-20260703-210555.log |
| southcentralus-zone3-vm01 | 3 | southcentralus-zone1-vm01 | 1 | 669.649 | 652.484 | 951.944 | 3771.261 | 7499.186 | C:\Users\leizha\network-latency\southcentralus\results\raw\sockperf-southcentralus-zone3-vm01-to-southcentralus-zone1-vm01-20260703-210848.log |
| southcentralus-zone1-vm01 | 1 | southcentralus-zone2-vm01 | 2 | 486.965 | 486.976 | 513.549 | 536.262 | 2947.904 | C:\Users\leizha\network-latency\southcentralus\results\raw\sockperf-southcentralus-zone1-vm01-to-southcentralus-zone2-vm01-20260703-211141.log |
| southcentralus-zone3-vm01 | 3 | southcentralus-zone2-vm01 | 2 | 953.121 | 902.334 | 2586.012 | 5565.310 | 7465.980 | C:\Users\leizha\network-latency\southcentralus\results\raw\sockperf-southcentralus-zone3-vm01-to-southcentralus-zone2-vm01-20260703-211430.log |
| southcentralus-zone1-vm01 | 1 | southcentralus-zone3-vm01 | 3 | 659.075 | 650.357 | 738.805 | 3115.909 | 6947.759 | C:\Users\leizha\network-latency\southcentralus\results\raw\sockperf-southcentralus-zone1-vm01-to-southcentralus-zone3-vm01-20260703-211723.log |
| southcentralus-zone2-vm01 | 2 | southcentralus-zone3-vm01 | 3 | 891.098 | 844.873 | 2217.854 | 5529.284 | 6982.015 | C:\Users\leizha\network-latency\southcentralus\results\raw\sockperf-southcentralus-zone2-vm01-to-southcentralus-zone3-vm01-20260703-212014.log |

## 6. 结论
- 从 Avg/p50/p99/p99.9/Max 指标看，各可用区之间延迟表现。
- 建议对高尾延迟方向做多轮复测，并结合主机负载窗口、邻近业务扰动进一步验证。

## 7. 原始数据索引
- 汇总文件：C:\Users\leizha\network-latency\southcentralus\results\summary.json
- 原始日志目录：C:\Users\leizha\network-latency\southcentralus\results\raw

