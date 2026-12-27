# C64 EasyFlash Gold Box Party & Reserve Editor · v1.0.0

**Give your party a second shot at that dungeon.** Heal a battered fighter, restock your archer’s quiver, or see what a Long Sword +5 can do in *Curse of the Azure Bonds*. Edit characters while they’re still in your party, or open separately saved characters on the same D64.

[**Download the editor (ZIP)**](https://github.com/benkrall1973/c64-gold-box-party-editor/archive/refs/heads/main.zip) · [Supported games](#supported-games) · [Quick start](#quick-start)

One HTML file runs offline in your browser. Your save stays on your computer, and the editor downloads a new D64 so you can keep the original campaign.

![Curse of the Azure Bonds with two active characters and four reserves marked by gold asterisks](docs/reserves.png)

**Which copy am I editing?** A gold asterisk (\*) marks a reserve file. Unmarked names belong to the saved party. If you see the same name twice, each copy has its own stats and inventory. Editing one leaves the other alone.

> **Back up your D64 before editing.** Keep the original until you have loaded and checked the edited copy in the game.

## What would you change before the next battle?

- **Prepare your spellcasters.** Review learned spells and manage ready copies by spell level in the Spells tab.
- **See who’s in the party.** Check class, level, status and HP in the roster. Select a character to see race and gender or change alignment. Paladin and ranger warnings are advisory. Edited characters are marked.
- **Find the right gear.** Filter by item type, sort by name or type, read scroll spell names and check remaining wand charges. Sorting leaves disk slots in place.
- **Recover from a tough fight.** Restore current HP or raise maximum HP. Adjust ability scores, experience, age and wealth for each character without removing anyone from the party.
- **Try a different loadout.** Search the game’s catalogue for enchanted weapons, armour, wands, potions and scrolls. Copy a favourite item to another party member while the original stays with its owner.
- **Manage all 16 inventory slots.** Set ammunition quantities, add magic items already identified and see warnings for cursed gear. The game still decides what each character can equip.
- **Experiment on a separate save.** Review exactly what changed, reset one slot or character, or undo everything. The game title and disk filename stay visible while you edit.

## Supported games

The editor recognises these **Commodore 64 EasyFlash** saves by the files inside your D64. You can name the disk image whatever you like.

| Game | Party save files | Individual character saves | Catalogue entries |
| --- | --- | --- | ---: |
| Pool of Radiance | `SAVEDGAME0` and `SAVEDGAME1` together | Supported · e.g. `CARL` | 287 |
| Curse of the Azure Bonds | `SAVEAZURE` | Supported · e.g. `SETH` | 133 |
| Secret of the Silver Blades | `SAVEDBASH` | Supported · e.g. `GUY DE VALOIS` | 171 |

**Open the D64 containing your individual saves.** The names above are examples. Each separately saved character appears in the roster with a gold asterisk (\*). The disk can contain a party, individual characters or both. You don’t need to add characters back to the party to edit them. Keep different games on separate disks.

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
