- **English** | [简体中文](README.zh-CN.md)

  # The Fixies: Fix-It Rush

  > A two-player co-op 3D puzzle/action demo about tiny Fixies who inspect faulty electrical equipment, enter the wire world, control current, clear Rusty enemies, and restore the real world.
  >

  ## Overview

  **The Fixies: Fix-It Rush** is built around two-player cooperation. The core experience moves from “finding faults” in the real world to “reading circuits, controlling current, and clearing rust” inside the microscopic electrical world.

  ## Inspiration

  The project is inspired by the animated series *The Fixies*, where tiny characters maintain and repair electrical devices. It also draws on co-op puzzle-platformer design and the idea of turning electrical circuits, current flow, and faults into playable spatial mechanics.

  The core inspiration is to connect two scales: observing faulty equipment in the real world, then entering the wire world to read circuits, control current, and clear “Rusty” enemies as a two-player team.

  ## Core Loop

  External investigation → Node entry → Wire traversal and current control → Circuit board battle → Clear Rusty → Return to external investigation

  ## Three Game Phases

  1. **External Investigation & Entry**
     - Move and observe in the 3D real-world scene.
     - Find damaged or leaking electrical equipment.
     - Follow wires to an outlet or main breaker.
     - Cooperate to reach higher positions and pick up tools.

  2. **Wire Traversal & Current Control**
     - Traverse the live wire, neutral wire, and ground wire.
     - Use tools, charging, and current control to reach the circuit board.
     - Faults affect current and circuit connections.
     - Repairing faults changes difficulty but does not block progression.

  3. **Circuit Board Clearing & Exit**
     - Clear all Rusty enemies on the circuit board.
     - Rusty enemies increase interference and damage pressure.
     - After all Rusty enemies are cleared, return to the external world and complete the Demo (Later design will be used to complete the setting).

  ## Key Systems

  - **PlayerToolkit System**: `ToolBase` inherits from `ScriptableObject`; `PlayerToolkit` manages equipped tools and `ChargeSystem`. Tools include `DischargeFieldTool`, `JetPackTool`, `MendingTool`, and `SwapPositionTool` for now. Repair targets implement `IMendable`.
  - **Dialogue & Tips**: Built with Yarn Spinner. `DialogueManager` controls dialogue entry/exit; tips use shared show/hide logic from `BasePanel` in `UISystem`.
  - **Final Battle**: `BattleManager` directs battle lifecycle, camera presentation, input locking, entrance blocking, global enemy quotas, victory conditions, and exit flow.
  - **Save System**: `IDataPersistence`, `GameSnapshotInfo`, `GameSnapshot`, `GameSaveManager`, and `CheckpointSystem` support multi-save indexing, snapshot storage, and checkpoint restore.
  - **Camera**: `ScreenManager` manages `Aggregate` and `SplitScreen` states in the GameScene, with `StageMode` for the final battle and `IDataPersistence` for camera persistence.
  - **Input**: Unity Input System with shared actions for two players; `DevicesManager` monitors keyboard/mouse and gamepad availability and pauses the game with a prompt if both are not available.

  ## Controls

  | Action     | Gamepad                     | Keyboard / Mouse      |
  | ---------- | --------------------------- | --------------------- |
  | Move       | Left Stick                  | WASD                  |
  | Look       | Right Stick                 | Mouse / Pointer Delta |
  | Accelerate | Left Stick Press            | Left Shift            |
  | Jump       | Button South (A / Cross)    | Space                 |
  | Interact   | Button West (X / Square)    | F                     |
  | Use        | Button North (Y / Triangle) | R                     |
  | Toolkit    | Button East (B / Circle)    | Middle Mouse Button   |
  | Menu       | Left Shoulder (LB / L1)     | Escape                |

  ## Documentation

  Design documents live in `The Fixies_Fix-It Rush Documents/`:

  - [Game Save System](<The Fixies_Fix-It Rush Documents/0_GameSaveSystem.pdf>)
  - [Dual Target Camera](<The Fixies_Fix-It Rush Documents/1_DualTargetCamera.pdf>)
  - [Core Gameplay Loop and Player Experience](<The Fixies_Fix-It Rush Documents/2_Core Gameplay Loop and Player Experience.pdf>)
  - [MultiPlayer Input System](<The Fixies_Fix-It Rush Documents/3_MultiPlayer InputSystem.pdf>)
  - [PlayerToolkit System](<The Fixies_Fix-It Rush Documents/5_PlayerToolkit System.pdf>)
  - [Dialogue System and Tips](<The Fixies_Fix-It Rush Documents/6_DialogueSystem and Tips.pdf>)
  - [Final Battle Design](<The Fixies_Fix-It Rush Documents/7_Final Battle Design.pdf>)
  - **[Game Phases and Design](<The Fixies_Fix-It Rush Documents/✨8_Game Phases and Design.pdf>)**
  - [Development Process](<The Fixies_Fix-It Rush Documents/Development Process.md>)
