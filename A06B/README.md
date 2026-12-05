# FMCW_Antenna A06B

一副可直接接线使用的 5.00–5.50 GHz 双线极化天线由一块六层 PCB 和背面两只 SMA 组成。两层圆贴片、两条馈线和两个正交耦合槽全部印在同一块板上。铜喇叭可在以后自行加装。这里的首件基准为无喇叭的成品天线。

| 投产资料 | 用途 |
|---|---|
| [Gerber 与钻孔 ZIP](fabrication/FMCW_Antenna_A06B_Gerber.zip) | 一个料号，一份制板 ZIP |
| [一页制板图](fabrication/FMCW_Antenna_A06B_制板图.pdf) · [工艺说明](fabrication/生产说明.md) | 回签板材、压合厚度、盲孔和表面工艺 |
| [SMA 料单](fabrication/SMA_BOM.csv) · [贴装坐标](fabrication/SMA_placement.csv) | 工厂背面回流焊两只同型号 SMA |
| [KiCad 工程](kicad/FMCW_Antenna_A06B.kicad_pro) · [PCB](kicad/FMCW_Antenna_A06B.kicad_pcb) | KiCad 10，可编辑图形及本地封装库 |
| [RF 验证和原始扫频](validation/README.md) | 对照首件 VNA、方向图和 120 mm 夹具结果 |

**裸板标称 HFSS** 在 501 个频点上的最差 S11 为 -18.44 dB，最差 S22 为 -16.48 dB，最小端口隔离为 37.49 dB。综合标称和两组材料加工角，最接近 −10 dB 限值的反射为 -12.78 dB，三组中最小隔离为 37.17 dB。结果均为仿真。实物性能由焊好 SMA 的首件测量确认。

120 mm 对照夹具配 160 mm 宽隔板时，两条同极化路径的全带隔离均达到 41.26 dB，满足 +24 dBm 发射时的接收泄漏初筛。任意选择收发极化时，四条跨板路径的最小隔离为 38.20 dB，对应整数发射功率上限 +23 dBm。具体隔板高度和机架复测条件见射频报告。 [120 mm 夹具](validation/README.md)

KiCad 10.0.8 的 DRC 为零违规、零未连接。独立 CAM 回读按实际钻孔跨度连接六层铜图，确认两条 SMA 信号与两个圆贴片各自独立，八个 SMA 地脚共地，并核对了两条微带和正面开窗。用全新克隆的公开工程重新导出，11 张层图及 3 份钻孔的制造记录全部一致，两只 SMA 的坐标文件逐字节一致。 [DRC](verification/KiCad_DRC.json) · [Gerber 连通回读](verification/CAM_readback.json) · [文件校验和](SHA256SUMS.txt)

## 接线与验收

1. 厂商按 A06B 制板并装两只 Same Sky RF-SMA-SMT-ST-F-18-048 SMA 母座。板上标记为 **FMCW A06B**。对于 RF111 一发两收，TX、RX1、RX2 各用一块相同的成品天线。
2. 插接 50 Ω SMA 射频线。从辐射面俯视，以制板图坐标为准，5.25 GHz 法向主极化为 J1 沿 X、J2 沿 Y。当前 RF111 主板的每个通道各有一个射频口，单极化使用时，三副天线选择同一极化，另一口接 50 Ω 匹配负载。
3. 首件在两只 SMA 配接面用双端口 VNA 扫 5.00–5.50 GHz，保存复数 S2P。验收目标是两个端口全带均低于 −10 dB。可选喇叭的折脚接正面 1.80 mm 露铜环，安装后复测。实际机架还需测量 TX 至 RX1、RX2 的隔离。 [测量方法](fabrication/生产说明.md) · [仿真对照](validation/README.md)

## Hardware and references

Order one six-layer PCB per antenna and have the assembly house reflow both rear-facing SMA jacks. The two internal circular patches are aperture-fed. For a one-transmitter, two-receiver configuration, order three identical antenna assemblies. The copper horn is optional and can be attached to the exposed front ground ring in a later step. All published RF data on this revision describe the antenna without a horn.

The antenna architecture is inspired by Henrik Forstén’s stacked-patch and copper-horn antennas. The A06B board uses a solid dielectric stack and independently tuned printed feed networks. [Forstén’s interferometric SAR](https://hforsten.com/interferometric-synthetic-aperture-radar-drone.html) · [Polarimetric antenna description](https://hforsten.com/homemade-polarimetric-synthetic-aperture-radar-drone.html#antennas)

Released under CERN-OHL-P-2.0. [License](../LICENSE)
