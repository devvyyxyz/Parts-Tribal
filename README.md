# Parts-Tribal

Adds the 46 Tribal-stage accessories exposed by the game's Tribal Accessories
palette to the Creature Editor's Details category in a separate **Tribal**
pack tab. All accessories appear together on one page.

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
**Details** and select the **Tribal** pack tab. Confirm that all 46 accessories
appear together on its page. Attach several parts, then save and reopen the
creature to check that the parts persist.

When opening **Details**, the core Spore tab should be selected initially; the
Tribal tab should be available when selected. The parts should appear with
thumbnails and remain attached after reopening. If the tab or thumbnails are
missing, check that UPE's Palette Icons feature is enabled. If parts fail to
appear or persist, send the game logs and a screenshot of the Details palette.

## License

MIT for all original files. Spore/EA assets and game-provided thumbnails
remain © EA and are not covered by this license.

## AI Usage Disclosure

AI was used to help debug and write small parts of this codebase. You can check the commit history for more information.

All AI models were run locally through GitHub Copilot Chat in Visual Studio Code (VS Code), so no prompts or code were sent to cloud-hosted models.