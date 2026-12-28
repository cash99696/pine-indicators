# Pine 指标 — 真理系统与 HA 极值大底雷达

两套 TradingView Pine Script v6 指标，为加密与美股永续合约的价格行为交易而作。维护者：cash99696。
[English](README.md) · 中文 · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

## 1. 真理系统 V5.1（`truth-system-v5.1.pine`）

主图叠加指标，融合三套框架：

- **Brooks 价格行为** — H/L 计数（H1/H2、L1/L2）、信号棒、2BR 两棒反转、ii 压缩、陷阱（Trap）形态
- **SMC** — 带力量门槛的订单块（实体 ≥ 0.45 ATR、振幅 ≥ 0.8 ATR、收盘位于振幅 70% 以上）、扫荡 + MSS 结构破坏、挤压（Squeeze）识别
- **VSA 量价** — 基于 RVOL 的 K 线变色（阈值 1.8）

其他：EMA 25/120/200（默认开）与 MA 25/120/200（默认关），每条线可独立开关；★A+ 形态分级；防高潮保护——价格偏离 EMA25 超过 1.8 ATR 时标记禁追。

推荐配置：关掉 H1/DB 弱标签，只留强信号（Trap / 2BR / MSS / OB）。

## 2. HA 极值大底雷达 v1.4（`ha-extreme-radar-v1.4.pine`）

副图极值振荡器，用来找跌透的位置：

- 极值分 = RSI14（40%）+ Stochastic（30%）+ Williams %R 21（30%）
- −35 深超卖预警，−40「黄金坑」，+40 过热
- 右侧确认：Heikin-Ashi 翻转、Pinbar、陷阱识别
- EMA100/200 贴线过滤

各周期建议阈值（周期翻倍约放宽 2 点）：
1H −43 · 2H −42 · 4H −40 · 日线 −36 · 周线 −32。过热端不必对称，2H 用 +43 更准。

## 使用方法

1. 打开 TradingView → Pine 编辑器
2. 把任一 `.pine` 文件的全部内容粘贴进去
3. 点「添加到图表」

搭配思路：雷达管**位置**（跌得够不够），真理系统管**扳机**（有没有带量的强信号棒）。弱阳/弱阴线不算反转——等。

## 免责声明

仅供研究与学习，不构成投资建议。指标不预测未来，请自行管理风险。

## 许可证

MIT
