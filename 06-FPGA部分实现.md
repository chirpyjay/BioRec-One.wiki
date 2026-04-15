# 6.FPGA部分实现

<p align="center">
    <img src="21.jpg" alt="架构框图" width="700"; height:auto; display:inline-block; margin:0; padding:0;"/>
</p>

FPGA是GW1NR-9，比较轻量小巧，这里直接使用了 [Sipeed Tang Nano 9K开发板](https://wiki.sipeed.com/hardware/zh/tang/Tang-Nano-9K/Nano-9K.html) 。

## 6.1.数字滤波

ADC工作在3600SPS采样率，采集到的数据首先进入FIR低通滤波器，用于限制系统带宽。这里直接使用高云提供的Basic FIR IP核，之前做过的一些尝试记录在： [ADS1259配合高云Basic FIR核的尝试 - 哔哩哔哩](https://www.bilibili.com/read/cv41910839/?opus_fallback=1) 。


FIR低通的抽头数为200taps，输入数据与系数位宽均为24bit，输出位宽为54bit饱和截位到24bit。FPGA内预置了3组滤波系数，由MCU控制切换，实现40/100/200Hz三档低通带宽配置。

<p align="center">
<img src="52.jpg" width="3000" />
</p>

简单试了试：向AFE输入3mVpp正弦信号，经ADC采集、FIR处理后由DAC输出，用示波器扫频得到三档带宽对应的Bode图。

可以看到低通滚降较为陡峭；通带内低频部分相位曲线基本保持平行。由于AFE与DAC包含模拟滤波环节，相位特性并非严格线性。

------

在继续做高通时发现：由于数据位宽大，继续用FIR IP核的话DSP资源会吃紧；而0.67Hz的高通截止频率也意味着FIR需要很高的阶数。对于陷波器，用FIR做带阻同样阶数很高，效果也不理想。

<p align="center">
<img src="51.jpg" width="550" />
</p>

因此高通和陷波滤波器用定点IIR实现，参考了 [直接型IIR滤波器Verilog实现_杜勇FPGA ](https://www.bilibili.com/video/BV1o1421f7Bf/) ，主要做法是把量化后的系数拆成移位和加减。

<p align="center">
<img src="50.jpg" width="650" />
</p>

高Q值IIR陷波器在噪声冲激作用下，容易产生50Hz振铃甚至持续振荡。

这里的处理方式比较“粗暴”：将IIR输出的i_data再经过高通滤波得到hpf_out；对其中的振铃脉冲进行计数，当单位时间内的脉冲数peak_cnt超过阈值时，拉高alarm信号复位IIR模块，避免演变为持续振荡。

<p align="center">
<img src="54.jpg" width="250" />
</p>

分别在开启和关闭陷波器时，给AFE输入50Hz满量程信号，各导出约180k点数据，用于测试陷波深度。

<p align="center">
<img src="53.jpg" width="650" />
</p>

实测工频陷波深度约45dB。

<p align="center">
<img src="55.jpg" width="500" />
</p>

示波器测量陷波器开启前后DAC的输出，−3dB带宽为2*(51.65-50)Hz=3.3Hz，对应的Q值为50/3.3=15.15。

从Q值、陷波频点的准确度及稳定性上说，在数字域实现工频陷波相较于模拟域的双T或 [Fliege](https://www.bilibili.com/video/BV1FULkzyEdr/ ) 结构更具优势。

------

在经过低通、高通和陷波处理后，数据被分为三路：

- 以3600SPS送入DAC；

- 6倍抽取至600SPS，写入FIFO供MCU读取；

- 18倍抽取至200SPS，送入Pan–Tompkins模块。

## 6.2.Pan–Tompkings算法

<p align="center">
<img src="55_2.jpg" width="300" />
</p>

Pan–Tompkins算法用于检测R波，相邻两个R波之间的间隔（RR间期）可以反映心率。

<p align="center">
<img src="55_1.jpg" width="500" />
</p>

算法首先通过一系列预处理步骤对信号进行整形，包括5~11Hz带通滤波、微分、平方以及滑动平均，以强化R波的特征。

<p align="center">
<img src="56.jpg" width="300" />
</p>

在此基础上进行峰值检测，并通过动态阈值将R波与噪声区分开来。

其中，检测到的R波峰值和噪声峰值分别经过中位数滤波，得到：R波峰值估计值SPK、噪声峰值估计值NPK。

SPK与NPK共同参与阈值计算，用于判断当前PEAK是否为R波；判定结果又会反过来更新SPK和NPK，使阈值随信号状态自适应调整。更详细的整理记录在： [Pan–Tompkins算法的梳理 - 哔哩哔哩](https://www.bilibili.com/read/cv42028826/?opus_fallback=1) 

<p align="center">
<img src="57.jpg" width="2000" />
</p>

尝试在FPGA上实现，用示波器录制了一段AFE输出的实际波形，作为仿真阶段的参照。

可以看到信号经过整形和峰值检测，最终输出了RR间期。

<p align="center">
<img src="59.gif" width="600" />
</p>


<p align="center">
<img src="58.jpg" width="600" />
</p>

仿真可行后在实际硬件上试试。

黄色为ECG信号经ADC采样后由DAC实时输出到示波器；红色为FPGA根据检测到的RR间期翻转IO，能看到下降沿比较好地跟随ECG的R波，少量噪声和基线漂移对检测效果没有明显影响。

------

Pan–Tompkings算法产生于1985年，它没有涉及复杂的理论，比较偏工程主导。其中不少参数都是作者通过实验确定的：在不同参数组合下统计算法的误检和漏检次数，再从中选取效果较好的配置。

 <p align="center">
 <img src="60.jpg" width="800" />
 </p>

例如峰值水平（SPK、NPK）的估计方式（平均、中位数或一阶IIR滤波），以及检测阈值的系数，都是试出来的，没有明确的原因。

算法本身计算量很小，主要是加法、移位和比较，八十年代的单片机就能实时运行。后来发现作者其实公开了 [对应的C实现](https://physionet.org/files/ecgkit/1.0/common/eplimited/src/qrsdet2.c) 。不过这里觉得FPGA的闲置资源还比较多，就顺便把这部分放在FPGA了（（

坦白讲，俺做的这个仅仅只是个玩具。实际发现波形饱和会让检测卡死、可能是阈值被带偏了，临时处理办法是检测到饱和就把算法模块复位。而且严谨一点，还要用MIT-BIH数据集验证算法的漏检和误检率，这一步也是没有做的。

## 6.3.与MCU通信

FPGA作为SPI从机，接收MCU的控制。

每帧通信以帧头  `0x7E` （FRAME_FLAG）起始，随后依次发送命令字节（CMD）和参数字节（PARAM），构成命令阶段。命令阶段结束后，MCU发送DUMMY字节以触发从机回传CRC8校验值。

 <p align="center">
 <img src="61.jpg" width="600" />
 </p>

命令阶段CRC8确认完毕后进入数据阶段，不同命令的行为如下：

- **WREG** ：MCU发送待写入数据，从机写入REG后回传数据阶段CRC8；
- **RREG** ：MCU发送DUMMY字节，从机返回REG当前值及其CRC8校验值；
- **RRSQ / ECGS** ：MCU通过参数字节CNT指定读取数量，从机连续返回CNT个数据单元：
  - RRSQ每单元2字节（RR间期，16位无符号整数，单位ms）；
  - ECGS每单元3字节（ECG样本，24位有符号整数）；
- **RSET** ：无数据阶段，从机立即复位所有模块至初始状态。

------

 <p align="center">
 <img src="62.jpg" width="800" />
 </p>

FPGA内置3×8 bit寄存器供MCU读写。

<table>
<tr><th>位域</th><th>名称</th><th>属性</th><th>默认值</th><th>描述</th></tr>
<tr><td colspan="5"><b>REG 0x00</b></td></tr>
<tr><td>Bit7:6</td><td>LPF[1:0]</td><td>读写</td><td><code>2</code></td><td>数字域低通滤波器截止频率选择。<br><code>0</code> — 40Hz，<code>1</code> — 100Hz，<code>2</code> — 200Hz，<code>3</code> — 保留，禁止写入</td></tr>
<tr><td>Bit5</td><td>NOTCH_BP</td><td>读写</td><td><code>0</code></td><td>数字域50Hz陷波器旁路控制。<br><code>0</code> — 使能陷波，<code>1</code> — 旁路，信号不经陷波器直接输出</td></tr>
<tr><td>Bit4</td><td>DSP_HPF_BP</td><td>读写</td><td><code>0</code></td><td>数字域0.67Hz高通滤波器旁路控制。<br><code>0</code> — 使能高通，<code>1</code> — 旁路，信号不经高通滤波器直接输出</td></tr>
<tr><td>Bit3</td><td>AFE_HPF_SEL</td><td>读写</td><td><code>0</code></td><td>模拟域高通滤波器截止频率选择。<br><code>0</code> — 1.5Hz，<code>1</code> — 0.05Hz</td></tr>
<tr><td>Bit2</td><td>AFE_OVLD</td><td>只读</td><td><code>0</code></td><td>模拟前端过载指示。<br><code>0</code> — 正常，<code>1</code> — 检测到过载，自动切换至1.5Hz快速恢复模式，持续18秒</td></tr>
<tr><td>Bit1</td><td>IIR_RINGING</td><td>只读</td><td><code>0</code></td><td>IIR滤波器振铃指示。<br><code>0</code> — 正常，<code>1</code> — 检测到振铃，FPGA自动复位数字域滤波器，此位保持约0.62秒</td></tr>
<tr><td>Bit0</td><td>RWAV_DET</td><td>只读</td><td><code>0</code></td><td>R波检测指示。<br>上升沿（<code>0</code>→<code>1</code>）对应R波到来时刻，可用于心跳节律监测</td></tr>
<tr><td colspan="5"><b>REG 0x01</b></td></tr>
<tr><td>Bit6:0</td><td>ECG_FIFO_COUNT</td><td>只读</td><td><code>0</code></td><td>ECG样本FIFO中可读取的样本数量</td></tr>
<tr><td colspan="5"><b>REG 0x02</b></td></tr>
<tr><td>Bit5:0</td><td>RR_FIFO_COUNT</td><td>只读</td><td><code>0</code></td><td>RR间期值FIFO中可读取的RR间期数量</td></tr>
</table>

------

<p align="center">
<img src="63.svg" width="2000" />
</p>

FPGA使用有限状态机控制SPI通信，具体转换关系如图，各状态功能定义如表。

<table>
<tr><th>状态</th><th>编码</th><th>含义</th></tr>
<tr><td>S_IDLE</td><td><code>0x00</code></td><td>空闲，等待帧头<code>0x7E</code></td></tr>
<tr><td>S_WAIT_CMD</td><td><code>0x01</code></td><td>已收到帧头，等待命令字节CMD</td></tr>
<tr><td>S_WAIT_PARAM</td><td><code>0x02</code></td><td>已收到CMD，等待参数字节PARAM，同时开始计算CRC</td></tr>
<tr><td>S_SEND_CMD_CRC</td><td><code>0x04</code></td><td>命令阶段完成，将CRC8装入发送寄存器并拉起tx_valid</td></tr>
<tr><td>S_WAIT_CMD_CRC</td><td><code>0x08</code></td><td>等待主机发送DUMMY字节以完成CRC传输，收到后进入数据阶段</td></tr>
<tr><td>S_PAYLOAD</td><td><code>0x10</code></td><td>数据阶段，根据CMD分支处理：WREG收数据、RREG发数据、RRSQ/ECGS读FIFO</td></tr>
<tr><td>S_SEND_PAYLOAD_CRC</td><td><code>0x20</code></td><td>数据阶段完成，发送数据阶段CRC8，然后回IDLE</td></tr>
<tr><td>S_WAIT_RRSQ_SEND_BYTE</td><td><code>0x40</code></td><td>逐字节发送一个RR间期值（2字节），发完后回S_PAYLOAD读下一个</td></tr>
<tr><td>S_WAIT_ECGS_SEND_BYTE</td><td><code>0x80</code></td><td>逐字节发送一个ECG采样值（3字节），发完后回S_PAYLOAD读下一个</td></tr>
</table>
