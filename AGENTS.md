# RM2027-LFTemplate 协作约定

本文件适用于 `RM2027-LFTemplate/` 固件及其配套文档和工具。默认用中文沟通。开发细节见 [LuojiaFox 技能](skills/LuojiaFox/SKILL.md)。

## 工作范围

- 主工程是 `RM2027-LFTemplate/`，目标为 DM-MC02（STM32H723VG）。底盘与云台是同一硬件的两个固件角色。
- 开始时执行 `git status --short`，阅读相关实现、调用点及已有差异。确认要改变的行为、受影响角色和验证办法。保留用户的工作，按行区分本次修改。
- 只改直接相关的文件。行为修正和大规模格式整理分开。避免无关的重命名、依赖升级或接口变化。不要因文件未跟踪就删除它，也不要擅自重置工作区、覆盖本机配置或改变忽略规则。
- 复用已有模块、接口和资料。新增依赖、较大资源或二进制文件前，先查仓库是否已有等价内容。保留来源与许可信息，避免引入个人绝对路径、凭据和构建产物。

## 固件修改

以下工程路径相对 `RM2027-LFTemplate/`。

- 以 `Makefile`、`Core.mk`、`RM2027-LFCore/RM2027-LFCore.mk` 和 `LuojiaFox_H7_Template.ioc` 为准。核对源文件是否实际参与编译，检查条件宏、任务注册和最终链接符号。
- 在 `RM2027-LFCore/` 内，通用驱动和算法放入 `1_Middleware/`，设备和协议放入 `2_Device/`，角色配置与共享状态放入 `3_LuojiaFox/`，任务流程与业务决策放入 `4_Application/`。优先复用已有 HAL、CMSIS 和 FreeRTOS 接口。
- 遵循 GNU C11、GNU C++14、工程的 `.clang-format`、`.clang-tidy` 和 [团队命名约定](RM2027-LFTemplate/style-team-main/advice.md)。新增 C++ 文件使用下划线命名及 `.cpp/.hpp`。保留 C 调用的任务、回调和中断入口的 C 链接及签名。
- 让队友能沿调用顺序读懂正常流程和异常路径。名称体现用途和单位，如 `last_rx_ms`、`imu_yaw_deg`。复杂判断可提取为有业务含义的局部变量，避免多层三目运算和重复的数字常量。注释说明时序、单位转换或并发约束的原因，避免逐行复述代码。
- 涉及 CubeMX 时，先核对 `.ioc`、初始化代码和实际接线。手写逻辑优先放在 LFCore 或生成文件的 `USER CODE` 区。重新生成后检查已有手工修改、中断入口、构建规则和链接脚本是否被覆盖。避免手改第三方库或生成产物来掩盖配置问题。
- 任务与中断分开处理。不要在中断里阻塞或使用依赖任务临界区的 `LuojiaFox::system_state`。修改 DMA 时核对内存可达性、缓存属性、缓冲区所有权和回调时序。
- 将引脚、CAN ID、串口占用、包格式、单位、控制周期及失联保护视为接口契约。改变板间通信时同时核对两端的 `Board_cfg`、消息方向、版本、载荷布局和超时。保留安全保护，说明兼容性影响。

## 按改动验证

先做能直接验证本次行为的检查，再覆盖受影响的调用方。以下命令从仓库根目录执行。

| 改动 | 验证 |
| --- | --- |
| 文档或技能说明 | 检查链接、路径和命令，确认示例与实际配置一致。技能还需检查 YAML、引用和示例配置 |
| Python 采集或绘图工具 | 先运行相关用例，再运行下方离线测试。报告跳过项及原因，避免使用真实串口做回归 |
| 单一角色的固件 | 构建对应角色，核对输出及受影响的入口 |
| 共享驱动、算法、协议、调度、板级配置或构建规则 | 分别构建底盘和云台，结合已有测试或可重复的输入检查变更行为。涉及内存布局时检查 ELF 和 map |

```powershell
python -B skills/LuojiaFox/scripts/aresplot_capture.py --config skills/LuojiaFox/references/aresplot-capture-example.json --check-config
python -B -m unittest discover -s skills/LuojiaFox/tests -v
```

固件使用 GNU Make、POSIX shell 和 GNU Arm Embedded 工具链。两个角色分开构建。下面的命令保留原来的共享调试 ELF，适合本地验证。

```powershell
foreach ($role in 'chassis', 'gimbal') {
    $dir = "build/check_$role"
    $elf = "$dir/LuojiaFox_H7_Template.elf"
    make -C RM2027-LFTemplate "board-$role" "BUILD_DIR=$dir" "LATEST_ELF=$elf" -j4
    if ($LASTEXITCODE -ne 0) { throw "$role 构建失败" }
    arm-none-eabi-size "RM2027-LFTemplate/$elf"
    if ($LASTEXITCODE -ne 0) { throw "$role ELF 检查失败" }
}
```

切换编译参数或工具链时使用新的输出目录。普通构建会覆盖共享 ELF，调试时使用与角色及板上镜像匹配的文件。详见 [构建与产物](skills/LuojiaFox/references/environment.md)。

结束前执行 `git diff --check` 和 `git status --short`，另查未跟踪的新文件及暂存区。说明实际改动、所用命令、结果和未验证项。区分离线测试、构建、烧录和硬件实测。

## 硬件操作边界

- 优先使用源码、日志、离线 CSV 和 ELF。占用探针或串口、采集实时数据、启动调试服务、停核、复位、烧录、写内存或寄存器、启用执行器供电，都要有覆盖相应操作的明确授权。已有授权在原范围内有效。
- 核实目标板角色、芯片、探针序列号或串口归属、供电和连接。多板环境逐一匹配设备与镜像。上板前确认执行器断电或已有可靠的物理防护，考虑停核、复位和启动时的输出。目标或接线不明时继续离线排查。
- 在线改参也属于目标写入。不得用写控制量、绕过失联保护或向业务串口试发调试帧验证连通性。参考 [接口表](skills/LuojiaFox/references/dm-mc02-wiring.md) 和 [排障说明](skills/LuojiaFox/references/troubleshooting-safety.md)。

## 文档、提交与评审

- 修改公共接口、板级配置、协议、构建或测试方式时，同步更新相关 README、技能引用和示例。写清适用角色、单位、默认值、限制和验证方法，避免写入临时调试记录。
- 仅在任务要求时进行提交、推送或创建 PR。按逻辑目的拆分，逐项暂存本次改动，复核 `git diff --cached` 和 `git diff --cached --check`。不要提交 `build/`、采集结果或本机设置。
- 分支基于用户指定的基线或远端默认分支，当前为 `main`。使用 `fix/`、`feat/`、`docs/`、`test/`、`refactor/`、`ci/` 或 `chore/` 等前缀，避免工具名称。提交和 PR 标题采用 Conventional Commits 风格，如 `fix(board-link): 修正超时判断`。
- PR 说明行为变化、受影响角色、接口兼容性、测试、硬件验证和限制。处理评审时先读完整线程，逐项核实和修正。仅在获准后对外回复或关闭讨论。
- 若有 CI，先定位失败日志，再做最小修复并复验。基础设施偶发失败可合理重试一次。报告仍失败、未运行或无法查看的检查，不能用本地通过代替远端结果。
