# 名词

BSP（板级支持包）GIC(中断控制器)

# 基础流程

## GPIO操作

```c
typedef struct {
  __IO uint32_t DR;                                /**< GPIO data register, offset: 0x0 */
  __IO uint32_t GDIR;                              /**< GPIO direction register, offset: 0x4 */
  __I  uint32_t PSR;                               /**< GPIO pad status register, offset: 0x8 */
  __IO uint32_t ICR1;                              /**< GPIO interrupt configuration register1, offset: 0xC */
  __IO uint32_t ICR2;                              /**< GPIO interrupt configuration register2, offset: 0x10 */
  __IO uint32_t IMR;                               /**< GPIO interrupt mask register, offset: 0x14 */
  __IO uint32_t ISR;                               /**< GPIO interrupt status register, offset: 0x18 */
  __IO uint32_t EDGE_SEL;                          /**< GPIO edge select register, offset: 0x1C */
} GPIO_Type;
```

### 核心四步

1. 模块时钟使能 (Clock Gating)

   配置 CCM (Clock Control Module) 相关寄存器

2. 引脚复用配置 (Pin Muxing / IOMUX)

  配置IOMUXC的 `MUX_CTL` 寄存器，选择 ALT 模式
  I.MX6U：
     使用SDK 提供的宏定义来传递前五个参数
     inputOnfield-SION (Software Input On)的配置
     对于 ‌**GPIO 输出**‌：如果只需要点亮 LED，设 `0` 即可。如果需要读取自己输出的电平设1
     对于 ‌**I2C/SPI**‌：通常建议设 `1`，因为这些协议需要在输出时同时监听总线状态。
     对于 ‌**UART TX**‌：通常设`0`,对于 ‌**UART RX**‌：通常设 `0`，硬件会自动开启输入路径

3. 电气属性配置 (Pad Control / Pin Config)

  配置 IOMUXC 的 `PAD_CTL` 寄存器
  关键参数：
     **驱动强度 (DSE)**：决定输出电流大小（如驱动 LED 需较强驱动，通信线需适中）。
     **速度 (SPEED)**：决定信号翻转速率，影响 EMI 和功耗。
     **上下拉/保持器 (PUS/PKE)**：输入模式下防止引脚悬空浮空；输出模式下通常无效。
     **开漏/推挽 (ODE)**：I2C 等总线需开漏，普通 GPIO 需推挽。
     **迟滞 (HYS)**：输入信号整形，抗干扰。

4. GPIO 配置 

   方向-配置 `GDIR` (GPIO Direction Register)，设 1 为输出，0 为输入。
   数据-输出:写 `DR` (Data Register) 或 `PSOR/PCOR` (Set/Clear Register) 控制电平。
   数据-输入:读 `PSR` (Pad Status Register) 获取实际引脚电平。

## 时钟系统

### PLL：Phase‑Locked Loop 锁相环

- 作用：把低速晶振（比如 24MHz）**倍频**，生成高频稳定时钟。
- 例：24MHz 晶振输入 PLL，倍频得到 528MHz、600MHz 供给 CPU、外设。
- 特点：输出频率可调，有锁定（lock）信号；属于模拟电路。

### CCM：Clock Control Module 时钟控制模块

- 是整个芯片的**时钟管理硬件模块**。
- CCM 内部包含：多个 PLL、多路选择器 MUX、分频器、时钟门控 gate。
- 工作流：外部晶振 → PLL 倍频 → CCM 做选源、分频、开关 → 给内核、UART、ADC 等外设输出时钟。

### PFD：Phase‑Fractional Divider，相位分数分频器

链路：24M 晶振 → PLL 倍频得到固定高频 VCO → PFD 做分数分频输出多路不同频率 → 送入 CCM 时钟多路选择器，给外设（SPI、UART、LCD、SD、以太网等）选用。

```
24M 晶振 → PLL → PFD → CCM MUX → 根时钟 → 外设
```

### PLL1（CPU 主频）配置步骤

1. **切换 step_clk 源为 24M 晶振**`CCM->CCSR &= ~(1 << 8);` // STEP_SEL=0，step_clk=24M 晶振
2. **把 CPU 内核时钟切到 step_clk 临时时钟**`CCM->CCSR |= (1 << 2);` // PLL1_SW_CLK_SEL=1；CPU 现在跑 24M，脱离 PLL1 输出，此时才可以改写 PLL1
3. **配置 PLL1 倍频系数，等待 PLL 锁定**

```c
CCM_ANALOG->PLL_ARM = (1<<13) | (88 << 0); // DIV_SELECT=88，PLL1输出1056MHz
while( !(CCM_ANALOG->PLL_ARM & (1<<31)) ); // 等待LOCK位，PLL锁相完成
```

> bit13：BYPASS，0 = 不旁路；bit31=LOCK 锁定标志。

4. **设置 CACRR 分频 ARM_PODF** `CCM->CACRR = 1;` // ARM_PODF=1，2 分频；1056/2 = **528MHz**

> ARM_PODF 取值：0=1 分频，1=2 分频，2=4 分频，3=8 分频。 ⚠️建议**切回 PLL1 之前先设置好分频**，防止切回瞬间频率过高直接死机。

5. **切回 PLL1 为主 CPU 时钟源** `CCM->CCSR &= ~(1 << 2);` // PLL1_SW_CLK_SEL=0，CPU 使用 PLL1_main_clk，主频生效。

### ARM_PODF 与 PFD 对比

| 项目         | ARM_PODF（CACRR）                               | PFD 相位分数分频器                                           |
| ------------ | ----------------------------------------------- | ------------------------------------------------------------ |
| 所属 PLL     | PLL1 ARM‑PLL（CPU）                             | PLL2(System‑528M)、PLL3(USB‑480M)                            |
| 分频类型     | **整数分频**，M=1/2/4/8                         | **特殊分数分频**，公式 F=VCO×18/FRAC                         |
| 频率档位     | 极少，仅 4 档                                   | FRAC 12‑35，大量可选频率                                     |
| 上游 VCO     | PLL1 VCO 可以动态修改倍频                       | PLL2/PLL3 VCO**固定不可修改**                                |
| 修改上游 VCO | 改 PLL1 必须切 step_clk 临时时钟，等待 PLL LOCK | PLL2/PLL3 固定不动；只改 FRAC，**无需切时钟源，无需 PLL 锁定**，等待 PFD_STABLE 即可 |
| 硬件结构     | 简单整数预分频器                                | NXP 专用数字相位分数分频电路，无 VCO，不是 PLL 鉴相器        |
| 输出对象     | ARM CPU 内核主频                                | 外设时钟源，**不供给 CPU**                                   |

## 中断

**记忆点**：**状态寄存器（Status Register, SR/ISR/IFR）的中断标志位，通常都是“写 1 清零”**。这与普通的内存变量（写 1 变 1）完全不同。中断服务函数中:读是1，确认触发中断再写1，硬件强制清零。**W1C**

### 按键中断

1. 中断初始化

   初始化GIC/初始化中断表/中断向量表偏移，偏移到起始地址

2. gpio操作

   边沿选择:`EDGE_SEL`，设 1，上升沿和下降沿都触发，设0，对中断进行配置,配置触发方式
   中断配置1:`ICR1`
   中断配置2:`ICR2`

3. 使能GIC

4. 注册中断服务函数

   中断服务函数/`ISR`中断状态

5. 使能中断`IMR`

### 定时器中断

`EPIT_Type`：**增强型周期中断定时器**，向下计数器

| 成员变量 | 偏移量 | 全称             | 功能解读                          | 在定时器中断中的应用                                         |
| -------- | ------ | ---------------- | --------------------------------- | ------------------------------------------------------------ |
| ‌CR‌       | 0x0    | Control Register | ‌控制寄存器‌。核心配置中心。        | ‌初始化核心‌：1. 选时钟源 (**CLKSRC**)2. 设分频值 **(PRESCALAR**)3. 选工作模式 (**RLD**: set-and-forget 或 free-running)4. 使能比较中断 (**OCIEN**)5. 启动定时器 (**EN**) |
| ‌SR‌       | 0x4    | Status Register  | ‌状态寄存器‌。仅 bit0 (OCIF) 有效。 | ‌中断处理‌：进入中断后，检查 **OCIF** 位是否为1，确认是比較事件触发。‌必须写1清零‌，否则中断会不断重复触发。 |
| ‌LR‌       | 0x8    | Load Register    | ‌加载寄存器‌。存放计数器的初始值。  | ‌设定周期‌：在 Set-and-Forget 模式下，计数器减到0后会自动从 LR 重新加载数值。决定了定时器的最大计数范围。 |
| ‌CMPR‌     | 0xC    | Compare Register | ‌比较寄存器‌。存放比较值。          | ‌设定中断点‌：当计数器值等于 CMPR 时，触发中断。通过调整 CMPR 可以精确控制中断产生的时间点。 |
| ‌CNR‌      | 0x10   | Counter Register | ‌计数寄存器‌。只读，当前计数值。    | ‌调试/动态调整‌：可随时读取当前倒计时的剩余值。在某些动态定时应用中，可用于计算时间差。 |

**设置流程**：
   1.中断初始化
   2.配置定时器:设置`CR`,`LR`,`CMPR`
   3.使能GIC
   4.注册中断服务函数:中断服务函数/`SR`中断状态
   5.使能CR
**工作流程**‌：从 `LR` 或 `0xFFFFFFFF` 开始递减 -> 减到与 `CMPR` 相等 -> 触发中断（若 `OCIEN` 使能）-> 继续减到 0 -> 根据 `RLD` 模式决定是否重载 `LR`
**周期计算**‌：
$$
T=(LR−CMPR)×(Prescaler+1)/Clock\_Freq
$$

## 定时器

### GPT

`GPT_Type`：**通用定时器**，向上计数器。与 EPIT（向下计数、靠中断触发）不同，GPT 在此作为**高精度延时**使用，核心思路是：配置一个自由运行的向上计数器，通过**轮询读取 `CNT`** 寄存器来计算已过时间，不使用中断。

```c
typedef struct {
  __IO uint32_t CR;                                /**< GPT Control Register, offset: 0x0 */
  __IO uint32_t PR;                                /**< GPT Prescaler Register, offset: 0x4 */
  __IO uint32_t SR;                                /**< GPT Status Register, offset: 0x8 */
  __IO uint32_t IR;                                /**< GPT Interrupt Register, offset: 0xC */
  __IO uint32_t OCR[3];                            /**< GPT Output Compare 1..3, array offset: 0x10, step: 0x4 */
  __I  uint32_t ICR[2];                            /**< GPT Input Capture 1..2, array offset: 0x1C, step: 0x4 */
  __I  uint32_t CNT;                               /**< GPT Counter Register, offset: 0x24 */
} GPT_Type;
```

| 成员变量 | 偏移量 | 全称                | 功能解读                        | 在高精度延时中的应用                                         |
| -------- | ------ | ------------------- | ------------------------------- | ------------------------------------------------------------ |
| ‌CR‌       | 0x0    | Control Register    | ‌控制寄存器‌。核心配置中心。      | ‌初始化核心‌：1. **SWR**(bit15) 软复位 2. **FRR**(bit9) 选 Restart 模式 3. **CLKSRC**(bit8:6) 选时钟源 ipg_clk=66MHz 4. **EN**(bit0) 使能 GPT |
| ‌PR‌       | 0x4    | Prescaler Register  | ‌分频寄存器‌。bit11:0 为分频值。  | ‌设定计数精度‌：写入 65，即 66 分频，GPT1 时钟为 66M/(65+1)=1MHz，**计数器每计一个值就是 1us**。 |
| ‌SR‌       | 0x8    | Status Register     | ‌状态寄存器‌。记录比较/捕获事件。 | ‌延时模式下不使用‌。仅在使用输出比较中断时才需检查并写 1 清零。 |
| ‌IR‌       | 0xC    | Interrupt Register  | ‌中断使能寄存器‌。                | ‌延时模式下关闭‌。纯轮询方式不使能任何中断。                   |
| ‌OCR[3]‌   | 0x10   | Output Compare 1..3 | ‌输出比较寄存器‌。存放比较值。    | ‌设定计数上限‌：`OCR[0]=0XFFFFFFFF`，一次计满 = 4294967295us ≈ 4295s ≈ 71.5min。计满后溢出回绕到 0。 |
| ‌ICR[2]‌   | 0x1C   | Input Capture 1..2  | ‌输入捕获寄存器‌。只读。          | ‌延时模式下不使用‌。                                           |
| ‌CNT‌      | 0x24   | Counter Register    | ‌计数寄存器‌。只读，当前计数值。  | ‌延时核心‌：`delayus` 通过反复读取 CNT，计算两次读取的差值累加，直到累加值 ≥ 目标 us 数。**需处理溢出回绕**。 |

**设置流程**（`delay_init`）：
   1. `GPT1->CR = 0`：清零，停止 GPT
   2. `GPT1->CR = 1<<15`：bit15 置 1 进入软复位，等待 `while((GPT1->CR>>15)&0x01)` 复位完成
   3. `GPT1->CR = (1<<6)`：bit8:6=001 选 ipg_clk=66MHz，bit9=0 选 Restart 模式
   4. `GPT1->PR = 65`：66 分频，时钟为 1MHz（1 计数 = 1us）
   5. `GPT1->OCR[0] = 0XFFFFFFFF`：设为最大值，构成自由运行计数器
   6. `GPT1->CR |= 1<<0`：使能 GPT1

**延时工作流程**（`delayus`）：

```c
oldcnt = GPT1->CNT;                 /* 记录起始计数值 */
while(1) {
    newcnt = GPT1->CNT;             /* 读取当前计数值 */
    if(newcnt != oldcnt) {
        if(newcnt > oldcnt)         /* 未溢出：直接相减 */
            tcntvalue += newcnt - oldcnt;
        else                        /* 溢出回绕：用最大值补差 */
            tcntvalue += 0XFFFFFFFF - oldcnt + newcnt;
        oldcnt = newcnt;
        if(tcntvalue >= usdelay)    /* 累加值达到目标，退出 */
            break;
    }
}
```

**关键点**：

- **向上计数 + 轮询**：与 EPIT 的向下计数 + 中断不同，GPT 此处纯靠读 CNT 计算时间差，无中断开销。
- **溢出处理**：CNT 计到 `0XFFFFFFFF` 后回绕到 0，需用 `0XFFFFFFFF - oldcnt + newcnt` 修正差值。
- **精度来源**：66MHz/66 = 1MHz，即 1us 分辨率，最低可做到约 20us 高精度延时。
- **`delayms`**：循环调用 `delayus(1000)` 实现 ms 级延时。

## UART

`UART_Type`：**通用异步收发传输器**，全双工串行通信接口。本实验使用 UART1 实现裸机下的字符收发（波特率 115200，8N1，无流控），通过轮询状态寄存器收发数据，不使用中断。

```c
typedef struct {
  __I  uint32_t URXD;    /**< UART Receiver Register,   offset: 0x0  */
  __IO uint32_t UTXD;    /**< UART Transmitter Register,offset: 0x40 */
  __IO uint32_t UCR1;    /**< UART Control Register 1,  offset: 0x80 */
  __IO uint32_t UCR2;    /**< UART Control Register 2,  offset: 0x84 */
  __IO uint32_t UCR3;    /**< UART Control Register 3,  offset: 0x88 */
  __IO uint32_t UCR4;    /**< UART Control Register 4,  offset: 0x8C */
  __IO uint32_t UFCR;    /**< UART FIFO Control Register,offset: 0x90 */
  __IO uint32_t USR1;    /**< UART Status Register 1,   offset: 0x94 */
  __IO uint32_t USR2;    /**< UART Status Register 2,   offset: 0x98 */
  __IO uint32_t UESC;    /**< UART Escape Character Register, offset: 0x9C */
  __IO uint32_t UTIM;    /**< UART Escape Timer Register, offset: 0xA0 */
  __IO uint32_t UBIR;    /**< UART BRM Incremental Register, offset: 0xA4 */
  __IO uint32_t UBMR;    /**< UART BRM Modulator Register,  offset: 0xA8 */
  __I  uint32_t UBRC;    /**< UART Baud Rate Count Register,offset: 0xAC */
  __IO uint32_t ONEMS;   /**< UART One Millisecond Register,offset: 0xB0 */
  __IO uint32_t UTS;     /**< UART Test Register,       offset: 0xB4 */
  __IO uint32_t UMCR;    /**< UART RS-485 Mode Control Register, offset: 0xB8 */
} UART_Type;
```

| 成员变量 | 偏移量 | 全称                          | 功能解读                         | 在串口收发中的应用                                           |
| -------- | ------ | ----------------------------- | -------------------------------- | ------------------------------------------------------------ |
| ‌URXD‌     | 0x0    | Receiver Register             | ‌接收数据寄存器‌。只读。          | ‌接收核心‌：低 8 位 `RX_DATA` 为接收到的字符。`getc` 中轮询 `USR2.RDR` 等待接收完成后，读取此寄存器返回数据。 |
| ‌UTXD‌     | 0x40   | Transmitter Register          | ‌发送数据寄存器‌。只写低 8 位。   | ‌发送核心‌：写入字符即启动发送。`putc` 中先轮询 `USR2.TXDC` 等待上一次发送完成，再写入 `UTXD = c & 0xFF`。 |
| ‌UCR1‌     | 0x80   | Control Register 1            | ‌控制寄存器 1‌。使能/自动波特率。 | ‌总开关‌：bit0 **UARTEN** 为 UART 使能位，`uart_enable/disable` 操作此位；bit14 **ADBR** 关闭自动波特率检测（0=关闭，本例手动设波特率）。 |
| ‌UCR2‌     | 0x84   | Control Register 2            | ‌控制寄存器 2‌。帧格式/收发使能。 | ‌格式配置‌：bit14 **IRTS** 忽略 RTS 引脚；bit6 **STOP** 停止位（0=1位）；bit5 **WS** 字长（1=8位）；bit2 **TXEN** 发送使能；bit1 **RXEN** 接收使能；bit0 **SRST** 软复位（写 0 触发复位，硬件自清零）。 |
| ‌UCR3‌     | 0x88   | Control Register 3            | ‌控制寄存器 3‌。                  | ‌必须位‌：bit2 **RXDMUXSEL** 必须设为 1（参考手册 3624 页），否则接收异常。 |
| ‌UCR4‌     | 0x8C   | Control Register 4            | ‌控制寄存器 4‌。中断/DMA 阈值。   | ‌轮询模式下不使用‌。仅在启用 UART 中断或 DMA 时配置 FIFO 触发阈值。 |
| ‌UFCR‌     | 0x90   | FIFO Control Register         | ‌FIFO 控制寄存器‌。               | ‌时钟分频‌：bit9:7 **RFDIV** 选择参考时钟分频。本例 `5<<7` 即 1 分频，参考频率 = ipg_clk = 80MHz。 |
| ‌USR1‌     | 0x94   | Status Register 1             | ‌状态寄存器 1‌。                  | ‌本例未使用‌。可查询自动波特率完成、转义字符检测等状态。       |
| ‌USR2‌     | 0x98   | Status Register 2             | ‌状态寄存器 2‌。                  | ‌收发查询核心‌：bit0 **RDR** 接收数据就绪（1=有数据可读）；bit3 **TXDC** 发送完成（1=发送器空闲）。 |
| ‌UESC‌     | 0x9C   | Escape Character Register     | ‌转义字符寄存器‌。                | ‌本例不使用‌。用于 RS-485 等场景下的转义字符检测。            |
| ‌UTIM‌     | 0xA0   | Escape Timer Register         | ‌转义超时寄存器‌。                | ‌本例不使用‌。配合 UESC 使用。                                |
| ‌UBIR‌     | 0xA4   | BRM Incremental Register      | ‌波特率增量寄存器‌。              | ‌波特率设置‌：**必须先写 UBIR 再写 UBMR**（手册 3592 页）。本例 `UBIR=71`。 |
| ‌UBMR‌     | 0xA8   | BRM Modulator Register        | ‌波特率分频寄存器‌。              | ‌波特率设置‌：本例 `UBMR=3124`，配合 UBIR 与 80MHz 参考时钟算出 115200。 |
| ‌UBRC‌     | 0xAC   | Baud Rate Count Register      | ‌波特率计数值寄存器‌。只读。      | ‌调试用‌：可读取实际波特率计数值验证配置。                     |
| ‌ONEMS‌    | 0xB0   | One Millisecond Register      | ‌一毫秒寄存器‌。                  | ‌本例不使用‌。用于自动波特率/超时检测中 1ms 基准。             |
| ‌UTS‌      | 0xB4   | Test Register                 | ‌测试寄存器‌。                    | ‌本例不使用‌。用于内部测试与调试。                             |
| ‌UMCR‌     | 0xB8   | RS-485 Mode Control Register  | ‌RS-485 模式控制寄存器‌。         | ‌本例不使用‌。仅在 RS-485 多点通信时配置。                     |

**波特率计算公式**‌：

$$
BaudRate = \frac{RefFreq}{16 \times \frac{UBMR + 1}{UBIR + 1}}
$$

本例：`RefFreq = 80MHz`（ipg_clk 1 分频），`UBMR = 3124`，`UBIR = 71`，代入：

$$
BaudRate = \frac{80000000}{16 \times \frac{3125}{72}} = \frac{80000000 \times 72}{16 \times 3125} = 115200
$$

**设置流程**（`uart_init`）：
   1. **初始化 IO**（`uart_io_init`）：TX/RX 引脚复用为 UART 功能，配置电气属性（0x10B0：100K 下拉、keeper 使能、100MHz、R0/6 驱动、低转换率）
   2. **关闭并软复位**：`uart_disable` 清 UCR1.EN；`uart_softreset` 清 UCR2.SRST 触发复位，等待硬件自清零
   3. **配置 UCR1**：清零，关闭自动波特率（ADBR=0）
   4. **配置 UCR2**：IRTS=1 忽略 RTS / WS=1 八位字长 / STOP=0 一位停止位 / TXEN=1 发送使能 / RXEN=1 接收使能
   5. **配置 UCR3**：RXDMUXSEL=1（必须）
   6. **设置波特率**：`UFCR = 5<<7`（1 分频，80MHz）；**先写 `UBIR=71`，再写 `UBMR=3124`**
   7. **使能 UART**：`uart_enable` 置 UCR1.EN=1

**收发工作流程**：

```c
/* 发送一个字符：轮询 TXDC 等待发送器空闲 */
void putc(unsigned char c)
{
   while(((UART1->USR2 >> 3) & 0X01) == 0);  /* USR2.TXDC == 0 则等待 */
   UART1->UTXD = c & 0XFF;                    /* 写入数据寄存器启动发送 */
}

/* 接收一个字符：轮询 RDR 等待接收数据就绪 */
unsigned char getc(void)
{
   while((UART1->USR2 & 0x1) == 0);           /* USR2.RDR == 0 则等待 */
   return UART1->URXD;                         /* 读取数据寄存器返回字符 */
}
```

**关键点**：

- **轮询模式**：本实验不使用 UART 中断，靠反复读取 `USR2` 的 `TXDC`/`RDR` 位判断发送/接收状态，简单但 CPU 占用高。
- **波特率寄存器顺序**：必须**先写 UBIR 再写 UBMR**，否则配置无效（参考手册 3592 页）。
- **8N1 配置**：8 位数据位（UCR2.WS=1）、1 位停止位（UCR2.STOP=0）、无奇偶校验（UCR2.PE=0）。
- **UCR3.RXDMUXSEL**：I.MX6U 的硬件要求，bit2 必须置 1，否则 RX 引脚数据无法正确进入接收移位寄存器。
- **回显功能**：`main` 中先 `puts` 提示输入，`getc` 阻塞等待字符后 `putc` 回显，再打印用户输入的字符并切换 LED 状态。
- **`raise` 空函数**：防止编译器在浮点运算出错时链接报错（`_raise` 符号未定义），裸机程序中常需手动提供空实现。

## printf / scanf

在裸机上实现标准 C 库的 `printf` 和 `scanf`，核心思路是**格式字符串处理 + UART 字符收发**。底层依赖 UART 驱动提供的 `putc`（发一字节）和 `getc`（收一字节），中间用 `vsprintf` / `vsscanf` 完成格式解析。

### 文件结构

| 文件 | 作用 |
| ---- | ---- |
| `stdio/lib/printf.c` | `printf` / `scanf` 的封装，含 1KB 收发缓冲区 `g_pcOutBuf` / `g_pcInBuf` |
| `stdio/lib/vsprintf.c` | `vsprintf`（格式化成字符串）/ `vsscanf`（按格式解析字符串） |
| `bsp/uart/bsp_uart.c` | 底层 `putc` / `getc`，直接操作 UART1 寄存器 |
| `stdio/include/stdio.h` | 函数声明 + `va_list` 可变参数定义 |

### printf 发送流程

```
printf(fmt, ...)
  → va_start / va_end 处理可变参数
  → vsprintf(g_pcOutBuf, fmt, args)  把格式串格式化到输出缓冲区
  → for 循环逐字节调用 putc(g_pcOutBuf[i])  通过 UART 发送
```

关键代码：

```c
int printf(const char *fmt, ...)
{
    va_list args;
    va_start(args, fmt);
    int len = vsprintf(g_pcOutBuf, fmt, args);   /* 格式化到缓冲区 */
    va_end(args);
    for (int i = 0; i < strlen(g_pcOutBuf); i++)
        putc(g_pcOutBuf[i]);                      /* 逐字节发串口 */
    return len;
}
```

### scanf 接收流程

```
scanf(fmt, ...)
  → while(1) 循环调用 getc() 逐字节接收用户输入
    → 每收一个字节立即 putc() 回显到串口终端
    → 遇到 0x0D (CR) 或 0x0A (LF) 回车换行，补 '\0' 退出循环
  → va_start / va_end 处理可变参数
  → vsscanf(g_pcInBuf, fmt, args)  从输入缓冲区按格式解析
```

关键代码：

```c
int scanf(const char *fmt, ...)
{
    unsigned char c;
    int i = 0;
    while(1) {
        c = getc();          /* 阻塞读一个字符 */
        putc(c);             /* 回显给终端 */
        if(c == 0x0d || c == 0x0a) {  /* 回车结束 */
            g_pcInBuf[i] = '\0';
            break;
        }
        g_pcInBuf[i++] = c;
    }
    va_list args;
    va_start(args, fmt);
    int n = vsscanf(g_pcInBuf, fmt, args);  /* 按格式解析 */
    va_end(args);
    return n;
}
```

### main 使用示例（加法计算器）

```c
while(1) {
    printf("输入两个整数，使用空格隔开:");
    scanf("%d %d", &a, &b);                         /* 阻塞输入 */
    printf("\r\n数据%d + %d = %d\r\n\r\n", a, b, a+b);  /* 格式化输出 */
    led_switch(LED0, !state);
}
```

**终端交互**：用户在串口助手里输入 `12 34` → 回车 → scanf 把 `"12 34"` 存入 `g_pcInBuf` → `vsscanf` 按 `"%d %d"` 解析到变量 `a=12`、`b=34` → printf 格式化结果 `"数据12 + 34 = 46"` 到 `g_pcOutBuf` → 逐字节发串口显示。

### 关键点

- **`va_list` 可变参数**：`printf`/`scanf` 参数个数不固定，用 `va_start(args, fmt)` 从 `fmt` 之后的栈取出参数，`va_end` 收尾。`stdio.h` 中 typedef 为 `char *va_list`。
- **两级缓冲**：`g_pcOutBuf[1024]` 先把格式化结果拼好再一次性发；`g_pcInBuf[1024]` 先把一整行收齐再做格式解析，避免逐字节处理格式逻辑。
- **scanf 回显**：裸机没有终端驱动，`scanf` 内部必须主动 `putc(c)` 回显每个按键，否则用户看不到自己输入了什么（PC 上的终端驱动会自动回显，裸机要自己做）。
- **回车结束**：scanf 以 `\r`（0x0D）或 `\n`（0x0A）作为一行输入的结束标志，这和串口助手默认发 `\r\n` 一致。
- **缓冲区大小 1024**：单条 printf / scanf 处理的字符串不超过 1KB，超出会溢出，嵌入式中一般足够。
- **无流控、轮询模式**：`putc` / `getc` 均为忙等轮询 `USR2` 状态位，不占中断向量，简单可靠但 CPU 会被阻塞住（调试打印够用）。

## LCD

I.MX6U 内置 **eLCDIF**（增强型 LCD 接口），支持 RGB888 / ARGB8888 等格式，可直驱 RGB TFT 液晶屏。本实验通过 eLCDIF 的 **dotclk 模式**驱动 RGB LCD，显存（framebuffer）放在 DDR 中，CPU 直接写显存即可在屏幕上显示图像，无需 CPU 周期性刷新（eLCDIF 自动从显存搬数据到 LCD）。

### 核心参数结构体

```c
struct tftlcd_typedef{
    unsigned short height;      /* LCD屏幕高度 */
    unsigned short width;       /* LCD屏幕宽度 */
    unsigned char  pixsize;     /* 每个像素所占字节大小 */
    unsigned short vspw;        /* VSYNC 信号脉宽 */
    unsigned short vbpd;        /* VSYNC 后肩 */
    unsigned short vfpd;        /* VSYNC 前肩 */
    unsigned short hspw;        /* HSYNC 信号脉宽 */
    unsigned short hbpd;        /* HSYNC 后肩 */
    unsigned short hfpd;        /* HSYNC 前肩 */
    unsigned int   framebuffer; /* LCD显存首地址 */
    unsigned int   forecolor;   /* 前景色 */
    unsigned int   backcolor;   /* 背景色 */
    unsigned int   id;          /* 屏幕ID */
};
```

**显存地址**：`LCD_FRAMEBUF_ADDR = 0x89000000`（位于 DDR 中预留的一段空间）。ARGB8888 模式下 `pixsize = 4`，每像素 4 字节。

### 时序参数说明

LCD 时序由 VSYNC / HSYNC / VBP / VFP / HBP / HFP / HSPW / VSPW 共同决定，结构体中对应字段：

| 参数   | 含义                                  |
| ------ | ------------------------------------- |
| `vspw` | VSYNC 脉冲宽度（行数）                |
| `vbpd` | VSYNC 后肩（VSYNC 到有效行之间的行数）|
| `vfpd` | VSYNC 前肩（有效行到下一 VSYNC 的行数）|
| `hspw` | HSYNC 脉冲宽度（像素时钟数）          |
| `hbpd` | HSYNC 后肩                            |
| `hfpd` | HSYNC 前肩                            |

**一帧垂直方向总行数** = `height + vspw + vbpd + vfpd`
**一行水平方向总像素** = `width + hspw + hbpd + hfpd`

### 屏幕 ID 识别

通过 LCD_DATA23(R7/M0)、LCD_DATA15(G7/M1)、LCD_DATA07(B7/M2) 三根线在复位瞬间的电平状态读取硬件 ID：

| M2:M1:M0 | 屏幕 ID  | 规格              |
| -------- | -------- | ----------------- |
| 0:0:0    | 0X4342   | 4.3寸 480*272     |
| 0:0:1    | 0X7084   | 7寸 800*480       |
| 0:1:0    | 0X7016   | 7寸 1024*600      |
| 1:0:0    | 0X4384   | 4.3寸 800*480     |
| 1:0:1    | 0X1018   | 10.1寸 1280*800   |
| 1:1:1    | 0xff00   | VGA 1366*768      |

读取流程：先把 `LCD_VSYNC` 配为 GPIO 输出高，打开模拟开关 → 把 R7/G7/B7 三根线配为 GPIO 输入 → 读取 3 位组合成 `idx` → 映射到屏幕 ID。识别后根据 ID 选择对应的时序参数和像素时钟。

### eLCDIF 关键寄存器

| 寄存器             | 功能解读                                                                                 | 在 LCD 驱动中的应用                                                                                                                  |
| ------------------ | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `CTRL`             | 控制寄存器。模式/总线宽度/数据格式/使能等。                                              | bit31 **SFTRST** 软复位；bit19 **BYPASS_COUNT**；bit17 **DOTCLK_MODE**；bit11:10 总线宽度（11=24位）；bit9:8 数据宽度（11=RGB888）；bit5 **MASTER**；bit0 **EN** 使能。 |
| `CTRL1`            | 控制寄存器 1。ARGB 通道掩码。                                                            | bit19:16 = 0x7，ARGB8888 模式下传输 24 位 RGB，A 通道不传输。                                                                        |
| `TRANSFER_COUNT`   | 传输计数寄存器。                                                                         | bit31:16 = 高度；bit15:0 = 宽度。设置一帧的尺寸。                                                                                   |
| `VDCTRL0`          | VSYNC/HSYNC/ENABLE/DOTCLK 极性与 VSPW。                                                  | bit28 **ENABLE_PRESENT**；bit27/26 VSYNC/HSYNC 极性（0=低有效）；bit25 DOTCLK 边沿；bit24 ENABLE 极性；bit21:20 **DOTCLK_MODE** 必设；bit17:0 = `vspw`。 |
| `VDCTRL1`          | VSYNC 总周期（行数）。                                                                   | = `height + vspw + vbpd + vfpd`。                                                                                                   |
| `VDCTRL2`          | HSYNC 脉宽 + 行总周期。                                                                  | bit31:18 = `hspw`；bit17:0 = `width + hspw + hbpd + hfpd`。                                                                         |
| `VDCTRL3`          | 等待时钟数。                                                                             | bit27:16 = `hbpd + hspw`（水平等待）；bit15:0 = `vbpd + vspw`（垂直等待）。                                                          |
| `VDCTRL4`          | 信号使能 + 有效宽度。                                                                    | bit18 **SYNC_SIGNALS** 必置 1；bit17:0 = `width`。                                                                                  |
| `CUR_BUF`          | 当前帧显存地址。                                                                         | 指向 `tftlcd_dev.framebuffer`。                                                                                                     |
| `NEXT_BUF`         | 下一帧显存地址。                                                                         | 与 `CUR_BUF` 指向同一地址，单缓冲模式。                                                                                             |

### LCD 时钟配置

eLCDIF 像素时钟来源于 **VIDEO PLL（PLL5）**，时钟链路：

```
OSC24M → PLL_VIDEO (loopDiv) → postDivider → LCDIF_PRE_CLK (prediv) → LCDIF_CLK (div) → eLCDIF
```

**像素时钟计算公式**：

$$
PixelClk = \frac{24MHz \times loopDiv}{prediv \times div}
$$

例如 ATK7016（7寸 1024*600）：`loopDiv=32, prediv=3, div=5` → 24×32/(3×5) = 51.2MHz。

**关键寄存器**：

- `CCM_ANALOG->PLL_VIDEO`：bit13 使能；bit20:19 postDivider；bit6:0 loopDivider。
- `CCM_ANALOG->PLL_VIDEO_NUM/DENOM`：小数分频分子/分母，本例置 0 不用小数分频。
- `CCM_ANALOG->MISC2` bit31:30：VIDEO post-div，0 表示 1 分频。
- `CCM->CSCDR2` bit14:15：LCDIF_PRE_CLK 时钟源选择（2 = PLL5）；bit11:12：LCDIF_PRE 分频（写入 `prediv-1`）；bit9:8：LCDIF 时钟源（0 = LCDIF_PRE_CLK）。
- `CCM->CBCMR` bit25:23：LCDIF 分频（写入 `div-1`）。

### 设置流程（`lcd_init`）

1. **读屏幕 ID**：`lcd_read_panelid()` 获取硬件 ID 并存入 `tftlcd_dev.id`
2. **初始化 IO**（`lcdgpio_init`）：
   - 24 根 LCD_DATAxx + CLK/ENABLE/HSYNC/VSYNC 复用为 LCDIF 功能
   - GPIO1_IO08 配为输出作背光控制引脚
   - 电气属性 `0xB9`：HYS 关 / 22K 上拉 / 100MHz / R0/7 驱动 / 高转换率
3. **复位 LCD**：`lcd_reset()` 置 `CTRL.SFTRST=1` → 延时 10ms → `lcd_noreset()` 清 SFTRST
4. **按 ID 填时序参数**：根据 `lcdid` 写入 `height/width/vspw/vbpd/...`，并调用 `lcdclk_init()` 设置对应像素时钟
5. **设公共参数**：`pixsize=4`（ARGB8888）、`framebuffer=0x89000000`、前景黑、背景白
6. **配置 eLCDIF 寄存器**：
   - `CTRL`：dotclk 模式 + 24 位总线 + RGB888 + 主模式
   - `CTRL1`：0x7<<16，ARGB 不传 A 通道
   - `TRANSFER_COUNT`：(height<<16) | width
   - `VDCTRL0~4`：极性、脉宽、行/帧周期、等待时钟数、有效宽度
   - `CUR_BUF` / `NEXT_BUF`：均指向 framebuffer
7. **使能并清屏**：`lcd_enable()` 置 `CTRL.EN=1` → 延时 → `lcd_clear(LCD_WHITE)`

### 显存读写（核心 API）

```c
/* 画点：直接写 framebuffer */
inline void lcd_drawpoint(unsigned short x, unsigned short y, unsigned int color)
{
    *(unsigned int*)((unsigned int)tftlcd_dev.framebuffer +
                     tftlcd_dev.pixsize * (tftlcd_dev.width * y + x)) = color;
}

/* 读点：直接读 framebuffer */
inline unsigned int lcd_readpoint(unsigned short x, unsigned short y)
{
    return *(unsigned int*)((unsigned int)tftlcd_dev.framebuffer +
                            tftlcd_dev.pixsize * (tftlcd_dev.width * y + x));
}

/* 清屏：整个 framebuffer 写同一颜色 */
void lcd_clear(unsigned int color) {
    unsigned int num = tftlcd_dev.width * tftlcd_dev.height;
    unsigned int *p = (unsigned int*)tftlcd_dev.framebuffer;
    for(unsigned int i = 0; i < num; i++) p[i] = color;
}

/* 矩形填充：双重循环画点（带越界保护） */
void lcd_fill(unsigned short x0, unsigned short y0,
              unsigned short x1, unsigned short y1, unsigned int color);
```

**地址计算公式**：

$$
addr = framebuffer + pixsize \times (width \times y + x)
$$

### 绘图与字符 API（`bsp_lcdapi.c`）

| 函数                | 功能                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------- |
| `lcd_drawline`      | 画直线。**Bresenham 算法**：取 `delta_x`/`delta_y` 较大者为 `distance`，沿主轴步进，误差累加修正副轴。 |
| `lcd_draw_rectangle`| 画矩形框。调用 4 次 `lcd_drawline` 画四条边。                                             |
| `lcd_draw_Circle`   | 画圆。**中点画圆法（八分对称）**：以圆心为原点算第一象限八分圆，利用 8 对称性写出全部 8 个点。 |
| `lcd_showchar`      | 显示单个 ASCII 字符。从字库数组 `asc2_1206/1608/2412/3216` 取模，按位列扫描点阵逐位画点。   |
| `lcd_shownum`       | 显示数字，**高位 0 不显示**（用空格替代）。                                               |
| `lcd_showxnum`      | 显示数字，可选高位补 0 / 叠加显示（mode 控制）。                                          |
| `lcd_show_string`   | 显示字符串。逐字符调用 `lcd_showchar`，超宽自动换行，超高退出。                           |
| `lcd_pow`           | 工具函数，求 `m^n`，给 `lcd_shownum` 取各位数字用。                                       |

**字库说明**（`font.h`）：
- 取模方式：阴码 + 逐列式 + 顺向 + C51 格式
- 字符索引：`num - ' '`（ASCII 字库从空格开始）
- 单字符占字节数：`(size/8 + ((size%8)?1:0)) * (size/2)`
- 支持四种字号：12×12 / 16×16 / 24×24 / 32×32

### main 使用示例

```c
unsigned int backcolor[10] = {
    LCD_BLUE, LCD_GREEN, LCD_RED, LCD_CYAN, LCD_YELLOW,
    LCD_LIGHTBLUE, LCD_DARKBLUE, LCD_WHITE, LCD_BLACK, LCD_ORANGE
};

int main(void)
{
    unsigned char index = 0;
    int_init();              /* 必须最先调用 */
    imx6u_clkinit();
    delay_init();
    clk_enable();
    led_init();
    beep_init();
    uart_init();
    lcd_init();              /* 初始化 LCD */

    tftlcd_dev.forecolor = LCD_RED;
    while(1) {
        lcd_clear(backcolor[index]);                              /* 切换背景色 */
        lcd_show_string(10, 40,  260, 32, 32, "ALPHA IMX6U");     /* 32号字 */
        lcd_show_string(10, 80,  240, 24, 24, "RGBLCD TEST");     /* 24号字 */
        lcd_show_string(10, 110, 240, 16, 16, "ATOM@ALIENTEK");   /* 16号字 */
        lcd_show_string(10, 130, 240, 12, 12, "2019/8/14");       /* 12号字 */
        index = (index + 1) % 10;
        led_switch(LED0, !state);
        delayms(1000);
    }
}
```

### 关键点

- **eLCDIF 自动刷新**：CPU 只需把数据写到 framebuffer，eLCDIF 硬件会按 dotclk 周期性地从 `CUR_BUF`/`NEXT_BUF` 搬数据到 LCD 引脚，无需 CPU 干预刷新过程。
- **ARGB8888**：每像素 4 字节，`pixsize=4`。`CTRL1=0x7<<16` 表示传输时丢弃 A 通道只传 24 位 RGB，节省带宽。
- **单缓冲**：`CUR_BUF` 与 `NEXT_BUF` 指向同一地址，写 framebuffer 时可能出现撕裂；双缓冲需两块显存并通过切换 `NEXT_BUF` 实现页翻转。
- **极性配置**：本例 VSYNC/HSYNC 低电平有效、DOTCLK 上升沿有效、ENABLE 高电平有效（VGA 屏 DOTCLK 下降沿，需单独分支）。
- **背光控制**：LCD_BL 接 GPIO1_IO08，输出高电平点亮背光。背光可在 `lcdgpio_init` 末尾直接拉高，也可单独控制。
- **画点性能**：`lcd_drawpoint` 为 `inline`，编译时展开，减少函数调用开销；大面积填充建议直接用指针循环写而非逐点画。
- **字库依赖**：`lcd_showchar` 只支持 12/16/24/32 四种字号，其它值直接 `return`；中文字库需自行扩展。
- **坐标越界**：`lcd_fill` / `lcd_showchar` 内部有越界保护，超屏幕直接退出，避免写显存越界。
- **时钟精度**：不同屏幕对像素时钟要求不同，必须按屏幕规格书调整 `loopDiv/prediv/div`，否则会出现花屏、抖动或无法显示。

## RTC

I.MX6U 的 RTC（实时时钟）位于 **SNVS**（Secure Non-Volatile Storage，安全非易失性存储）模块内部。SNVS 有独立的电源域（可接纽扣电池），即使主电源掉电 RTC 仍能继续计时。本实验使用 SNVS 的低功耗 RTC 计数器，采用 **Unix 时间戳**（从 1970-01-01 00:00:00 UTC 起的累计秒数）作为内部存储格式，对外提供日期时间结构体的读写接口。

### 时间日期结构体与常量

```c
struct rtc_datetime
{
    unsigned short year;   /* 范围: 1970 ~ 2099  */
    unsigned char month;   /* 范围: 1 ~ 12       */
    unsigned char day;     /* 范围: 1 ~ 31       */
    unsigned char hour;    /* 范围: 0 ~ 23       */
    unsigned char minute;  /* 范围: 0 ~ 59       */
    unsigned char second;  /* 范围: 0 ~ 59       */
};
```

相关宏常量：

| 宏                     | 值      | 含义                          |
| ---------------------- | ------- | ----------------------------- |
| `SECONDS_IN_A_DAY`     | 86400   | 一天的秒数（24×60×60）        |
| `SECONDS_IN_A_HOUR`    | 3600    | 一小时的秒数                  |
| `SECONDS_IN_A_MINUTE`  | 60      | 一分钟的秒数                  |
| `DAYS_IN_A_YEAR`       | 365     | 平年天数                      |
| `YEAR_RANGE_START`     | 1970    | 支持的起始年份（Unix 纪元）   |
| `YEAR_RANGE_END`       | 2099    | 支持的结束年份                |

### SNVS 关键寄存器

RTC 功能涉及的 SNVS 寄存器主要有 4 个：

| 寄存器      | 全称                                      | 功能解读                                                                 | 在 RTC 驱动中的应用                                                                                               |
| ----------- | ----------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `HPCOMR`    | High Power Command Register               | **权限控制寄存器**。必须允许访问 SNVS 的 LPS 域寄存器，否则 RTC 不可用。  | 初始化时 `bit[31]` 置 1 允许访问 SNVS 寄存器；`bit[8]` 建议也置 1（需 NDA 文档说明，不置也可工作）。               |
| `LPCR`      | Low Power Control Register                | **RTC 控制寄存器**。bit0 为 RTC 使能开关。                               | `rtc_enable`：bit0 置 1 后轮询等待硬件生效；`rtc_disable`：bit0 清 0 后等待关闭。**设置时间前必须先关闭 RTC**。     |
| `LPSRTCMR`  | Low Power Secure Real Time Counter MSB    | **RTC 计数器高 16 位**。存放时间戳的 `bit[31:17]`。                      | 写时间：`seconds >> 17` 后写入；读时间：`(LPSRTCMR << 17)` 与低 15 位拼成完整秒数。                                |
| `LPSRTCLR`  | Low Power Secure Real Time Counter LSB    | **RTC 计数器低 16 位**。实际有效为 `bit[31:15]`，即低 15 位。            | 写时间：`seconds << 15` 后写入；读时间：`LPSRTCLR >> 15` 取得低 15 位，与高 16 位拼成完整秒数。                    |

**秒数拼接公式（32 位时间戳）**：

$$
seconds = (LPSRTCMR << 17) \mid (LPSRTCLR >> 15)
$$

RTC 计数器是一个 **47 位** 的自由运行计数器（MR 的 32 位 + LR 的 15 位 = 47 位），但本驱动只使用了其中的 **连续 32 位**（MR 的全部 32 位对应秒值高 32 位中的高 17 位？实际是把 32 位秒值写入 47 位计数器的中间连续 32 位，用移位保证对齐）。

### 闰年判断

Unix 时间戳与日期互换必须正确处理闰年。闰年规则：

- **能被 400 整除** → 闰年
- **能被 4 整除但不能被 100 整除** → 闰年
- 其他 → 平年

```c
unsigned char rtc_isleapyear(unsigned short year)
{
    if(year % 400 == 0)
        return 1;
    else if((year % 4 == 0) && (year % 100 != 0))
        return 1;
    else
        return 0;
}
```

### 日期 → 秒数（`rtc_coverdate_to_seconds`）

将 `rtc_datetime` 结构体转换为 1970 年起的累计秒数。核心思路：**先算总天数 → 天 × 86400 + 时分秒换算**。

#### 月份累计天数表

```c
/* 索引0和1未使用，索引m表示到第m-1个月月末的累计天数（平年） */
unsigned short monthdays[] = {0, 0, 31, 59, 90, 120, 151, 181, 212, 243, 273, 304, 334};
```

例如：`monthdays[3] = 59` 表示到 2 月末共 59 天（平年 1 月 31 + 2 月 28）。

#### 算法步骤

1. **累计整年的天数**：从 1970 遍历到目标年的前一年，每年加 365 天，闰年加 1 天。
2. **加上本年累计到上月的天数**：`monthdays[month]`，若目标年是闰年且月份 ≥ 3，额外加 1 天（补 2 月 29 日）。
3. **加上日**：`day - 1`（因为日期从 1 号开始，1 号当天是第 0 天偏移）。
4. **换算秒**：`days × 86400 + hour × 3600 + minute × 60 + second`。

**注意闰年修正的条件**：`rtc_isleapyear(i) && month >= 3`，其中 `i` 循环结束后正好等于目标年份。

### 秒数 → 日期（`rtc_convertseconds_to_datetime`）

将 32 位秒数还原为 `rtc_datetime`。核心思路：**先拿秒数算总天数和剩余秒 → 时分秒从剩余秒取 → 年/月/日从天数推**。

#### 算法步骤

1. **拆分天与秒**：
   - `days = seconds / 86400 + 1`（加 1 把"第 0 天"映射为日期 1 号）
   - `secondsRemaining = seconds % 86400`（当天剩余秒）
2. **求时分秒**：
   - `hour = secondsRemaining / 3600` → 剩余再取余
   - `minute = 剩余 / 60` → 再取余
   - `second = 剩余 % 60`
3. **求年份**：`year` 从 1970 开始，逐年年减天数（平年 365，闰年 366），直到剩余 `days` 不大于当年天数。
4. **求月份与日期**：闰年先把 2 月天数改成 29；从 1 月起逐月减天数，直到 `days` 落在当前月内，此时 `days` 的值就是几号。

### RTC 初始化流程（`rtc_init`）

```c
void rtc_init(void)
{
    SNVS->HPCOMR |= (1 << 31) | (1 << 8);   /* 打开 SNVS 访问权限 */
#if 0
    /* 首次使用需手动设置一次时间，正常运行后注释掉 */
    struct rtc_datetime rtcdate = {2018, 12, 13, 14, 52, 0};
    rtc_setdatetime(&rtcdate);
#endif
    rtc_enable();                           /* 使能 RTC，计数器开始跑 */
}
```

关键三步：
1. **开权限**：`HPCOMR.bit31 = 1`，这是前提，否则读写 LPSRTCMR/LPSRTCLR 无效。
2. **（可选）设初始时间**：第一次烧录时用 `rtc_setdatetime` 写一次时间，之后靠纽扣电池维持，无需再设。
3. **使能**：`rtc_enable()` 置 `LPCR.bit0 = 1`，RTC 计数器开始递增。

### 设置时间流程（`rtc_setdatetime`）

写 RTC 计数器寄存器时**必须先关闭 RTC**，否则写入无效，这是硬件要求：

```c
void rtc_setdatetime(struct rtc_datetime *datetime)
{
    unsigned int tmp = SNVS->LPCR;           /* 保存原使能状态 */
    rtc_disable();                           /* 1. 先关 RTC */

    unsigned int seconds = rtc_coverdate_to_seconds(datetime);
    SNVS->LPSRTCMR = (unsigned int)(seconds >> 17);   /* 2. 写高 16 位 */
    SNVS->LPSRTCLR = (unsigned int)(seconds << 15);   /* 3. 写低 15 位 */

    if (tmp & 0x1)                          /* 4. 原本开着的就恢复 */
        rtc_enable();
}
```

### 读取时间流程（`rtc_getdatetime`）

```c
unsigned int rtc_getseconds(void)
{
    return (SNVS->LPSRTCMR << 17) | (SNVS->LPSRTCLR >> 15);
}

void rtc_getdatetime(struct rtc_datetime *datetime)
{
    u64 seconds = rtc_getseconds();
    rtc_convertseconds_to_datetime(seconds, datetime);
}
```

**寄存器读取顺序注意**：在某些硬件中，读取 LPSRTCMR 会触发 LPSRTCLR 的锁存（防止跨 15 位边界时高低 15 位不一致）。本驱动直接按"先 MR 后 LR"的顺序读，即可保证 32 位秒数的原子性。

### main 使用示例

```c
int main(void)
{
    unsigned char key = 0;
    int i = 3, t = 0;
    char buf[160];
    struct rtc_datetime rtcdate;

    int_init(); imx6u_clkinit(); delay_init(); clk_enable();
    led_init(); beep_init(); uart_init(); lcd_init();
    rtc_init();                              /* 初始化 RTC */

    /* 阶段一：3秒倒计时，期间按 KEY0 可重置 RTC 时间为 2018/1/15 16:23:00 */
    while(1) {
        if(t == 100) {                       /* 每 100×10ms = 1s 到 */
            t = 0;
            sprintf(buf, "will be running %ds......", i--);
            lcd_show_string(50, 90, 300, 16, 16, buf);
            if(i < 0) break;
        }
        key = key_getvalue();
        if(key == KEY0_VALUE) {              /* 按键触发写入初始时间 */
            rtcdate.year = 2018;
            rtcdate.month = 1;
            rtcdate.day = 15;
            rtcdate.hour = 16;
            rtcdate.minute = 23;
            rtcdate.second = 0;
            rtc_setdatetime(&rtcdate);
            break;
        }
        delayms(10); t++;
    }

    /* 阶段二：每秒刷新一次时间到 LCD */
    while(1) {
        rtc_getdatetime(&rtcdate);
        sprintf(buf, "%d/%d/%d %d:%d:%d",
                rtcdate.year, rtcdate.month, rtcdate.day,
                rtcdate.hour, rtcdate.minute, rtcdate.second);
        lcd_fill(50, 110, 300, 130, tftlcd_dev.backcolor);
        lcd_show_string(50, 110, 250, 16, 16, buf);
        led_switch(LED0, !state);
        delayms(1000);
    }
}
```

### 关键点

- **SNVS 独立电源域**：SNVS 可由纽扣电池供电（VDD_SNVS_IN 引脚），主电源掉电后 RTC 继续计时，这是 RTC 的核心价值。
- **HPCOMR.bit31 前置条件**：操作 RTC 计数器前必须先把该位置 1，否则 LPSRTCMR/LPSRTCLR 读写都无效，属于常见坑点。
- **设置时间必须关 RTC**：`LPCR.bit0 = 0` 后才能写 LPSRTCMR / LPSRTCLR，写完恢复使能。忘记关直接写 → 时间写不进去。
- **32 位秒数对齐方式**：47 位计数器中使用了中间连续 32 位，写入时秒值 `<<15` 放到 `[46:15]` 位段，读取时对应移位还原。只要读写一致，对应用层透明。
- **首次烧录时间设置**：出厂 RTC 秒数为 0，对应日期 1970/1/1。第一次使用时必须手动调用 `rtc_setdatetime` 写一次当前时间，之后靠电池保持。也可改成从串口/按键交互输入时间。
- **闰年边界**：`rtc_coverdate_to_seconds` 中闰年补一天仅在 `month >= 3` 时生效，`rtc_convertseconds_to_datetime` 中对闰年 2 月独立改 `daysPerMonth[2]=29`，两者必须对应，否则 2 月 29 日会算错。
- **时间读取原子性**：必须遵循"先读 LPSRTCMR 后读 LPSRTCLR"的顺序，I.MX6U 硬件在读 MR 时会锁存 LR，保证两次读到的是同一时刻的值，不会出现跨边界撕裂（秒值高 16 位进位前后的不一致）。
- **year 范围 1970~2099**：32 位有符号时间戳到 2038 年溢出（Y2038 问题），本例使用 `unsigned int` 无符号 32 位可到 2106 年，但驱动常量限制到 2099 年；若需扩展到更远时间需改用 64 位变量。

## I2C

I.MX6U 内置 4 路独立 **I2C 控制器**，支持主/从模式、标准（100K）/快速（400K）模式、7/10 位地址、DMA 与中断。本实验使用 **I2C1 主模式 + 轮询**驱动板载 **AP3216C**（光感/距离/红外三合一传感器，7 位地址 `0x1E`），不使用 I2C 中断，靠反复读取 `I2SR` 状态位推进传输流程。

### 核心数据结构

```c
typedef struct {
  __IO uint16_t IADR;   /**< I2C Address Register,           offset: 0x0 */
  __IO uint16_t IFDR;   /**< I2C Frequency Divider Register,  offset: 0x4 */
  __IO uint16_t I2CR;   /**< I2C Control Register,            offset: 0x8 */
  __IO uint16_t I2SR;   /**< I2C Status Register,             offset: 0xC */
  __IO uint16_t I2DR;   /**< I2C Data Register,               offset: 0x10 */
} I2C_Type;
```

传输参数统一封装在 `i2c_transfer` 结构体里，由 `i2c_master_transfer` 统一调度：

```c
enum i2c_direction { kI2C_Write = 0x0, kI2C_Read = 0x1 };

struct i2c_transfer {
    unsigned char slaveAddress;            /* 7位从机地址            */
    enum i2c_direction direction;          /* 传输方向               */
    unsigned int  subaddress;              /* 寄存器子地址           */
    unsigned char subaddressSize;          /* 子地址字节数(1/2/3/4)  */
    unsigned char *volatile data;          /* 数据缓冲区             */
    volatile unsigned int dataSize;        /* 数据长度               */
};
```

状态返回值宏定义：

| 宏                          | 值 | 含义           |
| --------------------------- | -- | -------------- |
| `I2C_STATUS_OK`             | 0  | 传输正常       |
| `I2C_STATUS_BUSY`           | 1  | 总线忙         |
| `I2C_STATUS_IDLE`           | 2  | 总线空闲       |
| `I2C_STATUS_NAK`            | 3  | 从机无应答     |
| `I2C_STATUS_ARBITRATIONLOST`| 4  | 仲裁丢失       |
| `I2C_STATUS_TIMEOUT`        | 5  | 超时           |
| `I2C_STATUS_ADDRNAK`        | 6  | 读重启后地址NAK|

### 关键寄存器

| 寄存器 | 偏移量 | 全称                       | 功能解读                         | 在 I2C 驱动中的应用                                                                                                                       |
| ------ | ------ | -------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `IADR` | 0x0    | Address Register           | 从机地址寄存器（仅从模式用）。   | 主模式下不使用。                                                                                                                          |
| `IFDR` | 0x4    | Frequency Divider Register | 分频寄存器。bit5:0 为 IC 分频值。| **设定波特率**：I2C 时钟源 = PERCLK_ROOT = 66MHz。目标 100K → 66M/100K=660，查参考手册表 29-3 无 660，取最近值 640 对应 IC=`0x15`。        |
| `I2CR` | 0x8    | Control Register           | 控制寄存器。                     | bit7 **IEN** I2C使能（访问寄存器前必须先置1）；bit5 **MSTA** 主/从模式（1=主，产生START/STOP）；bit4 **MTX** 1=发送 0=接收；bit3 **TXAK** 1=不回ACK；bit2 **RSTA** 产生重复START。 |
| `I2SR` | 0xC    | Status Register            | 状态寄存器。                     | bit7 **ICF** 传输完成；bit5 **IBB** 总线忙；bit4 **IAL** 仲裁丢失（W1C）；bit1 **IIF** 中断挂起（W1C）；bit0 **RXAK** 1=收到NAK。          |
| `I2DR` | 0x10   | Data Register              | 数据寄存器。                     | 写：发送一字节（首字节为地址+R/W）；读：读取收到的字节。**读 I2DR 会触发下一字节的接收**，因此读流程中第一次读必须"假读"启动接收。            |

### 波特率计算

I2C 时钟链路：

```
OSC24M → PLL → PERCLK_ROOT(66MHz) → IFDR分频 → I2C模块时钟
```

**模块时钟 = 66MHz / IC分频值**，分频值并非连续，必须查参考手册表 29-3 取最近值：

| 目标波特率 | 理想分频 | 表29-3最近值 | IC字段值 | 实际波特率 |
| ---------- | -------- | ------------ | -------- | ---------- |
| 100K       | 660      | 640          | 0x15     | 103.125K   |
| 400K       | 165      | 160          | 0x1B     | 412.5K     |

本例 `IFDR = 0x15 << 0`，对应 640 分频，实际约 103K，落在 100K±10% 容差内。

### I2C 初始化（`i2c_init`）

```c
void i2c_init(I2C_Type *base)
{
    base->I2CR &= ~(1 << 7);    /* 1. 先关 I2C，否则后续寄存器配置无效 */
    base->IFDR = 0X15 << 0;     /* 2. 设分频 640，波特率 ~100K        */
    base->I2CR |= (1 << 7);     /* 3. 再开 I2C                        */
}
```

三步：**关 → 设分频 → 开**。`I2CR.IEN` 是访问其他寄存器的前置条件，配置前必须先关闭。

### IO 初始化（`ap3216c_init` 中完成）

I2C1 复用 UART4 的两根引脚，需开 SION（软件输入使能）以便硬件回读总线状态：

```c
IOMUXC_SetPinMux(IOMUXC_UART4_TX_DATA_I2C1_SCL, 1);  /* 第2个参数1=开SION */
IOMUXC_SetPinMux(IOMUXC_UART4_RX_DATA_I2C1_SDA, 1);
IOMUXC_SetPinConfig(IOMUXC_UART4_TX_DATA_I2C1_SCL, 0x70B0);
IOMUXC_SetPinConfig(IOMUXC_UART4_RX_DATA_I2C1_SDA, 0X70B0);
```

电气属性 `0x70B0` 各位含义：
- bit16 HYS=0 关迟滞
- bit15:14 = 01 默认 47K 上拉（I2C 必须上拉）
- bit13 PUE=1 选 pull、bit12 PKE=1 使能 pull/keeper
- bit11 ODE=0（I2C 复用功能时开漏由控制器管，此处 PAD 可关）
- bit7:6 = 10 速度 100MHz
- bit5:3 = 110 驱动 R0/6
- bit0 = 1 高转换率

### 主机传输统一入口（`i2c_master_transfer`）

此函数是整个 I2C 驱动的核心调度器，把 `i2c_transfer` 结构体翻译成底层 START/写子地址/读或写/STOP 的时序：

```
i2c_master_transfer(base, xfer)
  ├─ 清 I2SR 标志位，等待总线空闲(ICF=1)
  ├─ 方向预处理：若读操作且有子地址，先按"写"发START
  ├─ i2c_master_start()           发START + 从机地址
  ├─ 等待 IIF=1，检查错误(NAK/仲裁丢失)
  ├─ 若 subaddressSize>0：
  │    循环写子地址字节(高位先发)，每次写后检查ACK
  │    若是读操作：i2c_master_repeated_start() 发重复START + 从机地址+R
  ├─ 若 direction==Write：i2c_master_write()  写数据 + STOP
  └─ 若 direction==Read ：i2c_master_read()   读数据 + STOP
```

**关键点：读操作要两次 START**。第一次 START 以"写"方向发从机地址 + 寄存器子地址，告诉从机"我要读哪个寄存器"；然后用 `i2c_master_repeated_start` 发重复 START + 从机地址 + R，切换为读方向开始拉数据。两次 START 之间不能发 STOP，否则从机会释放寄存器指针。

### START / 重复 START / STOP

```c
/* START：从机地址左移1位，最低位拼R/W */
base->I2CR |= (1<<5) | (1<<4);                 /* MSTA=1 主模式, MTX=1 发送 */
base->I2DR = ((uint32_t)address << 1) | (read?1:0);

/* 重复 START：在已占用总线时再发一次START */
base->I2CR |= (1<<4) | (1<<2);                 /* MTX=1, RSTA=1 产生重复START */
base->I2DR = ((uint32_t)address << 1) | (read?1:0);

/* STOP：清 MSTA/MTX/TXAK 三位，等待 IBB=0 总线释放 */
base->I2CR &= ~((1<<5) | (1<<4) | (1<<3));
while(base->I2SR & (1<<5)) { if(--timeout==0) return TIMEOUT; }
```

**地址帧格式**：`[7位从机地址][1位R/W]`，写=0，读=1。所以代码里 `address << 1 | direction`。

### 写数据流程（`i2c_master_write`）

```c
while(!(base->I2SR & (1 << 7)));        /* 等 ICF=1 传输完成     */
base->I2SR &= ~(1 << 1);                /* 清 IIF               */
base->I2CR |= 1 << 4;                   /* MTX=1 发送模式       */
while(size--) {
    base->I2DR = *buf++;                /* 写数据寄存器触发发送 */
    while(!(base->I2SR & (1 << 1)));    /* 等 IIF=1 字节传完    */
    base->I2SR &= ~(1 << 1);            /* 清 IIF（W1C）        */
    if(i2c_check_and_clear_error(base, base->I2SR)) break;  /* NAK就停 */
}
i2c_master_stop(base);                  /* 发STOP               */
```

每个字节发送后都检查 `RXAK`：从机回 ACK 说明继续，回 NAK 说明从机不认，立即 STOP 退出。

### 读数据流程（`i2c_master_read`）

读流程比写复杂，核心是 **"假读启动 + 倒数第二字节发NACK + 最后一字节后STOP"**：

```c
while(!(base->I2SR & (1 << 7)));                 /* 等传输完成          */
base->I2SR &= ~(1 << 1);                         /* 清 IIF             */
base->I2CR &= ~((1<<4) | (1<<3));                /* MTX=0 接收, TXAK=0 回ACK */

if(size == 1) base->I2CR |= (1 << 3);            /* 只收1字节时直接发NACK */

dummy = base->I2DR;                              /* 假读！触发第一个字节接收 */

while(size--) {
    while(!(base->I2SR & (1 << 1)));             /* 等 IIF=1           */
    base->I2SR &= ~(1 << 1);                     /* 清 IIF             */
    if(size == 0) i2c_master_stop(base);         /* 最后一字节前发STOP */
    if(size == 1) base->I2CR |= (1 << 3);        /* 倒数第二字节发NACK */
    *buf++ = base->I2DR;                         /* 读真实数据         */
}
```

**三个关键时序点**：

1. **假读**：读 `I2DR` 会触发下一字节接收。进入读流程后必须先做一次 `dummy = base->I2DR` 启动接收，否则从机不会发数据。
2. **倒数第二字节置 TXAK=1**：主机要在**收到倒数第二个字节之前**就把 TXAK 拉高，这样收到倒数第二个字节时回 NAK，告诉从机"别再发了"。
3. **最后一字节前发 STOP**：在读取最后一个字节**之前**发 STOP，主机释放 SCL/SDA，读 `I2DR` 拿到最后一个字节后总线已空闲。

顺序错位会导致多收一字节或从机锁死总线，是 I2C 轮询读最容易踩的坑。

### 错误处理（`i2c_check_and_clear_error`）

```c
if(status & (1<<4)) {                            /* IAL 仲裁丢失     */
    base->I2SR &= ~(1<<4);                       /* W1C 清除         */
    base->I2CR &= ~(1 << 7);                     /* 关 I2C 复位控制器*/
    base->I2CR |= (1 << 7);                      /* 重新开           */
    return I2C_STATUS_ARBITRATIONLOST;
}
else if(status & (1 << 0))                       /* RXAK 收到NAK     */
    return I2C_STATUS_NAK;
return I2C_STATUS_OK;
```

- **仲裁丢失（IAL）**：多主总线竞争失败，必须关开 I2C 复位控制器内部状态机，否则后续传输全乱。
- **NAK（RXAK）**：从机不应答，通常是地址错或寄存器不存在，由调用方决定是否 STOP 退出。

### AP3216C 应用示例

AP3216C 是 I2C 接口的三合一传感器（IR + ALS + PS），7 位地址 `0x1E`，内部寄存器 8 位地址访问。驱动封装了 `writeonebyte` / `readonebyte` 两个简单 API：

```c
/* 写一字节：组 i2c_transfer 后调 i2c_master_transfer */
unsigned char ap3216c_writeonebyte(unsigned char addr, unsigned char reg, unsigned char data)
{
    unsigned char writedata = data;
    struct i2c_transfer xfer;
    xfer.slaveAddress    = addr;
    xfer.direction       = kI2C_Write;
    xfer.subaddress      = reg;
    xfer.subaddressSize  = 1;
    xfer.data            = &writedata;
    xfer.dataSize        = 1;
    return i2c_master_transfer(I2C1, &xfer) ? 1 : 0;
}

/* 读一字节：方向改 kI2C_Read，data 改为接收缓冲 */
unsigned char ap3216c_readonebyte(unsigned char addr, unsigned char reg)
{
    unsigned char val = 0;
    struct i2c_transfer xfer;
    xfer.slaveAddress    = addr;
    xfer.direction       = kI2C_Read;
    xfer.subaddress      = reg;
    xfer.subaddressSize  = 1;
    xfer.data            = &val;
    xfer.dataSize        = 1;
    i2c_master_transfer(I2C1, &xfer);
    return val;
}
```

初始化序列（`ap3216c_init`）：

1. 配置 I2C1 引脚复用 + 电气属性（47K 上拉）
2. `i2c_init(I2C1)` 初始化控制器
3. 写 `0x04` 到配置寄存器 `0x00` 复位 AP3216C
4. `delayms(50)` 等复位完成（手册要求 ≥10ms）
5. 写 `0x03` 开启 ALS + PS + IR
6. 回读 `0x00` 确认是 `0x03`，是则初始化成功

读数据（`ap3216c_readdata`）：连续读 `0x0A~0x0F` 共 6 字节，按手册拼接 IR/ALS/PS 三个 16 位值，注意 IR/PS 的最高位是数据有效标志位，为 1 表示溢出无效要丢弃。

### main 使用示例

```c
int main(void)
{
    unsigned short ir, als, ps;
    unsigned char state = OFF;

    int_init(); imx6u_clkinit(); delay_init(); clk_enable();
    led_init(); beep_init(); uart_init(); lcd_init();

    tftlcd_dev.forecolor = LCD_RED;
    lcd_show_string(30, 50, 200, 16, 16, "ALPHA-IMX6U IIC TEST");
    lcd_show_string(30, 70, 200, 16, 16, "AP3216C TEST");

    while(ap3216c_init()) {                  /* 检测不到AP3216C就一直提示 */
        lcd_show_string(30, 130, 200, 16, 16, "AP3216C Check Failed!");
        delayms(500);
        lcd_show_string(30, 130, 200, 16, 16, "Please Check!        ");
        delayms(500);
    }

    lcd_show_string(30, 130, 200, 16, 16, "AP3216C Ready!");
    lcd_show_string(30, 160, 200, 16, 16, " IR:");
    lcd_show_string(30, 180, 200, 16, 16, " PS:");
    lcd_show_string(30, 200, 200, 16, 16, " ALS:");
    tftlcd_dev.forecolor = LCD_BLUE;
    while(1) {
        ap3216c_readdata(&ir, &ps, &als);
        lcd_shownum(30 + 32, 160, ir,  5, 16);
        lcd_shownum(30 + 32, 180, ps,  5, 16);
        lcd_shownum(30 + 32, 200, als, 5, 16);
        delayms(120);
        state = !state;
        led_switch(LED0, state);
    }
}
```

**采样间隔 120ms**：AP3216C 同时开 ALS+IR+PS 时，两次数据刷新间隔需 ≥112.5ms，否则读到的还是旧值。

### 关键点

- **轮询模式**：本实验不使用 I2C 中断，全靠 `while(!(I2SR & (1<<1)))` 忙等 IIF 推进流程，简单但 CPU 占用高，适合调试。生产环境建议用中断或 DMA。
- **I2CR.IEN 前置**：访问任何 I2C 寄存器前必须先 `I2CR |= (1<<7)` 使能 I2C，配置 IFDR 等寄存器前又要先关 IEN，这是硬件要求。
- **IFDR 分频查表**：分频值不是连续的，必须查参考手册表 29-3 取最近值，不能直接算个值写进去。
- **读流程的假读**：进入 `i2c_master_read` 后第一次读 `I2DR` 是**假读**，目的是触发首字节接收，读到的值是垃圾必须丢弃。
- **NACK 时序**：主机要在**倒数第二字节接收前**就把 `TXAK` 置 1，而不是收到最后一字节后再处理。I2C 协议规定 ACK/NACK 是在字节第 9 个时钟由主机发出，必须在从机发完最后一字节前就准备好。
- **读操作两次 START**：读带子地址的从机寄存器必须 `START→写地址+W→写子地址→RepeatedSTART→写地址+R→读数据→STOP`，中间不能 STOP。
- **状态位 W1C**：`I2SR` 的 `IAL`、`IIF` 都是写 1 清零，直接 `I2SR &= ~(1<<x)` 是因为写 0 不影响、写 1 才清，等价于 W1C。
- **仲裁丢失复位**：发生 IAL 后必须关开 I2C 复位内部状态机，否则总线可能锁死，后续所有传输都失败。
- **AP3216C 数据有效位**：IR 低字节 bit7、PS 低字节 bit6 是溢出标志，为 1 时该次数据无效要清零，不能直接用。
- **多字节读**：`ap3216c_readdata` 用循环读 6 个寄存器，每次都是完整 START→子地址→RepeatedSTART→读→STOP，效率低但实现简单。优化方案可改成一次 burst read 连续读 6 字节。

## SPI

I.MX6U 内置 4 路独立 **ECSPI**（Enhanced Configurable SPI，增强型可配置 SPI）控制器，支持主/从模式、全双工、4 个片选 SS0~SS3、可变突发长度（1~4096 bit）、DMA 与中断。本实验使用 **ECSPI3 主模式 + 轮询**驱动板载 **ICM20608**（六轴传感器：3 轴加速度计 + 3 轴陀螺仪 + 温度，挂在 SS0 上），不使用 SPI 中断，**片选信号由 GPIO 手动控制**而非由 ECSPI 自动管理，靠反复读取 `STATREG` 状态位推进传输。

### 核心数据结构

```c
typedef struct {
  __I  uint32_t RXDATA;    /**< Receive Data Register,            offset: 0x0  */
  __O  uint32_t TXDATA;    /**< Transmit Data Register,           offset: 0x4  */
  __IO uint32_t CONREG;    /**< Control Register,                 offset: 0x8  */
  __IO uint32_t CONFIGREG; /**< Config Register,                  offset: 0xC  */
  __IO uint32_t INTREG;    /**< Interrupt Control Register,       offset: 0x10 */
  __IO uint32_t DMAREG;    /**< DMA Control Register,             offset: 0x14 */
  __IO uint32_t STATREG;   /**< Status Register,                  offset: 0x18 */
  __IO uint32_t PERIODREG; /**< Sample Period Control Register,   offset: 0x1C */
  __IO uint32_t TESTREG;   /**< Test Control Register,            offset: 0x20 */
  __O  uint32_t MSGDATA;   /**< Message Data Register,            offset: 0x40 */
} ECSPI_Type;
```

ECSPI 的 4 路片选 SS0~SS3 共享同一个控制器，但每路有独立的时钟极性/相位、片选极性配置（在 `CONFIGREG` 中按通道分组）。本驱动只用通道 0。

### 关键寄存器

| 寄存器       | 偏移量 | 全称                       | 功能解读                         | 在 SPI 驱动中的应用                                                                                                                                                          |
| ------------ | ------ | -------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RXDATA`     | 0x0    | Receive Data Register      | 接收数据寄存器。只读。           | **接收核心**：每次突发传输完成后，从机返回的数据存于此。`spich0_readwrite_byte` 在 `STATREG.RR=1` 后读取该寄存器返回收到的字节。                                              |
| `TXDATA`     | 0x4    | Transmit Data Register     | 发送数据寄存器。只写。           | **发送核心**：写入数据即触发一次突发传输（前提是 `CONREG.SMC=1`）。写 32 位但实际发送的位数由 `CONREG.BURST_LENGTH` 决定（本例 7 表示 8 bit）。                                  |
| `CONREG`     | 0x8    | Control Register           | 控制寄存器。                     | bit0 **EN** 使能 ECSPI；bit3 **SMC** 启动模式（1=写 TXDATA 立即触发突发）；bit[7:4] **CHANNEL_MODE** 通道模式（4 位一组，通道 0 主模式 = 0x1）；bit[15:12] **POST_DIVIDER** 后分频；bit[11:8] **PRE_DIVIDER** 预分频；bit[19:18] **CHANNEL_SELECT** 当前通道选择；bit[31:20] **BURST_LENGTH** 突发长度（写入 `长度-1`，本例 `7` 表示 8 bit）。 |
| `CONFIGREG`  | 0xC    | Config Register            | 通道配置寄存器。每 4 位一组对应一个通道。 | bit0 **SCLK_PHA[0]** 相位（CPHA，0=第一边沿采样）；bit4 **SCLK_POL[0]** 极性（CPOL，0=空闲低电平）；bit8 **SS_CTL[0]** 片选波形（SMC=1 时无效）；bit12 **SS_POL[0]** 片选极性（0=低有效）；bit16 **SCLK_CTL[0]** 数据线空闲电平；bit20 **DATA_CTL[0]** 时钟线空闲电平。本例全 0 → **MODE 0（CPOL=0, CPHA=0）**。 |
| `INTREG`     | 0x10   | Interrupt Control Register | 中断使能寄存器。                 | **轮询模式下不使用**。仅在需要 TXFIFO 空满 / RXFIFO 数据就绪 / 帧完成等中断时配置。                                                                                          |
| `DMAREG`     | 0x14   | DMA Control Register       | DMA 控制寄存器。                 | **本例不使用**。ECSPI 支持 TX/RX 方向的 DMA 请求，本驱动用纯轮询。                                                                                                          |
| `STATREG`    | 0x18   | Status Register            | 状态寄存器。                     | bit0 **TC** TXFIFO 空且无数据在传（1=可发送）；bit2 **BO** 字节错位；bit3 **RR** RXFIFO 有数据（1=可读取）；bit5 **RRDY** 轮询接收就绪；bit6 **TDR** TXFIFO 需求；bit7 **TF`** TXFIFO 满。本驱动靠 bit0 与 bit3 推进收发。 |
| `PERIODREG`  | 0x1C   | Sample Period Control      | 采样周期控制寄存器。             | bit[14:0] **SAMPLE_PERIOD** 连续传输间隔（0x2000，SPI CLK=6MHz 时 ≈0.8192ms 间隔）；bit15 **CS_RCVR** 片选恢复时间时钟源（0=SPI CLK）；bit[21:16] **CS_DA** 片选去断言延时（0~63）。 |
| `TESTREG`    | 0x20   | Test Control Register      | 测试寄存器。                     | **本例不使用**。用于内部测试与调试。                                                                                                                                       |
| `MSGDATA`    | 0x40   | Message Data Register      | 消息数据寄存器。只写。           | **本例不使用**。用于多消息 DMA 模式下的消息描述符写入。                                                                                                                    |

### SPI 时钟配置

ECSPI 时钟链路：

```
pll3_sw_clk(480MHz) → /8 → ECSPI_SRC_CLK(60MHz) → PRE_DIVIDER → POST_DIVIDER(2^n) → SPI_CLK
```

**SPI 时钟计算公式**：

$$
SPICLK = \frac{SourceCLK}{(PRE\_DIVIDER + 1) \times 2^{POST\_DIVIDER}}
$$

本例目标 6MHz：`SourceCLK = 60MHz`，取 `PRE_DIVIDER = 9`、`POST_DIVIDER = 0`：

$$
SPICLK = \frac{60000000}{(9+1) \times 2^0} = \frac{60000000}{10} = 6MHz
$$

对应代码：

```c
base->CONREG &= ~((0XF << 12) | (0XF << 8));  /* 清 PRE_DIVIDER 与 POST_DIVIDER */
base->CONREG |= (0X9 << 12);                   /* PRE_DIVIDER=9, POST_DIVIDER 保持 0 */
```

**注意**：`PRE_DIVIDER` 写入的是 `分频值 - 1`（与 UART 的 `UBMR+1`、I2C 的查表不同），而 `POST_DIVIDER` 是 `2^n` 中的指数 `n`（0~15），不是分频值本身。

### SPI 初始化（`spi_init`）

```c
void spi_init(ECSPI_Type *base)
{
    /* 1. CONREG：使能 + SMC + 通道0主模式 + 突发长度8bit */
    base->CONREG = 0;
    base->CONREG |= (1 << 0) | (1 << 3) | (1 << 4) | (7 << 20);
    /*    EN=1      SMC=1     CH0主模式   BURST_LENGTH=7(=8bit)  */

    /* 2. CONFIGREG：全 0 → MODE 0 (CPOL=0, CPHA=0)，片选低有效 */
    base->CONFIGREG = 0;

    /* 3. PERIODREG：采样间隔 0x2000，连续读时每次间隔约 0.8ms */
    base->PERIODREG = 0X2000;

    /* 4. 时钟分频：PRE_DIVIDER=9 → SPI_CLK = 60M/(9+1) = 6MHz */
    base->CONREG &= ~((0XF << 12) | (0XF << 8));
    base->CONREG |= (0X9 << 12);
}
```

**四步**：配置控制寄存器 → 配置通道相位/极性 → 配置采样周期 → 配置时钟分频。

### IO 与片选初始化（`icm20608_init` 前半段）

ECSPI3 复用 UART2 的引脚，**片选 CS 用 GPIO1_IO20 手动控制**（不交给 ECSPI 自动管理）：

```c
/* SPI 三根信号线：复用 UART2 引脚，关 SION（输出方向无需回读） */
IOMUXC_SetPinMux(IOMUXC_UART2_RX_DATA_ECSPI3_SCLK, 0);  /* SCLK */
IOMUXC_SetPinMux(IOMUXC_UART2_CTS_B_ECSPI3_MOSI, 0);    /* MOSI */
IOMUXC_SetPinMux(IOMUXC_UART2_RTS_B_ECSPI3_MISO, 0);    /* MISO */
IOMUXC_SetPinConfig(IOMUXC_UART2_RX_DATA_ECSPI3_SCLK, 0x10B1);
IOMUXC_SetPinConfig(IOMUXC_UART2_CTS_B_ECSPI3_MOSI, 0x10B1);
IOMUXC_SetPinConfig(IOMUXC_UART2_RTS_B_ECSPI3_MISO, 0x10B1);

/* 片选 CS：配成 GPIO 输出，由软件控制 */
IOMUXC_SetPinMux(IOMUXC_UART2_TX_DATA_GPIO1_IO20, 0);
IOMUXC_SetPinConfig(IOMUXC_UART2_TX_DATA_GPIO1_IO20, 0X10B0);
cs_config.direction = kGPIO_DigitalOutput;
cs_config.outputLogic = 0;
gpio_init(GPIO1, 20, &cs_config);
```

电气属性 `0x10B1`（SPI 信号线）各位含义：
- bit16 HYS=0 关迟滞
- bit15:14 = 00 默认 100K 下拉
- bit13 PUE=0 选 keeper、bit12 PKE=1 使能
- bit11 ODE=0 关开漏
- bit7:6 = 10 速度 100MHz
- bit5:3 = 110 驱动 R0/6
- bit0 = 1 高转换率

片选引脚 `0x10B0` 与上类似，仅 bit0=0 用普通转换率（CS 翻转慢，无需高转换率）。

### 单字节收发（`spich0_readwrite_byte`）

SPI 是**全双工**协议，发送一字节的同时会收到一字节。该函数把"发一字节并读回一字节"封装成原子操作：

```c
unsigned char spich0_readwrite_byte(ECSPI_Type *base, unsigned char txdata)
{
    uint32_t spirxdata = 0;
    uint32_t spitxdata = txdata;

    /* 选择通道 0（CONREG.CHANNEL_SELECT） */
    base->CONREG &= ~(3 << 18);
    base->CONREG |= (0 << 18);

    while((base->STATREG & (1 << 0)) == 0){}  /* 等 STATREG.TC=1，TXFIFO 空 */
    base->TXDATA = spitxdata;                  /* 写入触发一次 8bit 突发传输 */

    while((base->STATREG & (1 << 3)) == 0){}  /* 等 STATREG.RR=1，RXFIFO 有数据 */
    spirxdata = base->RXDATA;                  /* 读取从机返回的数据 */
    return spirxdata;
}
```

**两段等待**：
1. **发送前**：等 `STATREG.TC=1` 确认 TXFIFO 空且上一笔传输已完成，避免覆盖未发出的数据。
2. **发送后**：等 `STATREG.RR=1` 确认 RXFIFO 收到数据，因为 SPI 全双工，发一个字节必然收到一个字节（从机若没数据可发则回 `0xFF`）。

**纯发场景**：调用方传入要发的字节，忽略返回值即可。
**纯收场景**：调用方传入 `0xFF`（dummy 字节，从机忽略 MOSI 内容），读取返回值即可。

### ICM20608 寄存器读写约定

ICM20608 在 SPI 模式下，**寄存器地址只占低 7 位，bit7 是读/写标志位**：

- 写寄存器：`reg &= ~0x80`（bit7 清 0）
- 读寄存器：`reg |= 0x80`（bit7 置 1）

每次寄存器访问的时序为：**CS 拉低 → 发地址字节 → 发/读数据字节 → CS 拉高**。

```c
/* 片选宏：通过 GPIO1_IO20 控制 SS */
#define ICM20608_CSN(n)  (n ? gpio_pinwrite(GPIO1, 20, 1) : gpio_pinwrite(GPIO1, 20, 0))

/* 写一字节 */
void icm20608_write_reg(unsigned char reg, unsigned char value)
{
    reg &= ~0X80;                  /* bit7=0 表示写 */
    ICM20608_CSN(0);               /* CS 拉低，选中从机 */
    spich0_readwrite_byte(ECSPI3, reg);    /* 发寄存器地址 */
    spich0_readwrite_byte(ECSPI3, value);  /* 发要写入的值 */
    ICM20608_CSN(1);               /* CS 拉高，结束传输 */
}

/* 读一字节 */
unsigned char icm20608_read_reg(unsigned char reg)
{
    unsigned char reg_val;
    reg |= 0X80;                   /* bit7=1 表示读 */
    ICM20608_CSN(0);
    spich0_readwrite_byte(ECSPI3, reg);        /* 发寄存器地址 */
    reg_val = spich0_readwrite_byte(ECSPI3, 0XFF);  /* dummy 字节，读回数据 */
    ICM20608_CSN(1);
    return reg_val;
}
```

**连续多字节读**（`icm20608_read_len`）：一次 CS 拉低期间循环调用 `spich0_readwrite_byte(ECSPI3, 0xFF)`，每发一个 dummy 就收到一个字节。地址自增由 ICM20608 自动完成，比逐字节读（每次都拉一次 CS）效率高得多。

### ICM20608 初始化流程（`icm20608_init`）

1. **配 IO**：ECSPI3 三根信号线复用 + GPIO1_IO20 作片选
2. **`spi_init(ECSPI3)`**：初始化 ECSPI3 控制器
3. **复位**：写 `0x80` 到 `PWR_MGMT_1`，`delayms(50)` 等复位完成
4. **唤醒**：写 `0x01` 到 `PWR_MGMT_1`，关闭睡眠模式，自动选择时钟
5. **读 WHO_AM_I**（`0x75`）：应为 `0xAF`（ICM20608G）或 `0xAE`（ICM20608D），不匹配则返回 1 表示失败
6. **配置量程与滤波**：
   - `SMPLRT_DIV = 0x00`：输出速率 = 内部采样率
   - `GYRO_CONFIG = 0x18`：陀螺仪 ±2000dps
   - `ACCEL_CONFIG = 0x18`：加速度计 ±16g
   - `CONFIG = 0x04`：陀螺仪低通 BW=20Hz
   - `ACCEL_CONFIG2 = 0x04`：加速度计低通 BW=21.2Hz
   - `PWR_MGMT_2 = 0x00`：打开加速度计与陀螺仪所有轴
   - `LP_MODE_CFG = 0x00`：关闭低功耗
   - `FIFO_EN = 0x00`：关闭 FIFO

### 数据读取与换算（`icm20608_getdata`）

一次性从 `ACCEL_XOUT_H(0x3B)` 起连续读 14 字节，依次为加速度 XYZ / 温度 / 陀螺仪 XYZ 的高低字节：

```c
unsigned char data[14];
icm20608_read_len(ICM20_ACCEL_XOUT_H, data, 14);

icm20608_dev.accel_x_adc = (signed short)((data[0] << 8) | data[1]);
icm20608_dev.accel_y_adc = (signed short)((data[2] << 8) | data[3]);
icm20608_dev.accel_z_adc = (signed short)((data[4] << 8) | data[5]);
icm20608_dev.temp_adc    = (signed short)((data[6] << 8) | data[7]);
icm20608_dev.gyro_x_adc  = (signed short)((data[8] << 8) | data[9]);
icm20608_dev.gyro_y_adc  = (signed short)((data[10] << 8) | data[11]);
icm20608_dev.gyro_z_adc  = (signed short)((data[12] << 8) | data[13]);
```

**量程换算**（扩大 100 倍存为整数，避免浮点显示开销）：

| 数据     | 量程       | 灵敏度（由 `GYRO_CONFIG`/`ACCEL_CONFIG` 决定） | 实际值公式                                       |
| -------- | ---------- | ----------------------------------------------- | ------------------------------------------------ |
| 加速度   | ±16g       | 2048 LSB/g                                      | `accel_act = accel_adc / 2048 × 100` (g)         |
| 陀螺仪   | ±2000dps   | 16.4 LSB/dps                                    | `gyro_act = gyro_adc / 16.4 × 100` (dps)         |
| 温度     | -          | 326.8 LSB/℃                                     | `temp_act = (temp_adc - 25) / 326.8 + 25` (℃)    |

注意温度公式的两个 `25`：分子上的 25 是 `temp_adc` 在 25℃ 时的偏移值，分母 326.8 是温度灵敏度，最后的 `+ 25` 是把"相对 25℃ 的温差"叠加回绝对温度。

### main 使用示例

```c
int main(void)
{
    unsigned char state = OFF;

    imx6ul_hardfpu_enable();   /* 使能硬件 FPU（陀螺仪换算用到浮点） */
    int_init();
    imx6u_clkinit();
    delay_init();
    clk_enable();
    led_init();
    beep_init();
    uart_init();
    lcd_init();

    tftlcd_dev.forecolor = LCD_RED;
    lcd_show_string(50, 10, 400, 24, 24, "ALPHA-IMX6U SPI TEST");
    lcd_show_string(50, 40, 200, 16, 16, "ICM20608 TEST");
    lcd_show_string(50, 60, 200, 16, 16, "ATOM@ALIENTEK");
    lcd_show_string(50, 80, 200, 16, 16, "2019/3/27");

    while(icm20608_init()) {   /* 检测不到 ICM20608 就一直提示 */
        lcd_show_string(50, 100, 200, 16, 16, "ICM20608 Check Failed!");
        delayms(500);
        lcd_show_string(50, 100, 200, 16, 16, "Please Check!        ");
        delayms(500);
    }

    lcd_show_string(50, 100, 200, 16, 16, "ICM20608 Ready");
    /* 显示 7 行标签：accel x/y/z、gyro x/y/z、temp，单位 g / o/s / C */

    tftlcd_dev.forecolor = LCD_BLUE;
    while(1) {
        icm20608_getdata();
        integer_display(50+70, 130, 16, icm20608_dev.accel_x_adc);  /* 原始值 */
        decimals_display(50+70+50, 130, 16, icm20608_dev.accel_x_act); /* 实际值 */
        /* ...其余 6 路数据同理... */
        delayms(120);
        state = !state;
        led_switch(LED0, state);
    }
}
```

`integer_display` / `decimals_display` 是 main.c 内的辅助函数：前者直接显示有符号整数（原始 ADC 值），后者把扩大 100 倍的整数按"整数.小数"格式显示（例如 `5123` → `51.23`）。

### 关键点

- **全双工特性**：SPI 读写是同时发生的，"只读"时也要发 dummy 字节（通常 `0xFF`）驱动时钟，"只写"时也要读回返回值（丢弃即可）。这是 SPI 与 I2C/UART 最大的区别。
- **片选软件控制**：本驱动把 SS 配为 GPIO 手动拉低/拉高，而非用 `CONFIGREG.SS_CTL` 让 ECSPI 硬件自动管理。好处是灵活（可在一次 CS 期间完成多次突发读，实现 burst read），代价是寄存器访问期间 CPU 必须全程参与。
- **MODE 0 配置**：`CONFIGREG = 0` 即 CPOL=0、CPHA=0，对应空闲低电平、第一边沿（上升沿）采样。ICM20608 数据手册要求 MODE 0 或 MODE 3，本驱动选 MODE 0。
- **突发长度 BURST_LENGTH**：`CONREG[31:20]` 写入 `长度-1`，本例 `7` 表示每次突发 8 bit。若需一次传输 16 bit（如某些 ADC），改成 `15`。
- **分频值写法差异**：`PRE_DIVIDER` 写入 `分频值 - 1`（本例分频 10 写 `9`），而 `POST_DIVIDER` 写入 `2^n` 的指数 `n`（本例分频 1 写 `0`），两者不能混淆。
- **CS 期间地址自增**：`icm20608_read_len` 一次 CS 拉低期间连续读 14 字节，靠的是 ICM20608 内部寄存器地址自动递增。若中途拉高 CS 再拉低，地址指针会复位到 `reg` 处，这是连续 burst 与逐字节读的关键区别。
- **寄存器地址 bit7 读写标志**：ICM20608 SPI 模式下地址只占 7 位，bit7 是 R/W 控制位。这与 I2C 模式（地址 8 位、读写靠 R/W 位拼在设备地址最低位）不同，迁移驱动时要改写。
- **FPU 使能**：`imx6ul_hardfpu_enable` 在 main 开头调用，配置 CPACR 开启 cp10/cp11 协处理器访问，并置 FPEXC.EN=1。陀螺仪/温度换算用到浮点除法，不开 FPU 会陷入未定义指令异常。
- **采样间隔 120ms**：与 AP3216C 类似，ICM20608 内部数字滤波器（BW=20Hz/21.2Hz）有响应延时，过快读取会读到上一次未刷新的旧值。
- **WHO_AM_I 校验**：`0x75` 寄存器读回 `0xAF`/`0xAE` 是 ICM20608 在线标志，初始化前必须校验，否则后续寄存器配置全部无效（SPI 总线可能根本没接对）。
- **轮询模式局限**：本驱动靠 `while(!(STATREG & (1<<0)))` 与 `while(!(STATREG & (1<<3)))` 忙等，CPU 占用高。高速采集场景建议改用 DMA + 中断，让 CPU 在 ECSPI 收发期间去做别的活。

## PWM

I.MX6U 内置 4 路独立 **PWM** 控制器（PWM1~PWM4），16 位计数器、4 级 FIFO、可编程周期/占空比、支持中断。本实验使用 **PWM1 + FIFO 空中断**驱动 LCD 背光：PWM1 输出引脚 GPIO1_IO08 复用为 `PWM1_OUT`，通过改变占空比调节背光亮度。PWM1 计数器从 0 递增到 `PWMPR+2` 后回绕，每个周期从 FIFO 取一个 Sample 值作比较基准，FIFO 空时触发中断由 ISR 补充下一周期的占空比，实现连续可调的 PWM 输出。

### 核心数据结构

```c
typedef struct {
  __IO uint32_t PWMCR;    /**< PWM Control Register,  offset: 0x0  */
  __IO uint32_t PWMSR;    /**< PWM Status Register,   offset: 0x4  */
  __IO uint32_t PWMIR;    /**< PWM Interrupt Register,offset: 0x8  */
  __IO uint32_t PWMSAR;   /**< PWM Sample Register,   offset: 0xC  */
  __IO uint32_t PWMPR;    /**< PWM Period Register,   offset: 0x10 */
  __I  uint32_t PWMCNR;   /**< PWM Counter Register,  offset: 0x14 */
} PWM_Type;
```

背光设备封装，记录当前占空比：

```c
struct backlight_dev_struc {
    unsigned char pwm_duty;   /* 占空比 0~100，对应 0%~100% */
};
```

### 关键寄存器

| 寄存器  | 偏移量 | 全称                 | 功能解读                                                  | 在背光 PWM 驱动中的应用                                                                                                                                                                          |
| ------- | ------ | -------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PWMCR` | 0x0    | Control Register     | 控制寄存器。时钟源/分频/输出极性/使能/FIFO 水位。         | bit[27:26] **FWM** FIFO 水位阈值（01=空余≥2 时触发空中断）；bit[17:16] **CLKSRC** 时钟源（01=IPG_CLK=66MHz）；bit[15:4] **PRESCALER** 分频值（写入 65 → 实际 66 分频 → 1MHz）；bit0 **EN** 使能 PWM。 |
| `PWMSR` | 0x4    | Status Register      | 状态寄存器。FIFO 空/满/溢出/比较事件等。                  | bit3 **FE** FIFO 空标志（1=空，W1C）；bit2 **CMP** 比较事件发生（W1C）；bit1 **ROV** 计数器回绕（W1C）；bit0 **FWE** FIFO 写错（W1C）。中断服务函数中检查 bit3 并清零。                              |
| `PWMIR` | 0x8    | Interrupt Register   | 中断使能寄存器。                                          | bit0 **FIE** FIFO 空中断使能（1=使能）。本驱动置 1，依赖空中断刷新 FIFO。                                                                                                                        |
| `PWMSAR`| 0xC    | Sample Register      | Sample 寄存器（即比较寄存器）。写一次 = 入 FIFO 一个值。  | **设置占空比核心**：写入 `sample` 值后，计数器 < sample 时输出高电平，≥ sample 时输出低电平（`PWMCR.POUTC=00` 配置下）。`pwm1_setduty` 计算出 sample 后调 `pwm1_setsample_value` 写入此寄存器。   |
| `PWMPR` | 0x10   | Period Register      | 周期寄存器。16 位。                                       | **设定 PWM 频率核心**：实际周期值 = `PWMPR + 2`。`pwm1_setperiod_value(1000)` 实际写入 `998`，PWM 频率 = 1MHz / 1000 = 1KHz。                                                                  |
| `PWMCNR`| 0x14   | Counter Register     | 计数寄存器。只读，当前计数值。                            | 本驱动未使用。可用于动态调试或测量当前相位。                                                                                                                                                    |

### 时钟与频率配置

PWM 时钟链路：

```
OSC24M → PLL → IPG_CLK(66MHz) → PWMCR.PRESCALER 分频 → PWM 计数时钟
```

**PWM 计数时钟公式**：

$$
PWM\_CLK = \frac{IPG\_CLK}{PRESCALER + 1} = \frac{66MHz}{65+1} = 1MHz
$$

**PWM 输出频率公式**（注意分母是 `PERIOD + 2`，不是 `PERIOD`）：

$$
PWM\_FREQ = \frac{PWM\_CLK}{PERIOD + 2}
$$

本例 `pwm1_setperiod_value(1000)` 内部写入 `PWMPR = 1000 - 2 = 998`：

$$
PWM\_FREQ = \frac{1000000}{998 + 2} = \frac{1000000}{1000} = 1KHz
$$

**占空比计算**：`sample = period × duty / 100`，其中 `period = PWMPR + 2`。

$$
sample = \frac{(PWMPR + 2) \times duty}{100}
$$

例如 `duty = 50`、`PWMPR = 998`：`sample = 1000 × 50 / 100 = 500`，PWM 高电平时间占 500/1000 = 50%。

### PWM 初始化（`backlight_init`）

```c
void backlight_init(void)
{
    unsigned char i = 0;

    /* 1. 背光 PWM IO 初始化：GPIO1_IO08 复用为 PWM1_OUT */
    IOMUXC_SetPinMux(IOMUXC_GPIO1_IO08_PWM1_OUT, 0);
    IOMUXC_SetPinConfig(IOMUXC_GPIO1_IO08_PWM1_OUT, 0XB090);

    /* 2. 配置 PWMCR */
    PWM1->PWMCR = 0;
    PWM1->PWMCR |= (1 << 26) | (1 << 16) | (65 << 4);
    /*    FWM=01(空中断阈值)  CLKSRC=IPG_CLK  PRESCALER=65(实际66分频=1MHz)  */

    /* 3. 设置 PWM 周期为 1000 → 频率 1KHz */
    pwm1_setperiod_value(1000);

    /* 4. 默认 50% 占空比，写 4 次填满 4 级 FIFO */
    backlight_dev.pwm_duty = 50;
    for(i = 0; i < 4; i++)
        pwm1_setduty(backlight_dev.pwm_duty);

    /* 5. 使能 FIFO 空中断 + 注册 ISR + 使能 GIC */
    PWM1->PWMIR |= 1 << 0;
    system_register_irqhandler(PWM1_IRQn, (system_irq_handler_t)pwm1_irqhandler, NULL);
    GIC_EnableIRQ(PWM1_IRQn);

    /* 6. 清状态寄存器并使能 PWM1 */
    PWM1->PWMSR = 0;
    pwm1_enable();
}
```

**初始化六步**：配 IO → 配 PWMCR（时钟源/分频/水位）→ 设周期 → 预填 4 次 Sample 填满 FIFO → 使能中断并注册 ISR → 使能 PWM。

**电气属性 `0xB090`** 各位含义：

- bit16 HYS=0 关迟滞
- bit15:14 = 10 100K 上拉（背光引脚需上拉确保 PWM 空闲时稳定高电平）
- bit13 PUE=1 选 pull、bit12 PKE=1 使能
- bit11 ODE=0 关开漏
- bit7:6 = 10 速度 100MHz
- bit5:3 = 010 驱动 R0/2
- bit0 = 0 低转换率（PWM 频率仅 1KHz，无需高转换率）

### 周期寄存器写入（`pwm1_setperiod_value`）

```c
void pwm1_setperiod_value(unsigned int value)
{
    unsigned int regvalue = 0;
    if(value < 2)
        regvalue = 2;
    else
        regvalue = value - 2;   /* 硬件自动加 2，软件需减 2 */
    PWM1->PWMPR = (regvalue & 0XFFFF);
}
```

**关键点**：`PWMPR` 实际周期是 `寄存器值 + 2`，所以传入 `1000` 要写入 `998`。这是 I.MX6U PWM 硬件的固定偏移，与 EPIT/GPT 直接写值不同。

### 占空比设置（`pwm1_setduty`）

```c
void pwm1_setduty(unsigned char duty)
{
    unsigned short preiod;
    unsigned short sample;

    backlight_dev.pwm_duty = duty;          /* 保存当前占空比 */
    preiod = PWM1->PWMPR + 2;               /* 取实际周期值 */
    sample = preiod * backlight_dev.pwm_duty / 100;
    pwm1_setsample_value(sample);           /* 写入 PWMSAR 入 FIFO */
}

void pwm1_setsample_value(unsigned int value)
{
    PWM1->PWMSAR = (value & 0XFFFF);        /* 16 位有效 */
}
```

**两次写**：先更新 `backlight_dev.pwm_duty` 供 ISR 使用，再把算出的 `sample` 写入 `PWMSAR`。一次调用只入 FIFO 一个值，下一周期生效。

### FIFO 机制与中断刷新（`pwm1_irqhandler`）

I.MX6U 的 PWM 有一个 **4 级 FIFO**，每个 PWM 周期从 FIFO 取一个 Sample 值作比较基准。FIFO 空时硬件置 `PWMSR.FE=1` 触发中断，由 ISR 补充新 Sample，从而实现"占空比写入一次，后续周期持续按此占空比输出"的效果。

```c
void pwm1_irqhandler(void)
{
    if(PWM1->PWMSR & (1 << 3))           /* FE=1 FIFO 空中断 */
    {
        pwm1_setduty(backlight_dev.pwm_duty);  /* 把当前占空比再写一次入 FIFO */
        PWM1->PWMSR |= (1 << 3);         /* W1C 清空中断标志 */
    }
}
```

**中断驱动流程**：

```
backlight_init 预填 4 个 sample
  → PWM 启动，每周期消耗 1 个 sample
  → 4 个 sample 用完后 FIFO 空 → 触发 FE 中断
  → ISR 读 backlight_dev.pwm_duty 重算 sample 并写 PWMSAR
  → 清 FE，PWM 继续输出
  → （循环）
```

**为什么要中断刷新**：PWM 硬件每个周期自动从 FIFO 取 sample，但 FIFO 只有 4 级，连续输出必须不断补充。用中断刷新比软件轮询省 CPU，调用方只需修改 `backlight_dev.pwm_duty` 后调一次 `pwm1_setduty` 立即写入，之后 ISR 会自动维持新占空比。

**`PWMCR.FWM` 水位选择**：`01` 表示"FIFO 空余 ≥ 2 时触发中断"，比"FIFO 完全空才触发"更提前，给 ISR 留出处理时间，避免 FIFO 真空导致 PWM 输出中断一拍。

### main 使用示例

```c
int main(void)
{
    unsigned char keyvalue = 0;
    unsigned char duty = 0;

    imx6ul_hardfpu_enable();
    int_init();              /* 必须最先调用 */
    imx6u_clkinit();
    delay_init();
    clk_enable();
    led_init();
    beep_init();
    uart_init();
    lcd_init();
    backlight_init();        /* 初始化背光 PWM */

    /* 显示标题与占空比标签 */
    lcd_show_string(50, 10, 400, 24, 24, "ZERO-IMX6U BACKLIGHT PWM TEST");
    lcd_show_string(50, 90, 400, 16, 16, "PWM Duty:   %");

    /* 设置默认占空比：VGA 屏必须 100%，其它屏 10% */
    if(tftlcd_dev.id == ATKVGA)
        duty = 100;
    else
        duty = 10;
    lcd_shownum(50 + 72, 90, duty, 3, 16);
    pwm1_setduty(duty);

    while(1) {
        keyvalue = key_getvalue();
        if(keyvalue == KEY0_VALUE) {
            duty += 10;                    /* 每按一次 KEY0 占空比加 10% */
            if(duty > 100)                 /* 超过 100% 回到 10% */
                duty = 10;
            lcd_shownum(50 + 72, 90, duty, 3, 16);
            pwm1_setduty(duty);            /* 立即生效，ISR 后续维持 */
        }
        delayms(10);
    }
}
```

**交互效果**：上电默认 10% 亮度（VGA 屏 100%）→ 每按 KEY0 一次亮度 +10% → 100% 后回到 10% 循环。LCD 上实时显示当前占空比数值。

### 关键点

- **PWM1 中断号 115**：`PWM1_IRQn = 115`，是 I.MX6U 中断向量表中的固定编号，注册 ISR 时必须与此对应。
- **FIFO + 中断刷新**：与普通"写一次寄存器持续输出"的 PWM 不同，I.MX6U 的 PWM 靠 4 级 FIFO 喂数据，必须用 FIFO 空中断持续补充 Sample，否则 4 个周期后 PWM 输出会停。初始化时预填 4 次 + ISR 持续补充是标准用法。
- **PERIOD + 2 偏移**：`PWMPR` 实际周期 = `寄存器值 + 2`，写入时必须 `value - 2`，且小于 2 时钳位到 2。这是 I.MX6U PWM 硬件特性，易踩坑。
- **PRESCALER 写法**：`PWMCR[15:4]` 写入 `分频值 - 1`（本例 66 分频写 65），与 GPT 的 `PR` 寄存器写法一致，但与 SPI 的 `POST_DIVIDER`（写指数 n）不同。
- **占空比 sample 计算**：`sample = (PWMPR + 2) × duty / 100`，注意分母是 100（百分比），分子用的是"实际周期值"而非寄存器原始值。
- **输出极性 POUTC**：`PWMCR[19:18] = 00` 表示"计数器重新计数时输出高，达到比较值后输出低"。若需反相（如某些 LED 驱动为低有效），改 POUTC 即可，无需在软件层做 100-duty 翻转。
- **VGA 屏特殊处理**：VGA 屏背光要求满输出（duty=100）才能稳定亮屏，main 中按 `tftlcd_dev.id == ATKVGA` 单独分支处理，避免 10% 默认值导致 VGA 黑屏。
- **中断中调 setduty 安全**：`pwm1_setduty` 内部只是写 `PWMSAR` 寄存器入 FIFO，属于硬件原子操作，可在 ISR 中安全调用；同时更新 `backlight_dev.pwm_duty` 供下次中断读取。
- **FWM 水位阈值**：`PWMCR[27:26] = 01` 选"空余 ≥ 2 触发"，比"FIFO 完全空"提前一拍进入 ISR，给 CPU 反应时间，避免 ISR 延迟过大导致 PWM 输出间断。
- **背光引脚复用**：GPIO1_IO08 在 LCD 初始化时被配为 GPIO 输出拉高点亮背光，背光 PWM 实验中改为复用 `PWM1_OUT`，由 PWM 控制亮度。两者共用同一引脚，不能同时启用。

## ADC

I.MX6U 内置 **ADC（模数转换器）**，12 位逐次逼近型（SAR），最高 1 MSPS 采样率，支持多通道、硬件平均、自动校准、比较器、DMA 等。本实验使用 **ADC1 通道 1**（对应引脚 GPIO1_IO01 的模拟输入功能 ADC1_IN1），软件触发单次转换 + 轮询 `HS.COCO0` 完成标志读取转换结果，不使用中断，参考电压采用 `VREFH/VREFL = 3.3V/0V`，转换时钟使用内部异步时钟 **ADACK**（与总线时钟解耦，可在低功耗模式下运行）。

### 核心数据结构

```c
typedef struct {
  __IO uint32_t HC[1];   /**< Control register (HC0),           offset: 0x0  */
       uint8_t RESERVED_0[4];
  __I  uint32_t HS;       /**< Status register,                  offset: 0x8  */
  __I  uint32_t R[1];     /**< Data result register (R0),         offset: 0xC */
       uint8_t RESERVED_1[4];
  __IO uint32_t CFG;      /**< Configuration register,           offset: 0x14 */
  __IO uint32_t GC;       /**< General control register,         offset: 0x18 */
  __IO uint32_t GS;       /**< General status register,          offset: 0x1C */
  __IO uint32_t CV;       /**< Compare value register,           offset: 0x20 */
  __IO uint32_t OFS;      /**< Offset correction value register, offset: 0x24 */
  __IO uint32_t CAL;      /**< Calibration value register,       offset: 0x28 */
} ADC_Type;
```

`HC`/`HS`/`R` 在硬件上各有多组（对应多通道调度），但 I.MX6U 的 `ADC_Type` 只暴露了 `HC[1]` 与 `R[1]`（即通道 0 的寄存器组），多通道场景需用触发与状态切换。

### 关键寄存器

| 寄存器 | 偏移量 | 全称                       | 功能解读                          | 在 ADC 驱动中的应用                                                                                                                                |
| ------ | ------ | -------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `HC[0]`| 0x0    | Control Register (HC0)     | 控制寄存器。bit[4:0] 通道号 / bit7 **AIEN** 转换结束中断使能。 | **触发转换核心**：写入通道号即启动一次转换（软件触发模式下）。本例 `AIEN=0` 关中断，纯靠轮询 `HS.COCO0` 判断完成。`getadc_value` 中 `HC[0] |= (1<<0)` 即选通 ADC1_IN1 并启动转换。 |
| `HS`   | 0x8    | Status Register            | 状态寄存器。bit0 **COCO0** 转换完成标志。只读。 | **轮询完成标志**：`while((HS & 0x1) == 0)` 等待 COCO0=1 表示 R[0] 中已有本次转换结果可读。COCO0 由硬件在转换结束时自动置 1，读取 R[0] 后自动清零。     |
| `R[0]` | 0xC    | Data Result Register (R0)  | 转换结果寄存器。bit[11:0] 为 12 位 ADC 值。只读。 | **读取结果**：转换完成后读 `R[0]`，低 12 位即为有效 ADC 原始值（0~4095）。读取此寄存器会同时清零 `HS.COCO0`。                                            |
| `CFG`  | 0x14   | Configuration Register    | 配置寄存器。时钟源/位数/采样时间/参考电压/平均/触发等。 | **核心配置**：bit[3:2] **MODE** 分辨率（本例 `10`=12 位）；bit[1:0] **ADICLK** 时钟源（本例 `11`=ADACK 异步时钟）；其余位清 0 表示：软件触发 / VREFH/VREFL 参考 / 正常速度 / 短采样 / 1 分频。 |
| `GC`   | 0x18   | General Control Register   | 通用控制寄存器。校准/连续转换/平均/比较/DMA/ADACK 使能。 | bit0 **ADACKEN** 使能异步时钟（本例置 1，必须先开 ADACK 才能用其作时钟源）；bit7 **CAL** 启动自校准（写 1 触发，校准完成硬件自动清 0）；其余位清 0 表示：单次转换 / 关硬件平均 / 关比较 / 关 DMA。 |
| `GS`   | 0x1C   | General Status Register    | 通用状态寄存器。bit2 **CALF** 校准失败标志（W1C）。 | **校准状态检查**：校准循环中轮询 `GS.CALF`，若为 1 表示校准失败需中止。校准前需 `GS |= (1<<2)` 写 1 清除残留的 CALF 标志。                          |
| `CV`   | 0x20   | Compare Value Register     | 比较值寄存器。                    | **本例不使用**。仅在启用比较功能（`GC.ACFE=1`）时配置，用于设置自动比较阈值。                                                                       |
| `OFS`  | 0x24   | Offset Correction Register  | 偏移校准寄存器。                  | **本例不使用**。存放由自校准写入的偏移校准值，正常运行无需手动操作。                                                                               |
| `CAL`  | 0x28   | Calibration Value Register  | 校准值寄存器。                    | **本例不使用**。自校准完成后硬件自动写入校准结果，包括增益与偏移。                                                                                  |

### CFG 寄存器位域详解

```c
ADC1->CFG = 0;
ADC1->CFG |= (2 << 2) | (3 << 0);
/* bit16  OVWEN=0    关闭复写功能
 * bit15:14 AVGS=00  4次平均（需 GC.AVGE=1 才生效）
 * bit13  ADTRG=0    软件触发
 * bit12  REFSEL=0   VREFH/VREFL 作参考（3.3V/0V）
 * bit10  ADSTS=0    正常转换速度
 * bit9:8 ADLSMP=0   短采样（2个时钟周期）
 * bit7   ADLPC=0    非低功耗
 * bit6:5 ADIV=00     1分频
 * bit4   ADLSMP=0    短采样
 * bit3:2 MODE=10    12位ADC
 * bit1:0 ADICLK=11   时钟源选 ADACK（异步时钟） */
```

**时钟源选择**：本例选 **ADACK**（异步时钟），由 ADC 内部 RC 振荡器产生，与总线时钟解耦，即使主时钟停止或处于低功耗模式 ADC 仍可独立运行。使用前必须 `GC.ADACKEN=1` 使能 ADACK 输出。

### GC 寄存器位域详解

```c
ADC1->GC = 0;
ADC1->GC |= 1 << 0;
/* bit7 CAL=0     关闭校准（后续单独启动）
 * bit6 ADCO=0    关闭连续转换（单次模式）
 * bit5 AVGE=0    关闭硬件平均
 * bit4 ACFE=0    关闭比较功能
 * bit3 ACFGT=0   关闭比较 Greater Than
 * bit2 ACREN=0   关闭比较 Range
 * bit1 DMAEN=0   关闭 DMA
 * bit0 ADACKEN=1 使能 ADACK 异步时钟 */
```

### 校准流程（`adc1_autocalibration`）

I.MX6U 的 ADC 内部有自校准电路，首次使用前必须执行一次自校准，否则精度会有偏差。校准由硬件自动完成，软件只需启动 + 等待 + 检查结果：

```c
status_t adc1_autocalibration(void)
{
    ADC1->GS |= (1 << 2);              /* 1. 写 1 清除残留的 CALF 校准失败标志 */
    ADC1->GC  |= (1 << 7);             /* 2. 置 CAL=1 启动自校准 */

    while((ADC1->GC & (1 << 7)) != 0) { /* 3. 校准期间 CAL 位保持 1，硬件完成后自动清 0 */
        if((ADC1->GS & (1 << 2)) != 0)  /*    校准过程中检查 CALF，置 1 表示失败 */
            return kStatus_Fail;
    }

    if((ADC1->HS & (1 << 0)) == 0)      /* 4. 校准成功后 HS.COCO0 会置 1 */
        return kStatus_Fail;

    if((ADC1->GS & (1 << 2)) != 0)      /* 5. 再次确认 CALF 未置 1 */
        return kStatus_Fail;

    return kStatus_Success;
}
```

**校准三步**：清 CALF → 置 CAL 启动 → 轮询 CAL 清零与 CALF 状态。校准完成后硬件会自动把增益与偏移写入 `CAL`/`OFS` 寄存器，软件无需关心具体值。

### ADC 初始化（`adc1ch1_init`）

```c
int adc1ch1_init(void)
{
    int ret = 0;

    /* 1. 配置 CFG：12 位 + ADACK 时钟 + 软件触发 + 3.3V 参考 */
    ADC1->CFG = 0;
    ADC1->CFG |= (2 << 2) | (3 << 0);

    /* 2. 配置 GC：使能 ADACK，关闭其余功能 */
    ADC1->GC = 0;
    ADC1->GC |= 1 << 0;

    /* 3. 启动自校准 */
    if(adc1_autocalibration() != kStatus_Success)
        ret = -1;

    return ret;
}
```

**初始化三步**：配 CFG（分辨率/时钟源/触发方式）→ 配 GC（使能 ADACK）→ 启动自校准。**注意必须先开 ADACK 再做校准**，否则校准过程无时钟驱动会卡死。

**前置条件**：ADC 时钟由 `CCM_CCGR1` 控制，本工程 `clk_enable()` 中已统一打开所有 `CCGR0~6 = 0xFFFFFFFF`，所以无需单独使能 ADC 时钟门控。

### 单次转换读取（`getadc_value`）

```c
unsigned int getadc_value(void)
{
    ADC1->HC[0] = 0;                  /* 清 AIEN 关中断 */
    ADC1->HC[0] |= (1 << 0);          /* 写通道号 1 启动一次转换（软件触发） */

    while((ADC1->HS & (1 << 0)) == 0); /* 轮询 HS.COCO0 等待转换完成 */

    return ADC1->R[0];                /* 读结果同时清 COCO0 */
}
```

**软件触发流程**：写 `HC[0]` 的 `ADCH` 字段（bit[4:0]）为通道号即立即启动一次转换（软件触发模式下）。转换完成后 `HS.COCO0` 置 1，读 `R[0]` 取得 12 位结果（0~4095），同时硬件自动清零 `COCO0`。

### 多次平均与电压换算

```c
/* 多次采样取平均 */
unsigned short getadc_average(unsigned char times)
{
    unsigned int temp_val = 0;
    for(unsigned char t = 0; t < times; t++) {
        temp_val += getadc_value();
        delayms(5);                   /* 采样间隔 5ms，避免连读抖动 */
    }
    return temp_val / times;
}

/* 把 ADC 原始值换算成电压（单位 mV） */
unsigned short getadc_volt(void)
{
    unsigned int adcvalue = getadc_average(5);
    return (float)adcvalue * (3300.0f / 4096.0f);  /* 12位 → 0~3300mV */
}
```

**电压换算公式**（12 位 ADC、参考电压 3.3V）：

$$
V_{mV} = \frac{ADC\_Value}{2^{12}} \times V_{REFH} = \frac{ADC\_Value}{4096} \times 3300
$$

例如 ADC 值为 `2048`：`V = 2048 × 3300 / 4096 ≈ 1650mV = 1.65V`（满量程一半，对应参考电压中点）。

### main 使用示例

```c
int main(void)
{
    unsigned int adcvalue;
    signed int integ;   /* 电压整数部分（V） */
    signed int fract;  /* 电压小数部分（mV） */

    imx6ul_hardfpu_enable();   /* 使能硬件 FPU（电压换算用到浮点） */
    int_init(); imx6u_clkinit(); delay_init(); clk_enable();
    led_init(); beep_init(); uart_init(); lcd_init();
    adc1ch1_init();            /* 初始化 ADC1 通道 1 */

    lcd_show_string(50, 10, 400, 24, 24, "ALPHA-IMX6U ADC TEST");
    lcd_show_string(50, 90, 400, 16, 16, "ADC Ori Value:0000");  /* 原始值标签 */
    lcd_show_string(50, 110, 400, 16, 16, "ADC Val Value:0.00 V");/* 电压标签 */

    while(1) {
        /* 显示 ADC 原始值（0~4095） */
        adcvalue = getadc_average(5);
        lcd_showxnum(162, 90, adcvalue, 4, 16, 0);
        printf("ADC orig value = %d\r\n", adcvalue);

        /* 显示电压值，格式 "整.小数 V" */
        adcvalue = getadc_volt();         /* 返回 mV，如 1650 表示 1.650V */
        integ = adcvalue / 1000;          /* 整数部分 = 1 */
        fract = adcvalue % 1000;          /* 小数部分 = 650 */
        lcd_showxnum(162, 110, integ, 1, 16, 0);       /* 显示 1 */
        lcd_showxnum(178, 110, fract, 3, 16, 0X80);    /* 显示 650（补前导0） */
        printf("ADC vola = %d.%dV\r\n", integ, fract);

        delayms(50);
    }
}
```

**显示细节**：`getadc_volt` 返回 `mV` 整数（如 `1650`），`integ = 1650/1000 = 1`，`fract = 1650%1000 = 650`，最终显示 `1.650 V`。`lcd_showxnum` 的第 6 参数 `0x80` 表示"高位补 0"（`fract=650` 不会变 `65`，`fract=5` 会显示成 `005`），保证小数位恒为 3 位。

### 关键点

- **12 位分辨率**：`CFG.MODE=10` 选 12 位，量程 `0~4095`，对应参考电压 `0~3.3V`。也可选 8/10 位（`00/01`）以提速，但精度下降。
- **ADACK 异步时钟**：本例时钟源选 ADACK，需在配 `CFG.ADICLK=11` 前先 `GC.ADACKEN=1` 使能 ADACK。ADACK 与总线时钟解耦，主时钟停时 ADC 仍可工作（低功耗场景常用）。
- **自校准必须执行**：ADC 上电后必须调一次 `adc1_autocalibration` 校准增益与偏移，否则读数有几十 mV 量级误差。校准期间 `GC.CAL` 保持 1，硬件完成后自动清 0，软件靠轮询此位判断结束。
- **CALF 校准失败**：`GS.CALF` 为 W1C 标志，校准前必须先 `GS |= (1<<2)` 清除残留；若校准过程中置 1 表示失败，应中止并重新启动。
- **COCO0 完成标志**：`HS.COCO0` 是只读的转换完成标志，读取 `R[0]` 会自动清零。本驱动用 `while((HS & 0x1) == 0)` 忙等，简单但 CPU 占用高；高速场景建议开 `HC.AIEN` 中断或 DMA。
- **软件触发启动方式**：写 `HC[0]` 的 `ADCH` 字段（通道号）即立即启动一次转换，与连续转换（`GC.ADCO=1`）模式不同。本驱动每次读 ADC 都重新写一次 `HC[0]` 触发新一次转换。
- **参考电压 3.3V**：`CFG.REFSEL=0` 选 `VREFH/VREFL`，板子上 VREFH 接 3.3V、VREFL 接 GND，故电压换算公式分母为 4096、分子系数为 3300mV。
- **采样间隔 5ms**：`getadc_average` 中每次 `getadc_value` 后 `delayms(5)`，避免高速连读时采样保持电容未稳定造成读数抖动。
- **多次平均**：`getadc_average(5)` 取 5 次平均，可显著降低单次采样噪声，常用做法。代价是单次读取耗时约 25ms（5×5ms）。
- **FPU 使能**：`getadc_volt` 用到 `(float)` 浮点除法，main 开头必须调 `imx6ul_hardfpu_enable` 开启 cp10/cp11 协处理器访问，否则触发未定义指令异常。
- **GPIO1_IO01 模拟复用**：ADC 通道直接复用 GPIO 引脚的模拟输入功能，由 ADC 控制器接管，无需 `IOMUXC_SetPinMux` 配置数字复用模式；但需保证该引脚的数字 GPIO/复用功能未启用，避免数字电路干扰模拟输入。
- **时钟门控**：ADC1 时钟由 `CCM_CCGR1.CG13` 控制，本工程 `clk_enable` 已统一打开全部 `CCGR`，故 `adc1ch1_init` 中无需单独使能。若在低功耗场景需精细控时钟，可按位操作 CCGR1。
- **电压显示精度**：12 位 ADC 理论分辨率 `3300/4096 ≈ 0.8mV`，但实际受噪声、参考电压精度、ADC 本身非线性影响，有效精度约 2~3mV，5 次平均后可改善到 1mV 量级。
