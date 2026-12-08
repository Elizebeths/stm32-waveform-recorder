# STM32 瞬态波形记录仪（Transient Waveform Recorder）

基于 **STM32F103C8T6** 的单通道低压瞬态波形记录仪原型项目，搭配 **ESP32-S3** 作为独立可控测试脉冲信号源。平时以固定节拍连续采样，一旦电压跌破设定阈值，即保存触发点前后各 0.5 秒的完整波形，并通过串口导出至电脑端进行解析与可视化。

> 当前状态：**项目初始化阶段**（已完成目录结构、架构与验收文档梳理，尚未进入编码阶段）。

## 首版核心指标

| 项目 | 指标 |
| --- | --- |
| 采集通道 | 单通道（0 ~ VREF+，3.3 V 低压范围） |
| 采样率 | 1,000 点/秒（1 kS/s，采样间隔 1 ms） |
| 单次捕获窗口 | 1,000 点（触发前 500 点 + 从触发点起 500 点，对应 `-500 ms` ~ `+499 ms`） |
| 触发条件 | 电压跌破阈值（下降沿检测，跨 DMA 半块不漏检） |
| 标准测试信号 | ESP32-S3 输出 3.3 V 默认高电平，触发时产生 20 ms 低脉冲 |
| 上位机导出 | 串口输出 CSV，Python 脚本换算相对触发时刻并绘图分析 |

## 目录结构

```text
03.stm32-waveform-recorder/
├── README.md                                  # 项目总览与开发路线
├── .gitignore                                 # 嵌入式 / Python / macOS 忽略规则
├── docs/
│   ├── STM32 瞬态波形记录仪 - 项目规划.pdf     # 原始项目规划文档副本
│   ├── architecture.md                        # 系统架构、状态机、缓冲预算与导出格式草案
│   ├── hardware-wiring.md                     # 硬件分工、接线表与上电安全检查项
│   └── test-plan.md                           # 验收标准、测试用例与复核记录模板
├── firmware/
│   ├── stm32/                                 # STM32F103C8T6 记录仪固件（待初始化工程）
│   └── esp32s3/                               # ESP32-S3 测试信号源固件（待初始化工程）
├── host/                                      # 电脑端串口接收与 Python 绘图脚本（待开发）
└── data/
    ├── calibration/                           # 采样节拍核验数据（如 10 Hz 方波）
    ├── normal/                                # 正常单次 20 ms 低脉冲捕获样本与日志
    ├── boundary/                              # DMA 半块边界与环形缓冲回绕测试样本
    └── overload/                              # 过载/覆盖检测与恢复重捕测试样本
```

## 开发路线（按 1–2 周业余时间规划）

- [ ] **第 1–2 晚｜跑通定时采样**
  - 先读取固定电平确认 ADC 与接线，再配置定时器触发 ADC + DMA 循环模式，验证半满与全满回调交替触发。
  - 导出 10 Hz 方波，确认相邻同向边沿约隔 100 个点。
- [ ] **第 3–4 晚｜完成预触发捕获**
  - DMA 回调记录就绪半块与生产序号，主循环按顺序消费；使用 1,024 点环形缓冲维护历史样本与连续样本序号。
  - 检测到下降沿后补采 500 点，冻结记录并导出 CSV。
- [ ] **第 5–6 晚｜接入 ESP32-S3 联调单次脉冲**
  - 先以 20 ms 固定低脉冲联调，再改变脉冲发出时刻与脉宽。
  - 上位机绘图脚本检查样本数、触发位置、序号连续性，并显示估计脉宽。
- [ ] **第 7 晚起｜覆盖检测与过载测试**
  - 人为拖慢主循环处理任务（保持采样与 DMA 中断运行），验证过期半块与序号缺口检测、报错与记录作废机制。
  - 留存正常、跨块触发与过载三类实际输出，验证恢复正常后可再次捕获。

## 最终交付物清单

- STM32F103C8T6 采集固件（`firmware/stm32/`）
- ESP32-S3 脉冲发生程序（`firmware/esp32s3/`）
- Python 上位机绘图与校验脚本（`host/`）
- 硬件接线与复现说明（`docs/hardware-wiring.md`）
- 正常、边界、过载测试的原始数据与日志（`data/`）

## 开源示例与参考资料

- [野火 F103 HAL 教程 · ADC 配置与 DMA 搬运](https://doc.embedfire.com/mcu/stm32/f103/hal_general/zh/latest/doc/chapter29/chapter29.html)
- [ST 官方 F103 示例 · 定时器触发 ADC 与循环 DMA](https://github.com/STMicroelectronics/STM32CubeF1/tree/master/Projects/STM32F103RB-Nucleo/Examples_LL/ADC/ADC_SingleConversion_TriggerTimer_DMA)
- [BTTLab 单通道示波器 · 预触发与 Python 绘图参考（F207，MIT）](https://github.com/BTTLab/stm32osc1ch)
- [乐鑫 ESP32-S3 RMT 文档 · 精确定宽脉冲](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/rmt.html)
