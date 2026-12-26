# C64 Gold Box Party Editor

Edit your party without removing characters from the group. This single HTML file runs offline and saves your changes to a new Commodore 64 EasyFlash D64 disk image. Your save stays on your computer.

**[Download the editor as a ZIP](https://github.com/benkrall1973/c64-gold-box-party-editor/archive/refs/heads/main.zip)** · [View the HTML source](Gold-Box-Party-Editor.html)

## Getting started

1. Extract the ZIP and open **Gold-Box-Party-Editor.html** in your browser. No installation or server is needed.
2. In the game, save your party to **DISK**. Keep a backup of that D64.
3. Open the D64 in the editor. Check the pinned game title, filename and internal save names before editing.
4. Choose a party member. Change HP, abilities, experience, age or wealth under **Character stats**. Open **Inventory** to add gear or duplicate an item from **Party copies**.
5. Review the changes and save the edited D64. Mount the downloaded copy in the drive selected at EasyFlash startup.
6. In the game, select **Load Saved Game → DISK**. EF1, EF2 and EF3 are separate cartridge slots and will still show their own saves.

## Supported saves

| C64 EasyFlash game | Required files inside the D64 | Item records |
| --- | --- | ---: |
| Pool of Radiance | `SAVEDGAME0` and `SAVEDGAME1` on the same disk | 287 |
| Curse of the Azure Bonds | `SAVEAZURE` | 133 |
| Secret of the Silver Blades | `SAVEDBASH` | 171 |

The editor detects the game from the disk contents. It rejects mixed-game disks and incomplete Pool saves. Individual character files and cartridge images are outside its scope.

## Editing tips

- **Current HP** is what you have left. **Maximum HP** is the healing limit. Current HP cannot exceed the maximum when editing HP.
- Each character has 16 inventory slots. Unready equipped gear in the game before replacing it. New items start unreadied.
- Use **Set quantity** to apply ammunition changes. Class warnings are advisory. The game decides which items characters can equip.
- Values are decimal. Storage limits may exceed normal game rules. Keep the original disk until you have played and saved successfully.

## Verification

In Microsoft Edge, 703 one-change exports matched the expected disk bytes across the three formats. All 591 catalogue records were inserted and read back. Representative exports for all three games were loaded in VICE 3.11 to check stats and inventory.

The Silver Blades test used starter party data from the cartridge. Physical hardware, other game editions and every magical effect have not been verified.

## Project notes

This is an unofficial fan utility. It includes game-specific item data for editing saves. No game programs, cartridge images or player saves are distributed here.

For a bug report, include the game title, browser, emulator version, steps to reproduce and what you expected. Avoid posting personal save disks or cartridge files.
