# 📥 Installation Guide

Installing **Botania Fundamentals** is simple, but ensuring your environment is correctly set up is crucial for a smooth experience.

## Prerequisites
Before installing, ensure you have the following:
1. **Minecraft 1.20.1**
2. **Minecraft Forge** (Recommended version 47.2.0 or higher)
3. **[Botania](https://www.curseforge.com/minecraft/mc-mods/botania)** (Version 1.20.1-452 or higher)
4. **[Curios API](https://www.curseforge.com/minecraft/mc-mods/curios)** (Required by Botania)
5. **[Patchouli](https://www.curseforge.com/minecraft/mc-mods/patchouli)** (Required for the in-game Lexica Botania documentation)

## Step-by-Step Installation
1. Download the latest version of `botaniafundamentals-X.X.X.jar` from the [CurseForge Page].
2. Navigate to your Minecraft installation folder (usually `%appdata%\.minecraft`).
3. Open the `mods` folder (create one if it doesn't exist).
4. Drag and drop the downloaded `.jar` file into the `mods` folder along with Botania and its dependencies.
5. Launch Minecraft using your Forge profile.

## Playing on a Server
**Botania Fundamentals is a Server & Client side mod.** 
- It **MUST** be installed on the server to apply the mechanical changes, multipliers, and performance optimizations.
- It **MUST** be installed on the clients so players can view the updated Lexica Botania entries and avoid desyncs.

## Fabric/Quilt Users
Botania Fundamentals is natively built for **Forge**. However, we have taken strict measures to avoid using `@Shadow` mapping dependencies in our code. This means the mod has a 100% success rate when bridged via **[Sinytra Connector](https://www.curseforge.com/minecraft/mc-mods/sinytra-connector)**! If you play on Fabric, simply install Sinytra Connector and drop this mod into your folder.