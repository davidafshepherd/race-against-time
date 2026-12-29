# Race Against Time

A fast-paced racing video game in which a player strives to set the fastest lap time.

## Getting Started

To play the game, follow these steps:

1. Download the zip file from the [latest release](../../releases/latest).
2. Extract the zip file.
3. Run `Race Against Time.exe`.

Each race begins with a 3 second countdown and has no lap limit. The goal is to set the fastest lap time. A lap only counts if the player passes every checkpoint in the correct order. The game offers a single-player mode, in which the player races on their own, and an AI mode, in which the player races against 4 AI-controlled cars.

The game supports the following controls:

| Key | Description |
|---|---|
| `W` | Accelerate. |
| `S` | Reverse. |
| `A` | Steer left. |
| `D` | Steer right. |
| `Space` | Brake. |
| `Esc` | Pause or resume the race. |

This project was made with **Unity 2021.1.15f1**. The release requires **Windows**.

## Project Structure

- [Assets](Assets) contains the game's scenes, scripts and other assets:
  - [Scenes](Assets/Scenes) contains the 3 scenes:
    - [TitleScreen.unity](Assets/Scenes/TitleScreen.unity) contains the title screen.
    - [Game.unity](Assets/Scenes/Game.unity) contains the single-player mode.
    - [AIGame.unity](Assets/Scenes/AIGame.unity) contains the AI mode.
  - [Scripts](Assets/Scripts) contains the game's code:
    - [carController.cs](Assets/Scripts/carController.cs) moves, steers and brakes the player's car based on their input.
    - [AIcarController.cs](Assets/Scripts/AIcarController.cs) drives the AI cars along a path around the track.
    - [cameraController.cs](Assets/Scripts/cameraController.cs) makes the camera follow the player's car.
    - [countdownController.cs](Assets/Scripts/countdownController.cs) and [AIcountdownController.cs](Assets/Scripts/AIcountdownController.cs) handle the countdown at the start of each race.
    - [informationManager.cs](Assets/Scripts/informationManager.cs) tracks checkpoints, laps and lap times.
    - [titleScreenManager.cs](Assets/Scripts/titleScreenManager.cs) and [pauseMenuManager.cs](Assets/Scripts/pauseMenuManager.cs) handle the menus.
    - [titleScreenAudioManager.cs](Assets/Scripts/titleScreenAudioManager.cs) and [gameAudioManager.cs](Assets/Scripts/gameAudioManager.cs) handle the audio.
  - [Meshes](Assets/Meshes), [PhysicsMaterials](Assets/PhysicsMaterials), [Materials](Assets/Materials) and [Textures](Assets/Textures) define how the cars and the track look and behave.
  - [Audio](Assets/Audio) contains the music and sound effects.
- [Packages](Packages) lists the Unity packages that the game uses.
- [ProjectSettings](ProjectSettings) contains the Unity project settings.
