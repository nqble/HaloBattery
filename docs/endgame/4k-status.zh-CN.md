# 4K 修正：读数已验证，恢复未解决

状态更新于 2026 年 12 月 5 日（太平洋时间）。下方的打包构建检查执行于 11 月 26 日。[HaloBattery 1.18.0 稳定版](https://github.com/HeyOkay/HaloBattery/releases/tag/v1.18.0) 包含来自 [PR #479](https://github.com/HeyOkay/HaloBattery/pull/479) 的受保护 A1 诊断功能，以及启动保护修复 [#587](https://github.com/HeyOkay/HaloBattery/pull/587)。常规的 4K 轮询仍处于禁用状态；本版本未启用常规 4K 支持，也未解决持续卡死问题。

## 经验证的稳定诊断构建版本

官方的 `HaloBattery-1.18.0.zip` 与两个已发布的 SHA-256 校验值均匹配：`0967f611f2672b31ea6f8e45df40e96a8abd1338f01e6f816e1375ec62d1f240`。存档完整性和模块存在性检查已通过。打包后的可执行文件在以下情况回传了预期的退出代码：帮助 (0)、缺少确认 (2)、缺少传输 (2) 以及拼写错误的诊断开关 (2)，且未创建任何报告。

未执行任何有效的设备查询，已安装的应用程序保持不变。这些检查不会验证硬件读数、数据是否为最新值或恢复效果。中英文测试员核对清单已保存，但尚未发送给任一测试员。未针对此二进制文件提交 VirusTotal 扫描。

## 维护者摘要

| 鼠标型号 | 硬件证据 | 当前限制 |
| --- | --- | --- |
| 原版 XM2w 4k | Janlhin 的原生读取与源码运行托盘检查；Mqtteo0 的独立便携构建测试 | 可正常读取、显示充电状态，并在普通睡眠后恢复读取；持续性读数停更仍未解决 |
| XM2w 4k v2 | Janlhin 早期的便携版 Stage D 检查，以及后期的原生读取与源码诊断 | 可正常读取，早期六项检查通过；后续出现的卡死说明早期通过不代表长期可靠 |

这些是特定单元和固件，而非整个产品系列的验证。有关配置、协议证据、各型号结果及限制，请参阅[已批准的详细发现](4k-findings.md)。

该修正使用 `FF01:0002`，报告 `0xA1`，身份 `0x0E` 和电池 `0xB4`。失败状态的有效负载会被拒绝；有线连接时显示“充电中”，且不会显示具有误导性的百分比。成功回复没有经过验证的命令/序列关联，因此过时的成功回复可能通过帧结构和重复值检查。多次采样数值一致并不能证明回复是本次请求的新数据。未实现自动的 `0x0F` 恢复功能。

## OP1w 4K v2：识别与电池波动

本节证据补充于 2026 年 12 月 14 日（太平洋时间）。

在 [upstream #775](https://github.com/HeyOkay/HaloBattery/issues/775#issuecomment-7718977430) 中，维护人员将有线鼠标识别为 `3367:1984`，将共享接收器识别为 `3367:1970`。维护者计划在重新启用目前暂停使用的读取器时加入该型号识别；这并不代表 HaloBattery 支持已获验证。

所有者报告称，官方工具读数在 25% 和 30% 之间波动，鼠标的 LED 灯也随之变化。这提示波动可能来自设备端的电量估算。这**不能证明**出现了下文所述的持续性通信卡死。该型号未报告任何 HaloBattery 电池读取测试。

## 最新的公开硬件证据

[Mqtteo0 的 11 月 13 日报告与配套诊断](https://github.com/ahmedkhursheed23/HaloBattery/issues/48#issuecomment-6849573528) 确认了原版型号的 **bounded-r1** 构建版本：

| 打开 Endgame 工具前 | 打开并刷新 HaloBattery 后 |
| --- | --- |
| 身份 `0x0E` 回传 `0x08`；无已验证的电池样本 | 已接受 55% 接收器读数；鼠标固件字节 `01 10` |
| 一次 63 字节响应；整个读取尝试耗时约 187 毫秒 | 恢复与官方工具的使用及刷新相关 |

此次请求很快返回；这**并非捕获到的超时**。该问题的重复出现表明，bounded-r1 尚未解决报告失败的问题。所有者描述了 PC 启动的情况；重启与关机/开机、鼠标状态以及原因仍未得到确认。请勿将此事件称为已证实的睡眠或快速启动错误，也不要根据报告时间戳推断恢复延迟。

先前的 [电池/充电检查](https://github.com/ahmedkhursheed23/HaloBattery/issues/48#issuecomment-6716473809) 仍然有用。[11 月 12 日的一对已接受 25% 读数](https://github.com/ahmedkhursheed23/HaloBattery/issues/48#issuecomment-6810893248) 未记录到任何从故障到恢复的序列，也未能确定修复方案。

## 集成诊断与早期构建版本的对比

- **当前上游实现：**[merge c2e363a](https://github.com/HeyOkay/HaloBattery/commit/c2e363abb196d25fd3825c3476931247550644fd) 使用共享的进程内传输，而非 #428 的工作进程。正常的 `poll()` 不会返回任何读取内容，也不会执行任何枚举或设备访问。
- **仅限用户明确发起的诊断：** 用户必须确认实验性操作，并选择接收器或有线传输方式。含糊不清的端点将被拒绝。请先关闭 HaloBattery 和供应商工具；应用互斥机制无法阻止官方工具同时访问设备。请参阅[上游诊断说明](https://github.com/HeyOkay/HaloBattery/blob/c2e363abb196d25fd3825c3476931247550644fd/docs/device-diagnostics.md)，而非旧版软件包说明。
- **证据限制：** 先查询身份，再发送一次电池 `0xB4` 请求；重复值不被视为新鲜性证明。不会发送自动恢复查询。交换失败可能需要重新插拔或使用供应商工具进行恢复。诊断读数不会创建正常的托盘状态，也不会启用该设备系列。
- **上游报告的检查项：** #479 报告了 3,697 的离线测试，包含三个可选跳过项且 Ruff 通过。这些是维护者的软件结果，并非在此独立重新运行，也非新的硬件证据。
- **历史软件包：**已发布的 bounded-r1 仅适用于 原版型号，并采用进程隔离。#428 在 `7491e04` 处执行了 2,339 测试，其中两项被跳过；更早的冻结构建版本 `769727f` 通过了七项模拟设备工作进程用例。这些结果属于相应的实现，并不能验证 #479 的传输机制。这些历史打包检查不能验证稳定版制品。

Janlhin 修正后的超时补丁仍为独立存在的、经软件测试验证的证据。请勿将其计数与任一上游实现合并。已批准的模型发现及其硬件限制保持不变。

## 需要进一步证据

[12 月 5 日的上游更新](https://github.com/HeyOkay/HaloBattery/issues/324#issuecomment-7435916857) 记录了商定的捕获方法；结果尚未收到。在一次自然发生且仍持续的故障期间，打开官方工具前记录一次明确诊断，工具关闭后再记录一次，每次只使用一个读取器。如果第一次诊断成功，或传输阻塞/失败，则停止操作。此方法取代了此前的托盘重新打开比较；常规的 4K 轮询仍保持暂停。未建立新的硬件发现或恢复序列。

[casparas123 建议检查 `FF02:0001` 上的通知](https://github.com/HeyOkay/HaloBattery/issues/324#issuecomment-7436780578)，包括端点 `0x82` 以及功能流量。 [Vole 部分 4a](https://github.com/johanneszab/vole/blob/4ba29dea54b4628df03cfe2f94f4576c124afd80/re/PROTOCOL.md#4a-the-notification-channel) 在 OP1 硬件上记录了相关内容；XM2w 的行为及备用电量读取方案的适用性仍有待验证。 如果已记录传输，则仅针对接收器的捕获已包含此端点。 缺少事件会导致结论不明确，尤其是在没有活动通知读取器的情况下。 [是否需要独立监听器，仍待结果明确后再决定](https://github.com/HeyOkay/HaloBattery/issues/324#issuecomment-7436892637)。

在另行审查和达成一致之前，请对原始捕获数据进行保密。不要添加监听器、重放供应商命令，或仅凭此线索启用 `0x0F` 恢复。仅凭通知无法确定停滞原因、读取新鲜度或安全的恢复方法。

## 下载和上下文

实验性软件包：[原始阶段 D](https://github.com/nqble/HaloBattery/releases/tag/xm2w4k-original-stage-d-r1)、[v2 阶段 D](https://github.com/nqble/HaloBattery/releases/tag/xm2w4kv2-stage-d-r1)、[原始 bounded-r1](https://github.com/nqble/HaloBattery/releases/tag/xm2w4k-original-bounded-r1)。提取完整的运行时 ZIP 文件。旧版可执行文件扫描未涵盖当前 PR 的源代码；本次更新未重新检查任何扫描结果。

[早期调查时间线](https://github.com/nqble/HaloBattery/blob/4c52344615015b2b81832f96b647090d457439a9/docs/endgame/4k-status.md)保留了带日期的诊断结果和旧版包装检查记录。

**当前跟踪：**[上游问题 #324](https://github.com/HeyOkay/HaloBattery/issues/324)。[PR #479](https://github.com/HeyOkay/HaloBattery/pull/479) 已合并诊断功能；[PR #428](https://github.com/HeyOkay/HaloBattery/pull/428) 已关闭并保留早期评审记录。 [社区问题 #48](https://github.com/ahmedkhursheed23/HaloBattery/issues/48) 仍然是较早的公开测试记录。 HeyOkay [已将重复问题 #321 的追踪集中到 #324](https://github.com/HeyOkay/HaloBattery/issues/324#issuecomment-6974465678)；其较早的 `FF02:0002 / query 04` 短发送报告既非对已修正路径的测试，也非其停滞的新证据。 关闭该重复项并不意味着支持已启用或已修复。 诊断功能发布并不代表常规 4K 支持已启用或已实现安全的自动恢复。

硬件研究：**Janlhin**。独立公开测试：**Mqtteo0**。集成与打包：**nqble**，由 GPT 协助完成。请参阅[致谢与来源边界](credits-and-sources.md)。仅批准的摘要可公开；私人报告、日志和消息均不包含在内。
