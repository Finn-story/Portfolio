[English](README.md) | **简体中文**

# The Fixies: Fix-It Rush

> 一款双人合作 3D 解谜/动作 Demo：玩家扮演小小的 Fixies，检查故障电气设备，进入电线内部世界，控制电流、清理 Rusty ，并回到现实世界继续维护设备。
>

## 项目概述

**The Fixies: Fix-It Rush** 以双人合作为核心。核心体验从现实世界中的“发现故障”，延伸到微观电气世界中的“读电路、控电流、清锈蚀”。

## 灵感来源

本项目受动画《The Fixies》（《螺丝钉》）启发：小小的角色负责维护和修理电气设备。同时也参考了双人合作解谜/平台游戏的设计，以及把电路、电流和故障转化为可游玩空间机制的思路。**核心灵感**在于连接两个尺度：先在现实世界中观察故障设备，再进入电线内部世界，以双人协作的方式读电路、控制电流并清理 “Rusty” 敌人。

## 核心循环

外部调查 → 节点进入 → 电线内部穿越与电流控制 → 电路板战斗 → 清理 Rusty → 返回外部调查

## 三阶段玩法

1. **阶段一：外部调查与入口发现**
   - 在 3D 现实场景中移动和观察。
   - 发现损坏或漏电的电气设备。
   - 沿电线找到插座或总闸入口。
   - 通过双人协作到达更高位置，并拾取工具。

2. **阶段二：电线穿越与电流控制**
   - 在火线、零线、地线组成的三线系统中移动。
   - 使用工具、充电和电流控制到达电路板。
   - 故障会影响电流与电路连接。
   - 修复故障会改变难度，但不影响游戏推进。

3. **阶段三：电路板清理与退出**
   - 清理电路板区域内的全部 Rusty 敌人。
   - Rusty 会增加干扰和持续伤害压力。
   - 清理全部 Rusty 后返回外部世界，完成 Demo（后续设计用于补全设定）。

## 核心系统

- **PlayerToolkit 系统**：`ToolBase` 继承 `ScriptableObject`；`PlayerToolkit` 管理已装备工具与 `ChargeSystem`。工具暂时包括 `DischargeFieldTool`、`JetPackTool`、`MendingTool`、`SwapPositionTool`。可修复对象实现 `IMendable`。
- **对话与提示系统**：使用 Yarn Spinner。`DialogueManager` 控制对话进入与退出；提示复用 `UISystem` 中 `BasePanel` 的显示/隐藏逻辑。
- **最终战设计**：`BattleManager` 负责战斗生命周期、相机演出、输入锁定、入口阻挡、全局敌人配额、胜利判定与退出流程。
- **存档系统**：`IDataPersistence`、`GameSnapshotInfo`、`GameSnapshot`、`GameSaveManager`、`CheckpointSystem` 支持多存档索引、快照存储与检查点恢复。
- **相机系统**：`ScreenManager` 在 GameScene 中管理 `Aggregate` 与 `SplitScreen` 状态，最终战使用 `StageMode`，并通过 `IDataPersistence` 持久化相机信息。
- **输入系统**：使用 Unity Input System，两名玩家共享同一套 Input Actions；`DevicesManager` 检测键鼠与手柄是否同时可用，不满足时暂停并提示。

## 操作指南

| 操作 | 手柄 | 键盘 / 鼠标 |
|---|---|---|
| 移动 | 左摇杆 | WASD |
| 视角 | 右摇杆 | 鼠标 / 指针 Delta |
| 加速 | 按下左摇杆 | 左 Shift |
| 跳跃 | Button South（A / Cross） | Space |
| 交互 | Button West（X / Square） | F |
| 使用工具 | Button North（Y / Triangle） | R |
| 工具包 | Button East（B / Circle） | 鼠标中键 |
| 菜单 | Left Shoulder（LB / L1） | Escape |

## 文档索引

设计文档位于 `The Fixies_Fix-It Rush Documents/`：

- [存档系统](<The Fixies_Fix-It Rush Documents/0_GameSaveSystem.pdf>)
- [双目标相机](<The Fixies_Fix-It Rush Documents/1_DualTargetCamera.pdf>)
- [核心玩法循环与玩家体验](<The Fixies_Fix-It Rush Documents/2_Core Gameplay Loop and Player Experience.pdf>)
- [多人输入系统](<The Fixies_Fix-It Rush Documents/3_MultiPlayer InputSystem.pdf>)
- [PlayerToolkit 系统](<The Fixies_Fix-It Rush Documents/5_PlayerToolkit System.pdf>)
- [对话系统与提示](<The Fixies_Fix-It Rush Documents/6_DialogueSystem and Tips.pdf>)
- [最终战设计](<The Fixies_Fix-It Rush Documents/7_Final Battle Design.pdf>)
- **[游戏阶段与设计](<The Fixies_Fix-It Rush Documents/✨8_Game Phases and Design.pdf>)**
- [开发流程](<The Fixies_Fix-It Rush Documents/Development Process.md>)