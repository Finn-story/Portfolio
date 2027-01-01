# Game Development Process

1. Build the `BeginScene` scene and create a simple opening animation for the game.
2. Use the `UIManager` script to manage panels inheriting from `BasePanel`, and define the panel interaction logic.
3. Complete the save system setup.
4. Solve the two-player camera view switching issue: merge the view or use split-screen based on distance.  
   [Later changed to: use a fixed single-screen view only in special cases, while mainly using two-player split-screen.]
5. Solve camera control for both two-player and single-player modes using `CinemachineFreeLook`.
6. Use `YarnSpinner` to display and write a simple story introduction.
7. Add the inventory system: press a key to bring up directional selection, equip tools, and use tools.
8. Build the map, add tool/item pickups, and improve player death, respawn, and save logic.
9. Improve in-game items implementing the `IDataPersistence` interface so they handle their own save/load logic for the save system.
10. Design and implement the three gameplay stages of `GameScene` separately.
11. Complete the game ending scene and simple ending credits.
12. Improve prompt messages and make simple UX optimizations.
13. Test and revise gameplay and the overall game flow.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial, sans-serif','fontSize':'20px','primaryTextColor':'#1F2D3D','lineColor':'#C9D2DB'}}}%%
timeline
    title Game Development Process
    Foundation : Scene & Intro
               : UI Management
               : Save System
    Camera & Co-op : View Switching
                   : Camera Control
    Content & Gameplay : Story Intro
                       : Inventory & Tools
                       : Map & Pickups
                       : Three-Stage Gameplay
    Polish & Testing : Ending Scene
                     : Prompt UX
                     : Test & Revise
```