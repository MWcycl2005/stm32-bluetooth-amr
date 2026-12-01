# STM32 蓝牙导航小车

基于 NUCLEO-F446RE 的课程小组项目。从单侧电机调速出发，逐步加入传感器、无线遥测和实车导航。

| 阶段 | 内容 | 仓库进度 |
| --- | --- | --- |
| Block 2 | 单侧电机 PWM 调速、换向和编码器输入捕获 | [工程与验证](block2/README.md) |
| Block 3 | 雷达、IMU 和蓝牙遥测 | [工程与实测](block3/README.md) |
| Block 4 | RTOS 实车导航和蓝牙运行台 | 后续提交 |

这是按课程阶段整理的作品集版本。Block 2 从已有工程和实物接手。我参与了接线核对、上板调试和编码器排查，并使用 AI 协助复核代码、整理测试结果和文档。

厂商 HAL 和 CMSIS 的版权声明与许可证见 [Block 2 依赖说明](block2/README.md#第三方依赖)和 [Block 3 依赖说明](block3/README.md#dependencies)。
