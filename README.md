# Elina StateTree AI and Traversal Clips (UE5)

This folder covers the NPC AI setup for "Elina" and the short gameplay clips demonstrating her traversal and follow behavior alongside the player. The clips are uploaded separately on YouTube (Unlisted) and embedded on ArtStation rather than stitched into one long reel.

## Short Clips Included
- **Clip 1: Box Platform Mantles** — Player and Elina mantling onto box platforms.
- **Clip 2: Container Platform Mantles** — Player and Elina mantling onto taller shipping/container platforms.
- **Clip 3: Window Sill Vaults** — Player and Elina vaulting through window sill openings.
- **Clip 4: Obstacle Navigation and Follow** — Elina navigating around and over obstacles to follow the player.

## AI and StateTree Assets (Included)
- `BP_NPC_Elina.uasset`: Elina's pawn Blueprint, using the shared Mover-based locomotion base driven by AI instead of player input.
- `AI/BP_AIController_Elina.uasset`: Her AI Controller, which executes the StateTree.
- `AI/StateTree/ST_Elina.uasset`: Non-hostile behavior graph authored in Unreal's StateTree editor (idle -> aware via AI Perception -> curious/approaching -> following at a distance).
- `AI/StateTree/TasksAndConditions/STT_FollowTarget.uasset`: Blueprint task for the Follow state. Uses `AIController.MoveToActor` over NavMesh and tracks a `FamiliarityScore` on Elina that rises each time she starts following, gradually shrinking her accepted follow distance.

## Omitted Base Locomotion Assets
Stock Sandbox/Mover base assets (`SandboxCharacter_Mover.uasset` and `SandboxCharacter_Mover_ABP.uasset`) are intentionally omitted from this upload to keep the folder focused on custom AI work. Locomotion, GASP/Motion Matching visuals, and traversal transitions are shown directly in the clips.

## How the Clips Connect to the AI
Elina's StateTree does not move her directly or hardcode each obstacle. It decides her high-level state (such as following the player), and her Mover-based pawn handles the actual pathing, mantle/vault checks, and animation playback.

## Workflow Note
Built in Unreal Engine 5 with Claude via MCP assisting on Blueprint and StateTree scaffolding. Level blockouts, collision/traversal tuning, and PIE verification were handled directly in engine.

## LINKS
https://www.artstation.com/kaixellx
