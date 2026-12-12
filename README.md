# Chatbuddies V2

An augmented reality app that places an AI-powered 3D character in your room and lets you talk to it by voice. Built in Unity for Android and iOS in March 2024 at the University of Central Lancashire.

## What it does

- **Meet My Buddy**: the camera scans your surroundings, you tap a surface and a 3D avatar appears in the real world. Use the talk button to speak to it, and it replies out loud.
- **Main menu and About** screens with scene navigation and an FAQ dropdown.
- Up to five characters can be placed in a scene.

Conversation, speech recognition and voice replies are handled by the [Convai](https://convai.com/) SDK. Placement uses AR Foundation plane detection and raycasting.

## Project structure

| Path | Purpose |
| --- | --- |
| `Assets/Scenes/SCENES/` | `MAIN MENU`, `MEET MY BUDDY` and `ABOUT` scenes (the build order) |
| `Assets/Scenes/Scripts/` | Scene loading, quit button and FAQ dropdown scripts |
| `Assets/Convai/ConvaiAR/Scripts/` | AR character spawning and plane visualiser |
| `Assets/Avatars/` | The character's avatar model |
| `Assets/XR/`, `Assets/XRI/` | AR and XR Interaction Toolkit settings |

## Running it

1. Install **Unity 2022.3.20f1** with Android Build Support (and iOS Build Support for iPhone).
2. Clone the repo and open it in Unity Hub:
   ```bash
   git clone https://github.com/Pjekpo/Chatbuddies-V2.git
   ```
3. Add your own Convai API key: **Convai > Convai Setup** in the Unity menu bar.
4. Connect an ARCore-capable Android phone (Android 7.1 or later) or an ARKit iPhone, then **File > Build Settings > Build And Run**.

## Tech

Unity 2022.3, C#, AR Foundation 5.1 (ARCore and ARKit), XR Interaction Toolkit, Convai SDK, Universal Render Pipeline, TextMeshPro.

## Authors

Praise Ekpo and [JauntyBossTaf](https://github.com/JauntyBossTaf)
