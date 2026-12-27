# C64 EasyFlash Gold Box Party & Reserve Editor · v1.0.0

**Edit your heroes without taking them out of the party.** Give your magic-user a new spell, put a Long Sword +5 in your fighter’s pack, or get a reserve character ready to rejoin the adventure.

One offline editor works with **Pool of Radiance**, **Curse of the Azure Bonds** and **Secret of the Silver Blades** on Commodore 64 EasyFlash.

[**Download the editor (ZIP)**](https://github.com/benkrall1973/c64-gold-box-party-editor/archive/refs/heads/main.zip) · [Quick start](#quick-start) · [Supported saves](#supported-games)

Extract the ZIP and open **Gold-Box-Party-Editor.html** in your browser. No installation or account required. Your save stays on your computer.

> **Use an EasyFlash DISK save (.D64).** Back up your original before editing. The editor saves a new disk image. Cartridge slots EF1–EF3 are separate and unsupported.

[![Morgaine’s spellbook in Secret of the Silver Blades, with learned spells, ready copies and the party and reserve roster](docs/Gold-Box-v1-Reddit.png)](docs/Gold-Box-v1-Reddit.png)

## What’s new in v1.0.0

- **Choose what your spellcasters know and have ready.** Manage learned spells and ready copies by spell level. See how many slots you have left before heading back into battle.
- **Spot trouble at a glance.** The roster shows each hero’s class, level, status and HP. Multiclass characters show each level, and an **Edited** label helps you keep track of changes.
- **Change alignment.** Select a hero to see race and gender and choose from all nine alignments. The editor warns you when a choice conflicts with paladin or ranger requirements.
- **Know what’s in your pack.** Read the spells on a scroll and check how many charges a wand has left. Filter by item type or sort by name or type without moving anything between save slots.

## Party members and individual characters

Open a D64 containing a saved party, individual characters or both. You can edit a reserve even if all six party slots are full.

![Curse of the Azure Bonds with two active characters and four reserves marked by gold asterisks](docs/reserves.png)

| Roster name | Which character changes? | How to use the edit in game |
| --- | --- | --- |
| `CARL` | Carl in the saved party | **Load Saved Game → DISK** |
| `CARL *` | Carl’s separate reserve file, marked with a gold asterisk | **Add Character to Party** from disk with a free slot |

If both names appear, the copies are independent. Editing one leaves the other alone.

## Get ready for the next dungeon

- **Recover from a tough fight.** Adjust current and maximum HP, ability scores, experience, age and wealth.
- **Outfit your party.** Search **591 catalogue entries across three games** for weapons, armour, potions and more. Copy a favourite item to another hero without taking it from its owner.
- **Manage all 16 inventory slots.** Set ammunition quantities, add magic items already identified and watch for cursed gear warnings. The game decides what each hero can equip.
- **Check your changes before saving.** Review edits across the party, reset a slot or character, or undo everything. The game title and disk filename stay visible while you work.

## Supported games

The editor recognises these **Commodore 64 EasyFlash** saves by the files inside your D64. You can name the disk image whatever you like.

| Game | Party save files | Individual character saves | Catalogue entries |
| --- | --- | --- | ---: |
| Pool of Radiance | `SAVEDGAME0` and `SAVEDGAME1` together | Supported · e.g. `CARL` | 287 |
| Curse of the Azure Bonds | `SAVEAZURE` | Supported · e.g. `SETH` | 133 |
| Secret of the Silver Blades | `SAVEDBASH` | Supported · e.g. `GUY DE VALOIS` | 171 |

Individual filenames are examples. Keep saves from different games on separate disks.

## Quick start

1. Save your party to **DISK** in the game. Keep a backup of the D64.
2. [Download the ZIP](https://github.com/benkrall1973/c64-gold-box-party-editor/archive/refs/heads/main.zip), extract it and open **Gold-Box-Party-Editor.html** in your browser.
3. Drop your D64 onto the editor. Check the game title and filename at the top, then select a character.
4. Make changes under **Character stats**, **Inventory** or **Spells**, or choose an alignment above the tabs. Switch characters to edit several party members before saving.
5. Review the change list and click the game’s **Save** button. Mount the downloaded D64 in the drive you selected at EasyFlash startup.
6. For active characters choose **Load Saved Game → DISK**. For a reserve, use **Add Character to Party** from disk with an open slot. Loading the party does not merge reserve edits.

**Reserve HP in Curse and Silver Blades.** These games recalculate HP when a reserve joins and restore current HP to maximum. The editor shows a single target based on the existing HP bonus. Changing Constitution can change the result. To set current and maximum HP independently, save the character in the party first.

> **Still seeing the old party?** Check that you mounted the newly downloaded D64 and selected **DISK**. The **EF1**, **EF2** and **EF3** slots load separate saves from the cartridge.

## Try your first edit

Say your fighter has **41/64 HP**. Set **Current HP** to **64** and leave **Maximum HP** alone. The roster updates to **64/64**. Save the new disk and load it in the game to see the result.

For a gear upgrade, select an empty slot under **Inventory**, search for a weapon and choose **Add item**. Ready it in the game. If you want to replace equipped gear, unready it in the game before making your disk save.

<details>
<summary><strong>Compatibility and testing</strong></summary>

The editor works with EasyFlash D64 saves. It does not write to cartridges. Use sensible in-game values, as the file format can store numbers outside the game’s normal range.

For v1.0.0, Edge tests covered 948 spell checks and 216 alignment cases. Combined party and reserve edits matched the expected D64 bytes in all three games. VICE displayed the edited alignment in each game. Physical hardware and every possible gameplay combination remain unverified.

Earlier testing in Edge found that 916 single-change exports matched the expected bytes. Tests covered all 591 catalogue entries. In VICE 3.11, all three games loaded edited parties and added edited reserve characters. Physical hardware, other editions and every item effect remain unverified.

Open **docs/Handoff-Report.html** from the extracted ZIP for the earlier test breakdown and in-game screenshots.

</details>

## Help improve the editor

[Report a problem or suggest a feature](https://github.com/benkrall1973/c64-gold-box-party-editor/issues). For bugs, include the game, browser, emulator version, steps you took and what happened. Please leave out personal saves and cartridge files.

This unofficial fan utility includes game-specific item data. No game programs, cartridge images or player saves are distributed here.

## License

The editor code is licensed under the [GNU General Public License, version 3 only](LICENSE) (SPDX ID `GPL-3.0-only`). The HTML contains the complete editor source. Third-party game names, game data and screenshots remain subject to their respective owners’ rights.
