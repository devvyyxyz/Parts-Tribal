# Parts-Tribal

Adds the 46 Tribal-stage accessories exposed by the game's Tribal Accessories
palette to the Creature Editor's Details category in a separate **Tribal**
pack tab. The accessories are grouped into Chest, Details, Hats, Masks,
Shoulders, and Symbols pages.

The mod references the Tribal accessory rigblocks supplied by Spore: Galactic
Adventures. It includes their game-provided thumbnails in the Creature Editor's
`CreaturePartIcons~` group so they display in the palette.

## Requirements

- Spore with Galactic Adventures
- Universal Property Enhancer (UPE), with its
  [**Palette Icons** feature](https://zarklord.github.io/UniversalPropertyEnhancer/legacy-palette-icons.html)
  enabled

## Build

Open this project in SporeModder FX and choose **File > Pack mod**. The package
name is `Parts-Tribal.package`; the project config writes it to
`C:\users\steamuser\Downloads`.

## Test

Launch Spore and choose **Create > Creature**. In the Creature Editor, open
**Details**, select the **Tribal** pack tab, and browse its six pages. Attach
several parts, then save and reopen the creature to check that the parts
persist.

The parts should appear with thumbnails and remain attached after reopening.
If the tab or thumbnails are missing, check that UPE's Palette Icons feature is
enabled. If parts fail to appear or persist, send the game logs and a screenshot
of the Tribal pages.
