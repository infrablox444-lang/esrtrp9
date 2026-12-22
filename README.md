# Stormforged (Fabric, Minecraft 1.21.11)

**Status: not yet compiled or tested in-game.**

## What's in it
- **Stormite Ore**: found from Y -48 to 48. Needs an iron pickaxe or better.
- **Stormite Ingot**: smelt or blast raw stormite.
- **Storm Blade**: 2 ingots above 1 stick. Right-click a block 5 to 40 blocks away to strike it with lightning.
- **Zapling**: a small storm pet. Tame with raw stormite. Right-click to sit or stand. Immune to lightning.
- **Storm in a Bottle** (surprise): glass bottle + ingot + gunpowder. Starts a thunderstorm.

## Build
- On a computer with JDK 25: `./gradlew build` (on Windows, `gradlew.bat build`).
- Online: put this folder's contents in a GitHub repository (include the hidden `.github` folder), open **Actions**, and download `stormforged-jar`.

The mod jar is in `build/libs/`. Use the one without `-sources` in its name.

## Install
Install Fabric Loader for 1.21.11, then put the jar and Fabric API in your `mods` folder.
