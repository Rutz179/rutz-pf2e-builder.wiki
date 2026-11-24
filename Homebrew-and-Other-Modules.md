# Homebrew & other modules

The builder has no built-in list of options and needs no other module: every ancestry, class, feat and spell it shows comes from the compendiums and Items in your world, read the normal Foundry way. Homebrew is listed right next to the official options, with the same descriptions, filters and prerequisite checks.

## Where the options come from
- **Compendiums.** Packs named for what they hold — *feat*, *ancestry*, *heritage*, *background*, *class*, *archetype*, *deity* (and *spell* for spells) — are read automatically, whether they come from the system, a module or a world compendium. A pack with another name: GM → **Compendiums the builder reads** → tick it.
- **The world's Items tab.** Homebrew made right in the Items sidebar is read too. In the same window the GM chooses: **Read them all** (default) · **Players see only the ones they have permission for** (Limited or better) · **Don't read them**. Making or editing an item there updates open builders.
- Left out by default: companion modules' animal and eidolon packs, packs switched off in PF2e's compendium browser, and system packs a translation module replaces. Untick or tick any pack to change that.

## What works with homebrew
| Content | How the builder uses it |
|---|---|
| Ancestries, heritages | Boosts, flaws and HP as on the item; heritages listed under their ancestry (or as versatile heritages). |
| Backgrounds | Boosts, trained skills and lore. |
| Classes | HP, key attribute, feat levels, skill increase levels and class features (the class item's *Features* list) — all read from the item. |
| Feats | Listed by type, level and traits; prerequisites read from their text (✔ met · ✖ not met · **?** when the text can't be judged). |
| Choices (ChoiceSets) | Fixed lists are asked in the builder; "pick an item from the compendium" questions list the same packs PF2e uses; anything else PF2e asks when the plan is applied. |
| Spells | Listed by tradition and rank like any other spell. |
| Variant rules | Free Archetype and Gradual Ability Boosts follow PF2e's own *Variant Rules* settings. |

## Homebrew spellcasting classes
The builder counts spells per day and spells to learn from the printed classes' tables. For a class it doesn't know you can still pick a tradition and add spells — to get the counts too, give the class a table once:

**GM, in the builder:** open the **Spells** step with that class chosen → **Set up this class's spellcasting** → choose **Works like** (a printed class that casts the same way) and change what differs: tradition, prepared or spontaneous, attribute, spells per day, and how spells are learned (spellbook · repertoire · whole list; for a spellbook, how many at level 1 and per level). It's saved in the world for that class, so it works for classes in locked module packs too.

**Homebrew authors:** put the same thing in the class item, and it works in every world:
```json
"flags": {
  "rutz-pf2e-builder": {
    "casting": { "like": "sorcerer", "tradition": "primal", "attr": "wis" }
  }
}
```
Or set it with a macro on a world class: `game.items.getName("Runeweaver").setFlag("rutz-pf2e-builder", "casting", { like: "wizard" })`.

| Field | Values |
|---|---|
| `like` | a printed caster: `wizard`, `witch`, `magus`, `necromancer`, `cleric`, `druid`, `animist`, `bard`, `oracle`, `sorcerer`, `psychic`, `summoner` — the rest of the fields change only what differs |
| `tradition` | `arcane` · `divine` · `occult` · `primal` · `null` (from a subclass) |
| `mode` | `prepared` · `spontaneous` |
| `attr` | `str` · `dex` · `con` · `int` · `wis` · `cha` |
| `slots` | `full` (3 per rank) · `spont` (4 per rank) · `wave` (2 per rank) · `psychic` · `necro` · `animist` |
| `learn` | `book` · `rep` · `list` |
| `cantrips`, `first`, `per` | spellbook only: cantrips and 1st-rank spells at level 1, spells added each level (wizard: 10, 5, 2) |

The GM's setting wins over the item's flag. The printed classes can't be changed.

## Gradual Ability Boosts
With PF2e's *Gradual Ability Boosts* variant on (System Settings → Variant Rules), the level pages for 2–5, 7–10, 12–15 and 17–20 each have one boost, a different attribute each time within those four levels. The **Attributes** step shows which level boosted what. The boosts go on the sheet in the order PF2e expects, so the sheet and the builder agree at every level.

## Dual-class characters
With the free **Dual Class Items (PF2e)** module active and *Enable Dual Class* on in its settings, the builder plans a second class (the Class step gets **First class** and **Second class** tabs). The second class is added to the sheet right after the first, its class feats go in that module's own slots, and skill feats, general feats, ancestry feats and skill increases are planned at every level either class gives them. Spells follow the first class that casts, or the second one if only it does. Without the module the builder plans one class.

## Other modules
- **No dependency and no changes to PF2e.** Creating a character or applying a plan adds ordinary items to the actor with Foundry's normal item creation (as if dragged from a compendium), so modules that react to new items see nothing unusual.
- **Translation modules** (Babele-based ones included): names, descriptions and prerequisites follow the translation; the original English name is searchable too.

## Known limits
- PF2e's own "choose from the compendium" prompts only list compendium items — items in the world's Items tab don't show up in those (that's PF2e, not the builder).
- One main spellcasting entry is planned per character. Extra entries from archetypes or unusual homebrew are set up on the sheet.

Questions about a specific homebrew or module: [Issues](https://github.com/Rutz179/rutz-pf2e-builder/issues) · [Discord](https://discord.gg/bB7Ca666Bv)

Next: [Macros & API](Macros-and-API)
