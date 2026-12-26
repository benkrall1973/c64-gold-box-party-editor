# C64 Gold Box Party Editor

**Give your party a second shot at that dungeon.** Heal a battered fighter, restock your archer’s quiver, or see what a Long Sword +5 can do in *Curse of the Azure Bonds*. Edit the whole party in one sitting, then pick up the adventure where you left off.

[**Download the editor (ZIP)**](https://github.com/benkrall1973/c64-gold-box-party-editor/archive/refs/heads/main.zip) · [Supported games](#supported-games) · [Quick start](#quick-start)

One HTML file runs offline in your browser. Your save stays on your computer, and the editor downloads a new D64 so you can keep the original campaign.

![The Azure Bonds editor shows a six-member party with Rowan’s current HP restored to 64 and the edited value highlighted.](docs/party-editor.png)

## What would you change before the next battle?

- **Recover from a tough fight.** Restore current HP or raise maximum HP. Adjust ability scores, experience, age and wealth for each character without removing anyone from the party.
- **Try a different loadout.** Search the game’s catalogue for enchanted weapons, armour, wands, potions and scrolls. Copy a favourite item to another party member while the original stays with its owner.
- **Manage all 16 inventory slots.** Set ammunition quantities, add magic items already identified and see warnings for cursed gear. The game still decides what each character can equip.
- **Experiment on a separate save.** Review exactly what changed, reset one slot or character, or undo everything. The game title and disk filename stay visible while you edit.

## Supported games

The editor recognises these **Commodore 64 EasyFlash** saves by the files inside your D64. You can name the disk image whatever you like.

| Game | Required files on the save disk | Catalogue entries |
| --- | --- | ---: |
| Pool of Radiance | `SAVEDGAME0` and `SAVEDGAME1` together | 287 |
| Curse of the Azure Bonds | `SAVEAZURE` | 133 |
| Secret of the Silver Blades | `SAVEDBASH` | 171 |

## Quick start

1. Save your party to **DISK** in the game. Keep a backup of the D64.
2. [Download the ZIP](https://github.com/benkrall1973/c64-gold-box-party-editor/archive/refs/heads/main.zip), extract it and open **Gold-Box-Party-Editor.html** in your browser.
3. Drop your D64 onto the editor. Check the game title and filename at the top, then select a character.
4. Make changes under **Character stats** or **Inventory**. Switch characters to edit several party members before saving.
5. Review the change list and click the game’s **Save** button. Mount the downloaded D64 in the drive you selected at EasyFlash startup.
6. Choose **Load Saved Game → DISK**.

> **Still seeing the old party?** Check that you mounted the newly downloaded D64 and selected **DISK**. The **EF1**, **EF2** and **EF3** slots load separate saves from the cartridge.

## Try your first edit

Say your fighter has **41/64 HP**. Set **Current HP** to **64** and leave **Maximum HP** alone. The roster updates to **64/64**. Save the new disk and load it in the game to see the result.

For a gear upgrade, select an empty slot under **Inventory**, search for a weapon and choose **Add item**. Ready it in the game. If you want to replace equipped gear, unready it in the game before making your disk save.

<details>
<summary><strong>Compatibility and testing</strong></summary>

The editor works with party saves on D64 images. It skips individual character files and does not write to cartridges. It rejects mixed-game disks and incomplete Pool of Radiance saves. Values are decimal, and the game’s normal limits can be lower than the editor’s storage limits.

In Microsoft Edge, 703 single-change exports matched the expected disk bytes. All 591 catalogue entries were inserted and read back. Edited saves for all three games were loaded in VICE 3.11 to check stats and equipment.

The Silver Blades test used starter party data from the cartridge. Physical hardware, other game editions and every magical effect have not been verified.

</details>

## Help improve the editor

[Report a problem or suggest a feature](https://github.com/benkrall1973/c64-gold-box-party-editor/issues). For bugs, include the game, browser, emulator version, steps you took and what happened. Please leave out personal saves and cartridge files.

This unofficial fan utility includes game-specific item data. No game programs, cartridge images or player saves are distributed here.
