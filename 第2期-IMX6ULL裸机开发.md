# 第2期视频笔记整合

> 共整合 22 个讲座笔记。

---


---

# 第5讲 I.MX6U芯片简介

# 一、I.MX6ULL芯片简介

NXP出品的，528~900MHz的Cortex-A7内核的MPU。

# 二、Cortex-A7架构

# 三、I.MX6U IO表示形式

STM32：管脚名字：PA0~15，PB0~15 PC、PD。。。

I.MX6ULL: 管脚名字：PAD_BOOT_MODE0，管脚的复用功能：

IOMUXC_SNVS_SW_MUX_CTL_PAD_BOOT_MODE0

IOMUXC_SNVS_SW_PAD_CTL_PAD_BOOT_MODE0

对于6ULL，查看管脚复用的步骤：

①、打开参考手册

②、找到32章，IO复用章节

③、查找对应的管脚。

---

# 第6讲 汇编LED驱动实验

# 一、汇编LED原理分析

为什么要学习Cortex-A汇编：

①、需要用汇编初始化一些SOC外设。

②、使用汇编初始化DDR，I.MX6U不需要。

③、设置sp指针，一般指向DDR，设置好C语言运行环境。

## 1、·ALPHA开发板LED灯硬件原理分析：

STM32 IO初始化流程：

①、使能GPIO时钟。

②、设置IO复用，将其复用为GPIO

③、配置GPIO的电气属性。

④、使用GPIO，输出高/低电平。

I.MX6ULL IO初始化：

①、使能时钟，CCGR0~CCGR6这7个寄存器控制着6ULL所有外设时钟的使能。为了简单，设置CCGR0~CCGR6这7个寄存器全部为0XFFFFFFFF，相当于使能所有外设时钟。

②、IO复用，将寄存器IOMUXC_SW_MUX_CTL_PAD_GPIO1_IO03的bit3~0设置为0101=5，这样GPIO1_IO03就复用为GPIO。

③、寄存器IOMUXC_SW_PAD_CTL_PAD_GPIO1_IO03是设置GPIO1_IO03的电气属性。包括压摆率、速度、驱动能力、开漏、上下拉等。

④、配置GPIO功能，设置输入输出。设置GPIO1_DR寄存器bit3为1，也就是设置为输出模式。设置GPIO1_DR寄存器的bit3，为1表示输出高电平，为0表示输出低电平。

# 三、汇编简介

汇编由一条一条指令构成，指令就涉及到汇编指令。

Int a，b;

a=b;

假设a地址为0X20，b地址为0x30

LDR R0, =0X30

LDR R1, [R0]

LDR R0, =0X20

STR R1, [R0]

我们在使用汇编编写驱动的时候最常用的就是LDR和STR这两个指令。

# 四、编写驱动

# 五、编译程序

1、编译程序

①、使用arm-linux-gnueabihf-gcc，将.c .s文件变为.o

②、将所有的.o文件连接为elf格式的可执行文件。

③、将elf文件转为bin文件。

④、将elf文件转为汇编，反汇编。

链接：

链接就是将所有.o文件链接在一起，并且链接到指定的地方。本实验链接的时候要指定链接起始地址。链接起始地址就是代码运行的起始地址。

对于6ULL来说，链接起始地址应该指向RAM地址。RAM分为内部RAM和外部RAM，也就是 DDR。6ULL内部RAM地址范围0X900000~0X91FFFF。也可以放到外部DDR中，对于I.MX6U-ALPHA开发板，512MB字节DDR版本的核心板，DDR范围就是0X80000000~0X9FFFFFFF。对于256MB的DDR来说，那就是0X80000000~0X8FFFFFFF。

本系列视频，裸机代码的链接起始地址为0X87800000。要使用DDR，那么必须要初始化DDR，对于I.MX来说bin文件不能直接运行，需要添加一个头部，这个头部信息包含了DDR的初始化参数，I.MX系列SOC内部boot rom会从SD卡，EMMC等外置存储中读取头部信息，然后初始化DDR，并且将bin文件拷贝到指定的地方。

Bin的运行地址一定要和链接起始地址一致。位置无关代码除外。

# 六、烧写bin文件

STM32烧写到内部FLASH。

6ULL支持SD卡、EMMC、NAND、nor、SPI flash等等启动。裸机例程选择烧写到SD卡里面。

在ubuntu下向SD卡烧写裸机bin文件。烧写不是将bin文件拷贝到SD卡中，而是将bin文件烧写到SD卡绝对地址上。而且对于I.MX而言，不能直接烧写bin文件，比如先在bin文件前面添加头部。完成这个工作，需要使用正点原子提供的imxdownload软件。

Imxdownload使用方法，确定要烧写的SD卡文件，我的是/dev/sdf。

给予imxdownload可执行权限：

Chmod 777 imxdownload

烧写：

./imxdownload led.bin /dev/sdf

Imxdownlaod会向led.bin添加一个头部，生成新的load.imx文件，这个load.imx文件就是最终烧写到SD卡里面去的。

---

# 第7讲 IMX启动方式

# 一、硬件启动方式选择

## 1、启动方式的选择

LED灯实验，是从SD卡读取bin文件并启动，说明6UL支持从SD卡启动。6ULL支持多种启动方式。

6ULL是怎么支持从多种外置flash启动程序的。

1、启动方式选择

BOOT_MODE0和BOOT_MODE1，这两个是两个IO来控制的。选择从USB启动还是内部BOOT启动。如果要烧写系统到开发板中可以选择从USB下载，下载到SD卡，EMMC、NADN等外置存储中。烧写完成设置从内部BOOT启动，然后从相应的外置存储中启动。

2、选择启动设备

## 2、启动设备的选择

前提是，你设置MODE1和MODE0是从内部BOOT启动的，也就是MODE1=1，MODE0=0。

支持哪些设备：

NOR flash，oneNAND、NAND Flash、QSPI flash、SD/EMMC、EEPROM。我们最常用的就是NAND、SD、EMMC甚至QSPI Flash。

如何选择启动设备。

通过BOOT_CFG选择,有BOOT_CFG1,2,4，每个8位。BOOT_CFG是由LCD_DATA0~23来设置的。在ALPHA开发板上，大部分默认都47K下拉电阻接地。BOOT_CFG4的8根线全部接地。BOOT_CFG2全部接地，除了BOOT_CFG2[3]，此位用来选择SD卡启动接口。BOOT_CFG1，0，1，2都是顶死的。3，4，5，6，7是可以设置的。

正点原子开发板BOOT电路设置。核心板LCD_DATA0~23基本47K下拉。

## 3、正点原子ALPH开发板启动原理分析

# 二、启动头文件

## 1、Boot Rom做的事情。

设置内核时钟为396MHz。使能MMU和Cache，使能L1cache L2 cache MMU，目的就是为了加速启动。

从BOOT_CFG设置的外置存储中，读取image，然后做相应的处理。

## 2、IVT和Boot Data数据

Bin文件前面要添加头部。可以得到，我们烧写到SD卡中的load.imx文件在SD卡中的起始地址是0x400，也就是1024。

头部大小为3KB，加上偏移的1KB，一共是4KB，因此在SD卡中bin文件起始地址为4096。

IVT大小为32B/4=8条。

IVT+Boot Data的数据，很多是我从NXP官方u-boot.imx文件里面提取出来的。

## 3、DCD数据

Device configuration data，DCD数据就是 配置6ULL内部寄存器的。

首先，将CCRG0~CCGR6全部写为0XFFFFFFFF,表示打开所有外设时钟。然后就是DDR初始化参数。设置DDR控制器，也就是初始化DDR。

## 4、其他的数据

检查数据命令、NOP命令、解锁命令。这些其实也都属于DCD

---

# 第8讲 C语言版本LED驱动实验

# 一、C语言运行环境构建

## 一、设置处理器模式

设置6ULL处于SVC模式 下。设置CPSR寄存器的bit4-0，也就是M[4:0]为10011=0X13。读写状态寄存器需要用到MRS和MSR指令。MRS将CPSR寄存器数据读出到通用寄存器里面，MSR指令将通用寄存器的值写入到CPSR寄存器里面去。

### 二、设置sp指针

Sp可以指向内部RAM，也可以指向DDR，我们将其指向DDR。Sp设置到哪里？512MB的范围0x80000000~0x9FFFFFFF。栈大小，0x200000=2MB。处理器栈增长方式，对于A7而言是向下增长的。设置sp指向0x80200000。

## 三、跳转到C语言

使用b指令，跳转到C语言函数，比如main函数。

# 二、软件编写

# 三、链接脚本

链接脚本描述了要连接的文件，以及链接顺序，和链接首地址

---

# 第9讲 模仿STM32驱动开发实验

# 一、STM32寄存器结构体详解

对于STM32而言，使用一个结构体将一个外设的所有寄存器都放到一起。

# 二、修改驱动

1、添加清除bss段代码

2、添加寄存器结构体

在结构体中添加寄存器的时候一定要注意地址的连续性，如果不连续的话要添加占位。

3、修改驱动

# 三、编译下载验证

---

# 第10讲 NXP官方SDK使用实验

# 一、官方SDK移植

## 1、新建cc.h文件

SDK包里面会用到很多数据类型，所以我们需要在cc.h里面定义一些常用的数据类型。

## 2、移植文件

需要移植的文件fsl_common.h、fsl_iomuxc.h、MCIMX6Y2.h。

设备为MCIMX6Y2,

# 二、编写驱动

# 三、IO函数

IOMUXC_SetPinMux(uint32_t muxRegister,		0x020E0068U

uint32_t muxMode,			0x5U

uint32_t inputRegister,		0x00000000U

uint32_t inputDaisy,			0x0U

uint32_t configRegister,		0x020E02F4U

uint32_t inputOnfield)		0

IOMUXC_SetPinConfig(uint32_t muxRegister,

uint32_t muxMode,

uint32_t inputRegister,

uint32_t inputDaisy,

uint32_t configRegister,  0x020E02F4U

uint32_t configValue)    0x10B0

, , , ,

---

# 第11讲 BSP工程管理实验

# 一、BSP工程管理原理

BSP工程管理的目的就是为了模块化整理代码，同一个属性的文件存放在同一个目录里面。

1、新建所需的文件夹，将同一属性的文件放到相应的文件夹中。

2、修改clk、led、delay驱动，创建对应的驱动文件，然后放置到对应的目录中。

3、根据编写的新驱动文件，修改main.c文件内容。

设置VSCODE头文件路径。先创建.vscode目录，然后打开c/c++配置器，会在.vscode目录下生成一个叫做c_cpp_properties.json的文件

# 二、Makefile编写

Makefile指定头文件路径，需要-I。我们编译源码的时候需要指定头文件路径。比如

bsp/clk/bsp_clk.h 变为-I bsp/clk/bsp_clk.h

通过一堆的变量，将要编译的原材料准备好了。

Makefile静态模式

<targets ...>: <target-pattern>: <prereq-patterns ...>

$(OBJS): obj/%.o : %.S 表示将所有的.S文件编译为.o并且存放到obj目录下去。

---

# 第12讲 蜂鸣器实验

# 一、硬件原理图分析

BEEP控制IO为SNVS_TAMPER1，当输出高电平的时候蜂鸣器关闭，输出低电平的时候蜂鸣器打开。

# 二、实验程序编写

1、初始化SNVS_TAMPER1这个IO复用为GPIO5_IO01

2、设置SNVS_TAMPER1这个IO的电气属性。

3、初始化GPIO

4、控制GPIO输出高低电平。

---

# 第13讲 按键输入实验

# 一、硬件原理图分析

按键KEY0链接到了UART1_CTS引脚上。默认情况下UART1_CTS为高，当按下KEY0以后UART1_CTS为低。

# 二、实验程序编写

1、设置UART1_CTS复用为GPIO1_IO18

2、设置UART1_CTS的电气属性。

3、配置GPIO1_IO08为输入模式。

4、读取按键值，也就是GPIO1_IO08的高低电平

# 三、加上清除BSS段，代码不运	行

__bss_start = 0X87800289。对于32位的SOC来说，一般访问是4字节访问的。0X0,0X4,0X8,0XC。芯片处理的时候以4字节访问，因此会从0X878000288开始清除BSS段。然而0X878000288不属于BSS段。所以我们需要对__bss_start进行四字节对其。按照四字节对其的原理，__bss_start=0X8780028C。所以需要设置__bss_start为四字节对其。

---

# 第14讲 主频和时钟配置实验

# 一、硬件原理图分析

1、32.768khz的晶振，共给RTC使用。

2、在6U的T16和T17这两个IO上接了一个24MHz的晶振。

# 二、I.MX6U系统时钟分析

## 1、7路PLL

为了方便生成时钟，6从24MHz晶振生出来7路PLL。这7路PLL中有的又生出来PFD。

PLL1：ARM PLL供给ARM内核。

PLL2：sysytem PLL，528MHz，528_PLL，此路PLL分出了4路PFD，分别为PLL2_PFD0~PFD3

PLL3: USB1 PLL，480MHz 480_PLL，此路PLL分出了4路PFD，分别为PLL3_PFD0~PFD3。

PLL4: Audio PLL，主供音频使用。

PLL5: Video PLL，主供视频外设，比如RGB LCD接口，和图像处理有关的外设。

PLL6：ENET PLL，主供网络外设。

PLL7: USB2_PLL ,480MHz，无PFD。

## 2、各路PLL分出的PFD

## 3、时钟树

## 4、外设是如何选择合适的时钟

比如ESAI时钟源选择：

PLL4、PLL3_PFD2、PLL5、PLL3。

## 5、要初始化的PLL和PFD

PLL1，

PLL2，以及PLL2_PFD0~PFD3.

PLL3以及PLL3_PFD0~PFD3.

一般按照时钟树里面的值进行设置。

# 三、I.MX6U系统配置

## 1、系统主频的配置

①、要设置ARM内核主频为528MHz，设置CACRR寄存器的ARM_PODF位为2分频，然后设置PLL1=1056MHz即可。CACRR的bit3~0为ARM_PODF位，可设置0~7，分别对应1~8分频。应该设置CACRR寄存器的ARM_PODF=1。

②、设置PLL1=1056MHz。PLL1=pll1_sw_clk。pll1_sw_clk有两路可以选择，分别为pll1_main_clk，和step_clk，通过CCSR寄存器的pll1_sw_clk_sel位(bit2)来选择。为0的时候选择pll1_main_clk，为1的时候选额step_clk。

③、在修改PLL1的时候，也就是设置系统时钟的时候需要给6ULL一个临时的时钟，也就是step_clk。在修改PLL1的时候需要将pll1_sw_clk切换到step_clk上。

③、设置step_clk。Step_clk也有两路来源，由CCSR的step_sel位(bit8)来设置，为0的时候设置step_clk为osc=24MHz。为1的时候不重要，不用。

④、时钟切换成功以后就可以修改PLL1的值。

⑤、通过CCM_ANALOG_PLL_ARM寄存器的DIV_SELECT位(bit6~0)来设置PLL1的频率，公式位：

Output = fref*DIV_SEL/2  1056=24*DIV_SEL/2=>DIEV_SEL=88。

设置CCM_ANALOG_PLL_ARM寄存器的DIV_SELECT位=88即可。PLL1=1056MHz

还要设置CCM_ANALOG_PLL_ARM寄存器的ENABLE位(bit13)为1，也就是使能输出。

⑥、在切换回PLL1之前，设置置CACRR寄存器的ARM_PODF=1！！切记。

## 2、各个PLL时钟的配置

PLL2和PLL3。PLL2固定为528MHz，PLL3固定为480MHz。

①、初始化PLL2_PFD0~PFD3。寄存器CCM_ANALOG_PFD_528用于设置4路PFD的时钟。比如PFD0= 528*18/PFD0_FRAC。设置PFD0_FRAC位即可。比如PLL2_PFD0=352M=528*18/PFD0_FRAC，因此FPD0_FRAC=27。

②、初始化PLL3_PFD0~PFD3

## 3、其他外设时钟源配置

AHB_CLK_ROOT、PERCLK_CLK_ROOT以及IPG_CLK_ROOT。

因为PERCLK_CLK_ROOT和IPG_CLK_ROOT要用到AHB_CLK_ROOT，所以我们要初始化AHB_CLK_ROOT。

①、AHB_CLK_ROOT的初始化。

AHB_CLK_ROOT=132MHz。

设置CBCMR寄存器的PRE_PERIPH_CLK_SEL位，设置CBCDR寄存器的PERIPH_CLK_SEL位0。设置CBCDR寄存器的AHB_PODF位为2，也就是3分频，因此396/3=132MHz。

②、IPG_CLK_ROOT初始化

设置CBCDR寄存器IPG_PODF=1，也就是2分频。

③、PERCLK_CLK_ROOT初始化

设置CSCMR1寄存器的PERCLK_CLK_SEL位为0，表示PERCLK的时钟源为IPG。

---

# 第15讲 GPIO中断实验

# 一、回顾STM32中断系统

## 1、STM32中断向量表

ARM芯片从0X00000000开始运行，执行指令。在程序开始的地方存放着中断向量表。中断向量表主要功能是描述中断对应的中断服务函数。

对于STM32来说代码最开始的地址存放堆栈栈顶指针。

## 2、中断向量偏移

一般ARM从0X000000000地址开始运行，对于STM32我们设置连接首地址为0X8000000。

如果代码一定要从0X8000000开始运行，那么需要告诉一下soc内核。也就是设置中断向量偏移。设置SCB的VTOR寄存器为新的中断向量表起始地址即可。

## 3、NVIC中断控制器。

NVIC就是中断管理机构。使能和关闭指定的中断、设置中断优先级。

## 4、中断服务函数的编写

中断服务函数就是中断要做的事情。

# 二、Cortex-A7中断系统

## 1、Cortex-A中断向量表

Cortex-A中断向量表有8个中断，其中重点关注IRQ。Cortex-A的中断向量表需要用户自己去定义。

## 2、中断向量偏移

我们的裸机历程都是从0X87800000开始的，因此要设置中断向量偏移。

## 3、GIC中断控制器。

同NVIC一样，GIC用于管理Cortex-A的中断。GIC提供了开关中断，设置中断优先级。

## 4、IMX6U中断号

为了区分不同的中断，引入了中断号。ID0~ID15是给SGI,ID16~ID31是给PPI。剩下的ID32~1019给SPI，也就是按键中断、串口中断。。。。

6ULL支持128个中断。

## 4、中断服务函数的编写

一个是IRQ中断服务函数的编写，另一个就是在IRQ中断服务函数里面去查找并运行的具体的外设中断服务函数，

# 三、GIC中断控制器

# 四、中断实验编写

## 1、编写按键中断例程。

KEY0使用UART1_CTS这个IO。编写UART1_CTS的中断代码。

## 2、修改start.S

添加中断向量表，编写复位中断服务函数和IRQ中断服务函数。

编写复位中断服务函数，内容如下：

①、关闭I,D Cache和MMU。

②、设置处理器9中工作模式下对应的SP指针。要使用中断那么必须设置IRQ模式下的SP指针。索性直接设置所有模式下的SP指针。

③、清除bss段。

④、跳到C函数，也就是main函数

## 3、CP15协处理器

MRC: 将 CP15 协处理器中的寄存器数据读到 ARM 寄存器中。

MRC 就是读 CP15 寄存器， MCR 就是写 CP15 寄存器， MCR 指令格式如下：

MCR{cond} p15, <opc1>, <Rt>, <CRn>, <CRm>, <opc2>

MRC p15, 0, r0, c0,c0,0

现在要关闭I,D ache和MMU，打开Cortex-A7参考手册到105页，找到SCTLR寄存器。也就是系统控制寄存器，此寄存器bit0用于打开和关闭MMU，bit1控制对齐，bit2控制D Cache的打开和关闭。Bit11用于控制分支预测。Bit12用于控制I Cache。

中断向量偏移设置

将新的中断向量表首地址写入到CP15协处理器的VBAR寄存器。

MCR{cond} p15, <opc1>, <Rt>, <CRn>, <CRm>, <opc2>

MRC p15,0,r0,c12,c0,0 	//

MCR p15,0,r0,c12,c0,0

IRQ中断服务函数

mrc p15, 4, r1, c15, c0, 0   读取CP15的CBAR寄存器。CBAR寄存器保存了GIC控制器的寄存器组首地址。GIC寄存器组偏移0x1000~0x1fff为GIC的分发器。0x2000~0x3fff为CPU接口端。意味我们可以访问GIC控制器了！

代码中，R1寄存器吧保存着GIC控制器的CPU接口端基地址。读取CPU接口段的GICC_IAR寄存器的值保存到R0寄存器里面。可以从GICC_IAR的bit9~0读取中断ID，我们读取中断ID的目的就是为了得到对应的中断处理函数。

system_irqhandler就是具体的中断处理函数，此函数有一个参数，为GICC_IAR寄存器的值。

system_irqhandler处理完具体的中断以后，需要将对应的中断ID值写入到GICC_EOIR寄存器里面。

---

# 第16讲 EPIT定时器实验

# 一、EPIT简介

1、EPIT是32位的一个向下计数器。

2、EPIT的时钟源可以选择，我们选择ipg_clk=66MHz。

3、可以对时钟源进行分频，12位的分频器，0~4095分别代表1~4096分频。

4、开启定时器以后，计数寄存器会每个时钟减1，如果和比较寄存器里面的值相等的话就会触发中断。

EPIT有两种工作模式：

Set-add-forget，一个是free-runing

5、6ULL有两个EPIT定时器。

EPIT_CR寄存器用于配置EPIT。

# 二、实验原理简介

EPIT_CR bit0为1，设置EPIT使能，bit1为1，设置计数器的初始值为记载寄存器的值。Bit2为1使能比较中断，bit3为1设置定时器工作在set-and-forget模式下。Bit15~bit4设置分频值。Bit25:24设置时钟源的选择，我们设置为1，那么EPIT的时钟源就为ipg_clock=66MHz

EPIT_SR寄存器，只有bit0有效，表示中断状态，写1清零。当OCIF位为1的时候表示中断发生，为0的时候表示中断未发生。我们处理完定时器中断以后一定要清除中断标志位。

EPIT_LR寄存器设置计数器的加载值。计数器每次计时到0以后就会读取LR寄存器的值重新开始计时。

CMPR比较计数器，当计数器的值和CMPR相等以后就会产生比较中断。

使用EPIT实现500ms周期的定时器。我们在EPIT中断服务函数里面让LED灯亮灭。

# 三、实验程序编写

---

# 第17讲 定时器按键消抖实验

# 一、定时器按键消抖简介

当按键按下以后，进入到中断服务函数中，开始一个定时器，定时周期位10ms，只有最后一个抖动信号开启的定时器才能完成的执行完一个周期。当定时器产生周期中断以后就在中断服务函数里面做具体的处理，比如开关蜂鸣器。

# 二、实验原理简介

# 三、实验程序编写

---

# 第18讲 高精度延时实验

# 一、GPT定时器简介

以前的延时函数就采用空指令执行来实现，延时肯定不准确！当我们修改了6ULL的主频以后，采用空指令的延时函数就不准了！因此我们需要高精度的延时函数，而且不随着主频的变化而改变。

STM32使用SYSTICK这个硬件定时器来实现高精度延时，因此我们可以在6U里面使用一个硬件定时器来实现高精度延时。

本讲我们使用6U的GPT定时器来实现高精度延时。

GPT定时器是32位向上计数器。

GPT定时器有捕获的功能。

GPT定时器支持比较输出或中断功能。

GPT定时器有一个12位的分频器。

GPT时钟源可以选择，这里我们使用ipg_clk=66M作为GPT的时钟源。

GPT定时器有两种工作模式：restart和free-run。

Restart模式下：定时器计数值和比较寄存器OCR的值相等的话定时器就会重新从0开始计时。注意！只有比较通道1才有此功能。

Free-run模式：所有三个输出比较通道都适用。从0开始一直加到0xffffffff，然后重新从0开始，周而复始。

GPT_CR寄存器，bit0为GPT使能位，为0的时候关闭GPT，为1的时候使能GPT。Bit1确定GPT定时器计数器的初始值，为0的时候表示GPT定时器计数值默认为上次关闭的时候遗留的值，为1的话计数值为0。Bit8~6为时钟源的选择，设置为1，表示GPT时钟源为ipg_clk=66MHz。bit9设置GPT定时器工作模式，为0的时候工作在restart模式，为1的时候工作在free-run模式。Bit15软件复位。

GPT_CR寄存器的bit11~0为分频值，可设置0-4095，表示1~4096分频。

GPT_SR寄存器，bit5表示溢出发生，bit4和bit3分别为输入通道2和1的捕获中断标志位。Bit2~0,也就是OF3~OF1为比较中断。

GPT_IR寄存器，也就是中断使能寄存器

# 二、GPT定时器使用

# 三、高精度延时原理简介

# 四、实验程序编写

---

# 第19讲 串口实验

# 一、串口协议简介

1

# 二、6ULL串口UART原理

6ULL的UART_URXD寄存器保存这串口接收到的数据。

UART_UTXD寄存器为发送数据寄存器，如果需要通过串口发送数据，只需要将数据写入到UART_UTXD寄存器里面。

UART_UCR1~UCR4都是串口的控制寄存器。UART_UCR1的bit0是UART的使能位，为1的时候使能UART。Bit14为自动检测波特率使能位，为1的时候使能波特率自动检测。

UART_UCR2的bit0为软件复位位。为0的时候复位UART。Bit1使能UART的接收，我们要配置为1。Bit2为发送使能，要设置为1。Bit5设置数据位，0的话表示7位数据位，1的话表示8位数据位。Bit6设置停止位，0的话表示1位停止位，1的话表示2位。Bit7奇偶校验位，为0的时候是偶校验，为1的时候是计校验。Bit8校验使能位，为0的时候关闭校验。

UART_UCR3的bit2必须为1！！！

UART_UFCR寄存器的bit9~7设置分频值，UART的时钟源=PLL3/6=480/6=80MHz。CSCDR1寄存器的UART_CLK_SEL位设置UART的时钟源，为0的时候UART时钟源为80MHz

,为1的时候UART时钟源为24M晶振。CSCDR1寄存器的UART_CLK_PODF位控制分频，一般设置为1分频，因此UART_CLK_ROOT=80MHZ

UART_UFCR、UART_UBIR和UART_UBMR这三个寄存器决定了串口波特率。

UART_USR2寄存器的bit0为1的时候表示有数据可以读取。Bit3为1的时候表示数据发送完成。

# 三、实验程序编写

UART1_TXD使用的IO为UART1_TX_DATA，UART1_RXD所使用的IO为UART1_RX_DATA。

Putc和puts编译的时候会提示吧报错，要在Makefile中添加-fno-builtin

SecuCRT打开以后串口接收到乱码，因为Linux默认用UTF-8编码，因此我们需要设置SecureCRT的编码模式为UTF-8

我们移植的printf不支持浮点计算和输出！！！！！

---

# 第20讲 DDR3实验

# 一、DDR内存简介

## 1、RAM和ROM

RAM：

## 2、SRAM

一开始是芯片内部RAM，后面因为应用需求需要外扩RAM，比如STM32F103/F407开发外扩1MB SRAM。

IS62WV51216，这是一个16位宽的1MB的SRAM.

## 3、SDRAM

SDRAM需要时钟线，常见的频率就是100MHz，133MHz，166Mhz，200MHz

## 3、DDR

# 二、DDR3时间参数

## 1、传输速率

DDR3 1600 DDR3 1866、DDR4 2400、DDR4 3200.MT/S.

## 2、tRCD

## 3、CL参数

## 4、tRC

## 5、tRAS

# 三、I.MX6U MMDC控制器

1、多模支持DDR3/DDR3L LPDDR2 x16位

2、MMDC最高支持DDR3频率是400MHz，800MT/S

3、MMDC提供的DDR3连接信号。6ULL给DDR提供了专用的IO，

DDR时钟配置

DDR使用的时钟源为MMDC_CLK_ROOT=PLL2_PFD2=396MHz。在前面历程已经设置为396MHz。

CBCMR寄存器的PRE_PERIPH2_CLK_SE位来选择，也就是bit22:21，设置pre_periph2时钟源，设置为01，也就是PLL2_PFD2作为pre_periph2时钟源。

CBCDR寄存器的PERIPH2_CLK_SEL位，也就是bit26，设置为0，PLL2作为MMDC时钟源，396MHz。

CBCDR寄存器的FABRIC_MMDC_PODF位，bit5:3，设置0，也就是1分频。最终MMDC_CLK_ROOT=396MHz。

# 四、DDR3L初始化与测试

## 1、ddr_stress_tester配置文件

excel配置文件，excel配置好以后realview.inc会同步的更新。

## 2、.inc文件

ddr_stress_tester工具需要用到.inc文件。

## 3、测试

ddr_stress_tester通过USB口将.inc中的配置信息下载到开发板里面。直接进行超频测试的话测试失败。

## 4、做校准

Write leveling calibration

MMDC_MPWLDECTRL0 ch0 (0x021b080c) = 0x00000000

MMDC_MPWLDECTRL1 ch0 (0x021b0810) = 0x00070007

Read DQS Gating calibration

MPDGCTRL0 PHY0 (0x021b083c) = 0x01380138

MPDGCTRL1 PHY0 (0x021b0840) = 0x00000000

Read calibration

MPRDDLCTL PHY0 (0x021b0848) = 0x40402E32

Write calibration

MPWRDLCTL PHY0 (0x021b0850) = 0x40403432

---

# 第21讲 RGBLCD实验

# 一、RGBLCD显示原理简介

## 1、像素点

于一个“小灯“，不管是液晶屏，还是手机，平板，RGBLCD屏幕他都是有由一个个的彩色小灯构成的。彩色点阵屏每个像素点有三个小灯，红色、绿色和蓝色，也叫做RGB。RGB就是光的三原色。通过调整RGB三种颜色的比例，就可以实现姹紫千红的世界。

## 2、分辨率

要想显示文字，图片，视频等等就需要很多个像素点，分辨率说的就是像素点的个数，1080P、720P、2K、4K，8K。1080P=1920*1080，表示一行有1920个像素点，一列有1080个。显示器有尺寸！24村，27村、55寸。尺寸不变的情况下，分辨率越高，显示效果越精细。4K=3840*2160相当于4个1080P

正点原子的RGB屏幕有：4.3寸480*272，800*480，7寸的800*480和1024*600，10.1寸的1280*800。

Iphone4屏幕尺寸是3.5寸，960*640分辨率，PPI=327.

## 3、像素格式

如何将RGB三种颜色进行量化，每种颜色用8bit表示，RGB就需要888共24bit。可以描述出2^24=中颜色16777216=1677万种颜色。现在流行10bit，HDR10，支持HDR效果的10bit面板，RGB10 10 10。

在RGB888的基础上在加上8bit的ALPHA通道，也就是透明通道，ARGB8888=32位。

## 4、LCD屏幕接口

RGB格式的屏幕，一般叫做RGB接口屏。

屏幕接口有：MIPI、LVDS、MCU、RGB接口。

正点原子屏幕ID：使用ID可以识别出不同的屏幕，在RGBLCD屏幕上对R7，G7，B7焊接上拉或下拉电阻实现不同的ID。，

正点原子的ALPHA地板RGB屏幕接口用了3个3157模拟开关。原因是防止LCD屏幕上的ID电阻影响到6ULL的启动。

## 5、LCD时间参数和LCD时序

水平：

HSYNC：水平同步信号，行同步信号，当出现HSYNC信号的时候表示新的一行开始显示

1、产生HSYNC信号，表示新的一行开始显示，HSYNC信号得维持一段时间，这个时间叫做HSPW。

2、HSYNC信号完成以后，需要一段时间延时，这段时间叫做HBP。

3、显示1024个像素点的数据，1024个clk。

3、一行像素显示完成以后，到HSYNC下一行信号的产生之间有个延时，叫做HFP。

因此真正显示一行所需的时间计时HSPW+HBP+WIDTH(屏幕水平像素点个数，比如1024)+HFP=20+140+1024+160=1344CLK.

垂直：

VSYNC：垂直同步信号，帧同步信号，当出现VSYNC信号的时候表示新的一帧开始显示。

1、VSYNC信号，持续一段时间，位VSPW。

2、VSYNC信号完成以后，需要一段时间，叫做VBP

3、VBP信号结束以后，就是要显示的行数，比如600行，

4、所有的行显示完成以后，一段VFP延时，

（VSPW+VBP+height(600)+VFP）* （HSPW+HBP+WIDTH(1024)+HFP）=

像素时钟：

## 6、显存

显存：显示存储空间，采用ARGB8888=32bit=4B。这4个字节的数据表示一个像素点的信息，必须得存起来。1024*600*4=2.5MB。因此需要流出2.5MB的内存给LCD用，方法很简单，直接定义一个32位的数组，u32 lcdframe[1024*600];

# 二、6ULL LCDIF控制器接口原理

1、我们使用DOTCLK接口，也就是VSYNC、HSYNC、ENABLE(DE)和DOTCLK(PCLK)

2、LCDIF_CTRL寄存器，bit0必须置1，bit1设置数据格式24位全部有效，设置为0。Bit5设置LCDIF接口工作在主机模式下，要置1。Bit9:8设置输入像素格式位24bit，写3。Bit11：10，设置数据传输宽度位24bit，写3。Bit13：12设置数据交换，我们不需要交换设置位0。Bit15:14设置输入数据交换，不交换设置位0。Bit17置1，LCDIF工作在DOTCLK模式下。Bit19必须置1，因为工作在DOTCL模式。Bit31是复位功能必须置0.

3、LCDIF_CTRL1寄存器的bit19:16设置位0X7。24位的格式，

4、LCDIF_TRANSFER_COUNT寄存器的bit15：0是LCD一行的像素数，1024。Bit31:16是LCD一共有多少行，600行。

5、LCDIF_VDCTRL0寄存器，bit17:0为vspw参数。Bit20设置vsync信号的宽度单位 ，设置为1。Bit21设置为1。Bit24设置ENABLE信号极性，为0的时候是低电平有效，为1是高电平，我们设置为1。Bit25设置CLK信号极性，设置为0.。bit26设置HSYNC信号极性，设置0，低电平有效，bit27设置VSYNC信号极性，设置为0，低电平有效。Bit28设置1，开始ENABLE信号。Bit29设置为0，VSYNC输出。

6、LCDIF_VDCTRL1寄存器为两个VSYNC信号之间的长度，那就是VSPW+ VBPD+HEIGHT+VFP。

7、CDIF_VDCTRL2寄存器bit17：0是两个HSYNC信号之间的长度，那就是hspw+hbp+width+hfp。Bit31:18为hspw。

8、LCDIF_VDCTRL3寄存器，bit15:0是vbp+vspw。Bit27:16是hbp+hspw。

9、LCDIF_VDCTRL4寄存器，bit17:0是一行有多少个像素点，1024

10、LCDIF_CUR_BUF，LCD当前缓存，显存首地址。

11、LCDIF_NEXT_BUF,LCD下一帧数据首地址。

12、LCD IO初始化。

# 三、LCD像素时钟的设置。

LCD需要一个CLK信号，这个时钟信号是6ULL的CLK引脚发送给RGB LCD的。比如7寸1024*600的屏幕需要51.2MHz的CLK。

LCDIF_CLK_ROOT就是6ULL的像素时钟。我们设置PLL5(video PLL)为LCD的时钟源，

PLL5 CLK=Fref*DIV_SELECT=，DIV_SELECT就是CCM_ANALOG_PLL_VIDEO的bit6:0，也就是DIV_SELEC位，可选范围27-54。设置PLL_VIDEO寄存器的bit20:19为2，表示1分频。设置CCM_ANALOG_MISC2寄存器的bit31:30为0，也就是VIDOE_DIV为0，1分频。

我们不是用小数分频器，因此CCM_ANALOG_PLL_VIDEO_NUM=0，在设置CCM_ALALOG_PLL_VIDEO_DENOM=0。

CCM_CSCDR2寄存器的bit17:15，设置LCDIF_PRE_CLK_SEL，选择LCDIF_CLK_ROOT的时钟源，设置为0x2。表示LCDIF时钟源为PLL5。Bit14:12为LCDIF_PRED位，设置前级分频，可以设置0~7，分别对应1~8分频。

CCM_CBCMR寄存器，bit25:23为LCDIF_PODF，设置第二级分频，可以设置为0~7，分别对应1~8分频。

继续设置CCM_CSCDR2寄存器的bit11：9为LCDIF_CLK_SEL，选择LCD CLK的最终时钟源，设置为0，LCDIF的最终时钟源来源于pre-muxed LCDIF clock

# 四、LCD驱动程序编写

1、如果使用的正点原子的开发板和RGB屏幕，那么在驱动LCD之前，要先读取屏幕ID。

# 无、LCD操作API函数编写

---

# 第22讲 RTC实验

# 一、RTC原理详解

1、6U内部自带到了一个RTC外设，确切的说是SRTC。6U和6ULL的RTC内容在SNVS章节。6U的RTC分为LP和HP。LP叫做SRTC，HP是RTC，但是HP的RTC掉电以后数据就丢失了，即使用了纽扣电池也没用。所以必须要使用LP，也就是SRTC。

SNVS章节有些是跟加密有关的，需要与NXP签订NDA协议才可以拿到。

RTC分为SNVS_LP和SNVS_HP，

如果做产品，建议使用外置RTC芯片，PCF8563。

RTC很类似定时器，外接32.768KHz的晶振，然后就开始计时，RTC使用两个寄存器来保存计数值。

RTC使用很简单，打开RTC，然后RTC就开始工作，我们要做的就是不断地读取RTC计数寄存器，获取时间值，或者向RTC计数器写入时间值，也就是调整时间。

SNVS_HPCOMR的bit31置1，表示所有的软件都可以访问SNVS所有寄存器。Bit8也是和安全有关的，我们置1，也可以不置1.

SNVS_LPCR寄存器，bit0置1，开始SRTC功能。

SNVS_LPSRTCMR的bit14:0为RTC计数寄存器的高15位

SNVS_LPSRTCLR是低32为RTC计数器，与LPSRTCMR共同组成了SRTC计数器，，每1秒数据加1。

6U的RTC模式从1970年1月1日0时0点0分0秒。

# 二、时间乱码的问题

1、问题

当我们按照6U的参考手册编写代码，读取SRTC的LPSRTCMR和LPSRTCLR获取时间值的时候，发现按照手册的说法，时间是错误的。

手册上写的：LPSRTCMR是SRTC的高15bit。LPSRTCLR寄存器是SRTC的低32位。RTC计数器是47bit。

1、问题解决方法

LPSRTCMR作为SRTC计数器的高15位，但是LPSRTCLR寄存器bit31：15作为SRTC计数器的低17位。相当于SRTC的计数器是个32位的。不是47位！

---

# 第23讲 I2C实验

# 一、IIC协议详解

1、ALPHA开发板上有个AP3216C，这是一个IIC接口的器件，这是一个环境光传感器。AP3216C连接到了I2C1上:

I2C1_SCL: 使用的是UART4_TXD这个IO，复用位ALT2

I2C1_SDA: 使用的是UART4_RXD这个IO。复用为ALT2

2、I2C分为SCL和SDA，这两个必须要接上拉电阻到VCC，比如3.3V，一般是4.7K上拉电阻。

3、I2C总线支持多从机，通过从机地址来区分访问哪个从机。

# 二、6ULL I2C接口详解

1、6UL的I2C频率标准模式100kbit/S，快速模式400Kbit/S

2、时钟源选择perclk_clk_root=ipg_clk_root=66MHz

3、IFDR寄存器设置I2C频率，bit5:0设置频分值，假如我们现在需要100kbit的速率，那么66000000/100000=660。经过查找IC位设置位0X38或0X15的时候，为640分频，66000000/640=103.125Kbit.

4、I2CR寄存器，bit7为I2C使能位，置1使能I2C。bit5为主从模式选择位，为0表示从机，为1表示主机。Bit4为发送/接收设置位，为0的时候是接收，为1的时候是发送

5、I2SR寄存器，bit7为传输完成位，为0表示正在发送，为1表示发送完成。Bit5是I2C忙闲位，为0的时候I2C总线空闲，为1的时候I2C总线忙。Bit0是读确认位，也就是ACK信号

6、I2DR寄存器，数据寄存器。

# 三、AP3216C简介

1、AP3216C是一个三合一的环境光传感器，ALS+PS+IRLED，ALS是环境光，PS是接近传感器，IR是红外LED灯。I2C接口，最高400Kbit/S的频率。

2、环境光，ALS是16位输出。

3、接近传感器PS，10bit输出。IR传感器也是10bit

4、AP3216C的从机地址位0X1E。

5、0X0A是IR Ddata low。Bit7为0的时候表示IR和PS数据有效，为1的时候IR和PS数据无效。Bit1:0是IR的低2位。

6、0X0B是IR Data high，big7：0是高字节。与0X0A一起组成10bit的数据。

7、0X0C和0X0D分别位ALS的低8位和高8位。

8、0X0E的bit3:0是低4位数据，0X0F的bit5:0是高6位数据。加起来就是10位

9、0X00是系统配置寄存器，bit2:0设置AP3216C开始那些传感器，我们需要设置位011，也就是0x3，表示开始ALS+PS+IR。

# 四、实验程序编写

---

# 第24讲 SPI实验

# 一、SPI协议详解

1、SPI相比I2C最大的优势有两点：一个是速度快，最高可以大几十M，甚至上百MHz，第二个就是SPI是个全双工。

2、SPI接口和I2C一样，一个SPI接口可以连接多个SPI外设，SPI通过CS引脚/数据线，片选引脚来选择和哪个SPI外设通信。SPI通信前先将指定的SPI外设对应的CS引脚拉低来选中此设备。

3、ALPHA开发板上通过ECSPI3接口连接了一个6轴传感器，引脚如下：

ECSPI3_SCLK : UART2_RX

ECSPI3_MOSI：UART2_CTS

ECSPI3_SS0：UART2_TXD

ECSPI3_MISO: UART2_RTS

6ULL一个SPI主接口有4个硬件片选，分别为SS0~SS3。

4、根据CPOL和CPHA可以设置四种工作模式，一般使用CPOL=0、CPHA=0。

# 二、6ULL SPI接口详解

1、6ULL的SPI接口叫做ECSPI，支持全双工、主丛可配置。

2、4个硬件片选信号，可以使用软件片选，这样一个SPI接口所能连接的外设就无限制了。

1、RXDATA寄存器为接收到的数据。

2、TXDATA寄存器为发送数据寄存器。

3、CONREG寄存器为配置寄存器，bit0置1，使能SPI。Bit3置1，表示当向TXFIFO写入数据以后马上开启SPI突发访问，也就是发送数据。Bit7:4设置SPI通道主从模式，bit7为通道3，bit4为通道0，我们使用到了SS0，也就是通道0，因此需要设置bit4为1。Bit19：18设置为00，我们使用到SS0，也就是通道0。Bit31:30设置突发访问长度，我们设置为7，也就是8bit突发长度，一个字节。

4、CONFIGREG寄存器的bit0为PHA，设置为0，表示 串行时钟的第一个跳变沿开始采集数据。设置bit4为PO，设置为0，表示SCLK空闲的时候为低电平。Bit8设置0。Bit12设置 为0。Bit16设置为0，表示空闲的时候数据线为高。Bit20设置为0，表示SCLK空闲的时候为低。

5、STATREG寄存器，bit0表示TXFIFO为空，我们在发送数据之前要等待TXFIFO为空，也就是等待bit0为1。Bit3表示RXFIFO是否有数据，为1的时候示RXFIFO至少有1个字的数据，我们在接收数据的时候要等到bit3为1。

6、PERIODREG寄存器，bit14:0设置wait states时间，我们设置为0X2000。Bit15设置wait states的时钟源为SPI CLK，将此位设置0。Bit21:16表示片选信号的延时，可设置0-63，这里设置为0.

7、SPI时钟设置！

SPI时钟源最终来源于pll3_sw_clk=480MHz/8=60MHz，设置CSCDR2寄存器的bit18为0，也就是ECSPI时钟源为60MHz。bit24:19设置为0，表示1分频，因此最终进入到SPI外设的时钟源为60MHz

ECSPI模块还需要对时钟进行两级分频，由ECSPI_CONREG寄存器设置。Bit15:12设置前级分频，可以设置0~0xf，表示1~16分频。Bit11:8设置2级分频，设置2^n分频，n=0~15.

# 三、ICM20608简介

# 四、实验程序编写

1、我们在使用浮点计算的时候程序卡死了，因为我们没有开始6UL的硬件浮点运算。我们在编译的时候没有使用浮点。解决此问题需要两点：

①、开启6UL的硬件浮点单元

②、编译的是时候指定硬件浮点。

---

# 第25讲 多点电容触摸屏实验

# 一、多点电容触摸屏简介

1、多点触摸，不需要按下。

2、电容触摸屏需要一个IC驱动控制的，一般是I2C接口，多点触摸屏驱动最终就是一个I2C外设驱动。

正点原子电容触摸屏，4.3寸都是GT9147 IC，7寸2款，一个是FT5206、一个是FT5426。

触摸屏IP:

CT_INT，触摸中断线，连接到了GPIO1_IO09

I2C2_SCL：连接到了UART5_TXD

I2C2_SDA：连接到了UART5_RXD

RESET：连接到了SNVS_TAMPER9

电容触摸芯片输出的触摸点坐标信息为对应的屏幕像素点信息，因此不需要校准。电阻屏需要校准。

# 二、FT54x6/FT52x6电容触摸芯片简介

1、IIC接口，最大400KHz

2、正点原子7寸屏幕FT5426的IIC地址为0X38.

3、需要用到的寄存器

DEVICE_MODE 0X00，需要设置为0X0，表示正常运行模式。

ID_G_LIB_VERSION_H以及ID_G_LIB_VERSION_L 0XA1和0XA2。表示固件版本号。

ID_G_MODE 0XA4，设置为1，表示采用中断方式上报触摸信息。

TD_STATUS 0X02，当前触摸点的个数，1~5。

TOUCH1_XH 0X03开始记录着触摸屏的触摸点坐标信息，一个触摸点6个寄存器，一共需要5*6=30个寄存器。一直读取到0X20

一个触摸点坐标信息用12bit表示，其中H的bit3:0这4个bit为高4位，L寄存器的bit7:0为低8位。

对于XH寄存器，bit7:6表示事件，很重要。

YH寄存器的bit7:4表示触摸ID，

# 三、实验程序编写

---

# 第26讲 PWM背光实验

# 一、PWM简介

1、6ULL的PWM是16位计数器，

2、有4个16位的FIFO。

3、一个12位的分频器

4、正点原子LCD屏幕的背光IO连接到了GPIO1_IO08上。GPIO1_IO08可以复用位PWM1_OUT信号。

PWM计数器从0X0000开始计数，当计数器的值等于PWMPR+1的时候定时器就会重新开始下一个周期的运行，因此PWMPR寄存器控制着PWM频率。

FIFO保存着采样值，当我们向PWMSAR寄存器写采样值的时候会写道FIFO里面，内每当读取一次PWMSAR寄存器，FIFO里面的数据都会减一，或者每产生一个PWM信号，FIFO的数据也会减一。直到FIFO为空，那么就无法再产生PWM信号。FIFO为空的时候会产生中断，我们可以在中断中向FIFO写入采样数据，也就是向PWMSAR写数据。

PWMCR寄存器，bit0是PWM使能信号，bit2:1设置为0，每个周期使用FIFO里面的一个数据。Bit15:4，PWM分频设置，可以设置0~4095，对应1~4096分频。Bit17:16设置PWM时钟源，设置为1，表示使用ipg_clk=66MHz。bit19:18，设置为0。Bit27：26，设置为01，表示当FIFO里面空余位置大于2的时候FIFO为空。

PWMIR寄存器，bit0设置为1，开启FIFO空中断。

# 二、实验程序编写