# NPC Vault

A storyteller's roster of NPCs for the Mage: The Ascension chronicle. One page, no build step.

## Files
- `index.html`: the whole tool.
- `npcs.json`: the roster. It starts with two example NPCs (Dez Mallory and Agent Imogen Hale); delete them in the page and save over this file when you're ready.

## Picking a character
The **Character** dropdown at the top left switches between NPCs, grouped by group or faction. **Filter the list** narrows it by name, kind or group.

## Keeping the roster in the repo
1. Edit NPCs in the page. Changes save in that browser automatically.
2. Press **Save to a file** to download `npcs.json`.
3. Commit `npcs.json` next to `index.html` and push.
4. On another device, open the page and press **Load the repo copy**. A browser that has never used the page loads it by itself.

Loading a file adds new NPCs and replaces any NPC with the same id by the file's version.

## Hosting
- GitHub Pages: Settings > Pages > deploy from the main branch. Pages on a private repo needs a paid GitHub plan.
- Without Pages: clone the repo and open `index.html` in a browser. "Load the repo copy" can't read files that way, so use **Load a file** and pick `npcs.json`.

## Prepared spells
Spells use the same format as the Spell Book, so a `spell-book.json` from it can be added to any mage with **Add from a Spell Book file**.
