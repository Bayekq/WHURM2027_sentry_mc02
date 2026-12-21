# 构建与产物

从仓库根目录执行以下 PowerShell 命令。若已在工程目录，跳过切换目录。

```powershell
Set-Location RM2027-LFTemplate
Get-Command make, sh, arm-none-eabi-gcc, arm-none-eabi-g++, arm-none-eabi-objcopy, arm-none-eabi-size
make --version
arm-none-eabi-gcc --version
```

使用 GNU Make 和 GNU Arm Embedded 工具链。Windows 下可用 MSYS2 提供的工具，`Core.mk` 的命令还用到 POSIX shell、`mkdir -p`、`printf` 和 `cp`。缺少交叉编译器时检查 PATH 或 `GCC_PATH`。默认工程以 `Makefile`、`Core.mk`、`RM2027-LFCore/RM2027-LFCore.mk` 为准，避免进入同名待迁移目录或使用备份文件。

## 角色与命令

| DM-MC02 用途 | 构建命令 | BOARD_ROLE | 本机 → 对端 ID | 产物目录 |
| --- | --- | --- | --- | --- |
| 底盘 | `make board-chassis -j4` | 1 | 9 → 10 | `build/board_chassis/` |
| 云台 | `make board-gimbal -j4` | 2 | 10 → 9 | `build/board_gimbal/` |

角色定义见 `RM2027-LFCore/3_LuojiaFox/Board_cfg/board_cfg.hpp` 和同目录的 `board_cfg_chassis.hpp`、`board_cfg_gimbal.hpp`。验证共享代码时依次构建两个角色。不要将两目标放在同一条 make 命令中，也不要并发写共享 ELF。裸 `make` 会因缺少角色而报错。仅验证构建时可采用 [根目录的独立构建命令](../../../AGENTS.md)，保留已有共享 ELF。

每个角色目录都有 `LuojiaFox_H7_Template` 的 `.elf`、`.map`、`.hex` 和 `.bin`。默认 `all` 还会把 ELF 复制到 `build/LuojiaFox_H7_Template.elf`，后构建的角色会覆盖该文件。用角色目录内同次构建的文件做符号解析、调试和烧录，核实它们与板上镜像匹配。

## 独立构建与检查

需要保留原来的共享 ELF 时，可让 `LATEST_ELF` 指向本次产物本身。下面以云台调试为例，选择未使用的输出目录。

```powershell
$dir = 'build/debug_gimbal'
$elf = "$dir/LuojiaFox_H7_Template.elf"
make board-gimbal "BUILD_DIR=$dir" "LATEST_ELF=$elf" LFCORE_OPT=-Og -j4
if ($LASTEXITCODE -ne 0) { throw '云台构建失败' }
arm-none-eabi-size $elf
arm-none-eabi-nm -C -S -n $elf | Select-String 'BoardLink_Task|INS_Task|Mahony_ComputeAngles|quaternionEkfUpdate'
Get-FileHash -Algorithm SHA256 $elf
```

默认 `OPT=-Og`、`DEBUG=-g3`，LFCore 的 C++ 文件另加 `LFCORE_OPT=-O3`。C 源文件如 `alg_mahony.c` 使用 CFLAGS。核查实际编译参数可加 `VERBOSE=1`。切换优化、角色或 `LFCORE_PROFILE=1` 时换独立目录，避免复用旧对象。需要全工程优化时给相应角色同时传 `OPT=-O3 LFCORE_OPT=-O3`。

出现未定义引用时核对源文件是否被 `RM2027-LFCore.mk` 的通配规则收录、C/C++ 链接名和条件编译。链接内存布局见 `STM32H723XG_FLASH_modified.ld`。符号可能被内联或链接器回收，结合 map 和调用点判断。
