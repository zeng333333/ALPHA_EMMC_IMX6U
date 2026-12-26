# Tool 目录说明

ALPHA I.MX6U（I.MX6ULL EMMC 版）配套的工具与第三方库原始包。

## 文件清单

| 文件 / 目录 | 大小 | 用途 | 需要阶段 |
| --- | --- | --- | --- |
| `imxdownload/` | 20K | I.MX6U 裸机 / u-boot 烧写工具，含源码、x86-64 原版、aarch64 重编版 | 裸机（当前） |
| `gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf.tar.xz` | 78M | ARM 交叉编译器，**只能跑在 x86_64 主机上** | 裸机（当前） |
| `gcc-arm-linux-gnueabihf-14.2.0-aarch64-linux-gnu.tar.gz` | 46M | ARM 交叉编译器，**给 aarch64 主机用**（Debian 13 打包，GCC 14.2） | 裸机（当前） |
| `cmake-3.16.0-Linux-x86_64.tar.gz` | 38M | 跨平台构建工具 | Linux 应用 / Qt |
| `zlib-1.2.10.tar.gz` | 596K | 压缩库，图形栈基础依赖 | Linux 应用 |
| `libpng-1.6.35.tar.gz` | 1.5M | PNG 图像编解码库（依赖 zlib） | Linux 应用 / LCD 显示 |
| `tslib-1.16.tar.gz` | 508K | 触摸屏输入库，负责读 `/dev/input/eventX` 与坐标校准 | Linux 驱动 / 触摸实验 |
| `paho.mqtt.c-1.3.8.tar.gz` | 3.4M | Eclipse Paho MQTT C 客户端库 | Linux 网络 / 物联网实验 |

做 `code_luoji/01~21` 的裸机实验，只需要前两项；后五项留到 Linux 驱动与应用阶段。

## 一、imxdownload

把 `make` 生成的纯二进制 `xxx.bin` 补上 IVT、DCD、BootData 表，再写到 SD 卡。I.MX6ULL 上电时 BootROM 从卡的裸扇区读引导数据，不认文件系统，所以 `xxx.bin` 不能直接烧。

源码逻辑（`imxdownload.c`）：

1. 读入 `xxx.bin`
2. 申请 `len + 3072` 字节缓冲，bin 放在偏移 `0xC00` 处
3. 按 DDR 容量把 IVT + DCD 表（`imxdownload.h` 里的 `imx6_512mb_ivtdcd_table` / `imx6_256mb_ivtdcd_table`）拷到开头
4. 输出 `load.imx`
5. 执行 `sudo dd iflag=dsync oflag=dsync if=load.imx of=/dev/sdX bs=512 seek=2`

用法：

```bash
# 在放有 xxx.bin 的目录下
chmod +x imxdownload
sudo ./imxdownload led.bin /dev/sdh          # 512MB DDR 板子（本板）
sudo ./imxdownload -256m led.bin /dev/sdh    # 256MB DDR 板子才需要这个参数
```

要点：

- 第二个参数是**整卡设备**（`/dev/sdh`），不是分区（`/dev/sdh1`）
- 认卡用 `lsblk -o NAME,SIZE,RM,MODEL`，看 `RM=1` 且型号为 `MassStorageClass` 的那一项
- 写前确认卡未挂载：`mount | grep sdh`
- 第 5 步的 `seek=2` 只覆盖偏移 1024 起的约 3KB 区域，**不动 MBR 和分区数据区**
- 编译时用的 DDR 容量必须和板子一致，否则 DCD 里的 DDR3 初始化参数不匹配，程序起不来

### x86 版与 aarch64 版

正点原子随书发的 `imxdownload` 是 **x86-64 ELF**（ELF 头 `e_machine = 0x3E`），在 aarch64 主机（本机）上执行会报「可执行文件格式错误」。它是纯 C 程序，只做文件读写加一句 `system("dd ...")`，重编即可。

本仓库现状：

| 位置 | 架构 | 说明 |
| --- | --- | --- |
| `Tool/imxdownload/imxdownload` | x86-64 | 厂商原版，保留作对照 |
| `Tool/imxdownload/imxdownload_aarch64` | aarch64 | 本机用 `gcc imxdownload.c -o imxdownload_aarch64` 编的 |
| `code_luoji/01~21/imxdownload`（21 个） | aarch64 | **已全部替换**，可直接在本机运行 |

判断某个文件是什么架构：

```bash
od -An -tx1 -j 18 -N 2 imxdownload    # b7 00 = aarch64，3e 00 = x86-64
chmod +x imxdownload                   # 复制后要补执行权限
```

如果在 x86_64 电脑上按教程用厂商原版，把 `Tool/imxdownload/imxdownload` 拷过去用即可；两边源码同一份，能力完全一致。

## 二、交叉编译器

注意：`gcc-linaro-4.9.4-2017.01-x86_64_...` 里的 `x86_64` 指**运行它的主机**是 x86_64，不是目标架构。它是 x86-64 ELF 程序，在 ARM64（aarch64）主机上执行会报「可执行文件格式错误」。

### 情况 A：x86_64 的 PC（教程标准做法）

解压到 `/usr/local/arm/`，路径要和 `code_luoji` 下 Makefile 的 `LIBPATH` 对上：

```bash
sudo mkdir -p /usr/local/arm
sudo tar -xJf gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf.tar.xz -C /usr/local/arm
echo 'export PATH=$PATH:/usr/local/arm/gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf/bin' >> ~/.bashrc
source ~/.bashrc && arm-linux-gnueabihf-gcc -v
```

要装 `xz-utils`，否则 `tar -xJf` 会报 `xz: 无法 exec`。

### 情况 B：aarch64 主机（本机 Debian 13，已装好）

用 Debian 仓库里给 aarch64 宿主编的交叉编译器（目标 armhf），版本 GCC 14.2.0：

```bash
sudo apt update
sudo apt install -y gcc-arm-linux-gnueabihf binutils-arm-linux-gnueabihf make gcc
arm-linux-gnueabihf-gcc -v          # gcc version 14.2.0 (Debian 14.2.0-19)
```

装在 `/usr/bin`，本来就在 PATH 里，无需改 shell 配置。`make` 和本机 `gcc`（用来重编 imxdownload）Debian 默认不带，要单独装。

本机实测（GCC 14.2 对比原来的 GCC 4.9.4）：

| 实验 | 结果 |
| --- | --- |
| `01_leds`（纯汇编） | `led.bin` md5 **完全一致**（`0958c95d…`，160 字节） |
| `02_ledc`（汇编 + C） | 功能等价，但产物变小：601 → 458 字节，19 处指令有差异（GCC 14 代码生成更紧凑） |
| `21_adc`（全 bsp） | 需加 `-fgnu89-inline`、覆盖 `LIBPATH` 后可正常链接，产出 `adc.bin` 40881 字节 |

### 离线安装（另一台 aarch64 机器）

`gcc-arm-linux-gnueabihf-14.2.0-aarch64-linux-gnu.tar.gz` 是上面 apt 装好的那套工具链按原始路径打包的（含 `usr/bin/arm-linux-gnueabihf-*`、`usr/libexec/gcc-cross/`、`usr/lib/gcc-cross/`、`usr/arm-linux-gnueabihf/` 头文件与库，共 1662 个文件、解压后 120M）：

```bash
sudo tar -xzf gcc-arm-linux-gnueabihf-14.2.0-aarch64-linux-gnu.tar.gz -C /
arm-linux-gnueabihf-gcc -v
```

因为它保持了 `/usr` 下的原始绝对路径，所以解压到 `/` 后 gcc 的硬编码搜索路径天然对得上。仅适用于 Debian/Ubuntu 系的 aarch64 主机。

## 三、用 GCC 14 编译老教程代码的三个坑

1. **`make` 不在 Debian 默认安装里**，要单独装：`sudo apt install -y make`
2. **`13_uart` 及之后的 Makefile 写死了 Linaro 的 `LIBPATH`**，而本机路径是 `/usr/lib/gcc-cross/arm-linux-gnueabihf/14/`，需要覆盖：

```bash
make LIBPATH="-lgcc -L $(dirname $(arm-linux-gnueabihf-gcc -print-libgcc-file-name))"
```

3. **`inline` 语义变了**。`bsp/lcd/bsp_lcd.c` 里是 `inline void lcd_drawpoint(...)`，GCC 4.9 默认 `gnu89` 会生成外部定义，GCC 5+ 默认 `gnu17` 不生成，链接时报 `undefined reference to 'lcd_drawpoint'`。加 `-fgnu89-inline` 即可：

```bash
make CC="arm-linux-gnueabihf-gcc -fgnu89-inline" LIBPATH="-lgcc -L $(dirname $(arm-linux-gnueabihf-gcc -print-libgcc-file-name))"
```

两条路都装好后，`01_leds`、`02_ledc`、`03_ledc_stm32` 用的是裸命令名 + `$(CROSS_COMPILE)`，`make` 直接可用；用情况 B 的编译器编 `13_uart` 及之后的实验时要覆盖 `LIBPATH`，见下一节。

## 四、第三方库（Linux 阶段）

通用编译套路（以 tslib 为例，交叉编译到板子上）：

```bash
tar -xzf tslib-1.16.tar.gz && cd tslib-1.16
./configure --host=arm-linux-gnueabihf --prefix=/usr/local/tslib
make && sudo make install
```

- `zlib` → `libpng`：有依赖顺序，先编 zlib 再编 libpng，后者 `--with-zlib-prefix=` 指向前者
- `cmake-3.16.0`：解压后把 `bin/` 加进 PATH 即可，是编 Qt 之类项目的前置工具
- `paho.mqtt.c`：`cmake` 或 `make` 均可编，产物是 `libpaho-mqtt3c.so` / `libpaho-mqtt3a.so`

以上库只服务于 Linux 用户态程序，和裸机实验无关。

## 五、备注

- `imxdownload` 是可执行文件，用前记得 `chmod +x`
- 各实验目录的编译产物（`*.o`、`*.bin`、`*.elf`、`*.dis`、`load.imx`、`obj/`）已被仓库根目录 `.gitignore` 排除，不入库
