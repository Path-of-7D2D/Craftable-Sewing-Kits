# Craftable Sewing Kits

Craftable Sewing Kits is a small 7 Days To Die V3.0 XML modlet that adds a balanced workbench recipe for Sewing Kits.

The recipe is intended as bad-luck protection when looting refuses to provide Sewing Kits, while still preserving armor and medical progression pressure.

## Features

- Adds a craftable Sewing Kit recipe.
- Requires a workbench.
- Unlocks at Armor crafting level 20.
- Produces one Sewing Kit per craft.
- Uses cloth, polymers, leather, duct tape, and forged iron so it cannot be spammed from cloth alone.
- XML-only modlet. No DLL required.

## Recipe

```text
Sewing Kit
- 25x Cloth Fragment
- 5x Scrap Polymers
- 4x Leather
- 1x Duct Tape
- 1x Forged Iron
```

## Requirements

- 7 Days To Die V3.0.
- A workbench in-game for crafting.

Easy Anti-Cheat can stay enabled because this is an XML-only mod.

## Installation

1. Download the latest `CraftableSewingKits-*.zip` from the [GitHub Releases](https://github.com/Path-of-7D2D/Craftable-Sewing-Kits/releases) page.
2. Extract the release zip.
3. Copy the `1A-CraftableSewingKits` folder into your `Mods` folder:

```text
7 Days To Die/Mods/1A-CraftableSewingKits/
```

The folder is installed correctly when this file exists:

```text
7 Days To Die/Mods/1A-CraftableSewingKits/ModInfo.xml
```

## Multiplayer

Install the mod on the server and every connecting client so recipe lists and unlock display stay consistent.

## Compatibility

This mod appends one recipe to `recipes.xml` and appends one unlock effect to the `craftingArmor` crafting skill in `progression.xml`.

It may conflict with another mod that removes or heavily rewrites the Armor crafting skill.

## Nexus Media

Nexus-ready artwork is included under `media/nexus/`:

- `craftable-sewing-kits-header.jpg`
- `craftable-sewing-kits-thumbnail.jpg`

