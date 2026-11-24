# Spells

## Spell setup
When you choose a spellcasting class, the **Spell setup** window explains how it casts:

<img src="https://raw.githubusercontent.com/Rutz179/rutz-pf2e-builder/main/media/EN_04.png" alt="Spell setup window for an Oracle" width="650">

- **Tradition · type · attribute** — e.g. *Divine · Spontaneous · Charisma*. Classes whose tradition comes from a subclass (bloodline, patron …) take it from that choice.
- What to learn — e.g. *5 cantrips and 3 spells in your repertoire*, and **spells per day**.
- **Focus spells** and **granted spells** your class, subclass and planned feats give up to this level. Change the feats and this list changes.

**Choose spells now** opens the spell list; **Later** comes back to it from **Spells** in the left-hand list. The **Spell setup** button at the top of the Spells step opens this window again.

The three ways of casting:
| Type | What you pick |
|---|---|
| Spellbook (wizard, witch …) | A set number at level 1, then 2 spells each level; prepare from the book each day |
| Repertoire (oracle, sorcerer, bard …) | One spell of a rank each time you gain a slot of that rank |
| Whole list (cleric, druid …) | Nothing to learn — you prepare from the whole tradition each day. You can still note favourites |

**A homebrew class** the builder doesn't have a table for still lets you pick a tradition and add spells; the GM can give it spells per day and spells to learn with **Set up this class's spellcasting** in the Spells step — see [Homebrew & other modules](Homebrew-and-Other-Modules#homebrew-spellcasting-classes).

## Picking spells
<img src="https://raw.githubusercontent.com/Rutz179/rutz-pf2e-builder/main/media/EN_05.png" alt="Level 1 spells: cantrips list with Detect Magic described" width="860">

- The header counts what's chosen, e.g. **5/5 Cantrips · 0/3 Spells**.
- Switch between **Cantrips** and **Spells (≤ rank N)**.
- Tick a row (or double-click it, or **Choose**) to learn it at this level; do it again to remove it.
- **Faded rows** are spells already planned at another level.
- **Show other traditions** lists spells outside your tradition; **Include legacy** and the rarity chips filter as elsewhere.

Each level in the [level plan](Level-Plans) has its own spells to learn.

## Spells from feats, features and heritages
Many feats, heritages and class features give spells in their text, and PF2e does not add them by itself. The builder reads that text and handles it:

- **Focus spells** — class features, subclass picks and archetype feats that give focus spells put them in a focus spell entry; PF2e counts the focus points (up to 3). Classes that don't cast (champion, monk, ranger, fighter …) get theirs too.
- **"Choose one of these"** — a witch's "A hex or B hex" and other "your choice of" focus or class spells show as buttons in the Spells step and on the level page. Click the one you want; click it again to remove it.
- **Domain spells** — the domain you choose for *Domain Initiate*, *Deity's Domain* and similar feats gives its initial domain spell; the advanced domain feats give the advanced one. Where you have several domains to pick from (a deity's alternate domains, an oracle mystery's related domains), you pick. Apocryphal domains have no spells in PF2e's data and are left out.
- **Innate spells** — "you can cast … as an innate spell" feats, heritages and ancestry features go into an innate entry per tradition (e.g. *Arcane Innate Spells*), with the uses per day and rank from the text. "Choose one cantrip from the arcane list" asks you to pick it (**Add cantrip** / **Add spell**); "choose one of" lists appear as buttons. On the Spells step an *Innate spells · tradition* row shows what you'll have by that level, and a level's page shows what you gain at that level — even for classes that can't cast.
- **Choices made on the item** — where the text depends on a question you answered on the feat or ancestry feature (a kobold's draconic benefactor, the *Fey Influence* option), the builder uses your answer.

Each spell added this way remembers the item that granted it. Taking the feat or heritage off the sheet, or changing the pick, removes its spells too, and applying again never adds a spell twice. The builder reads the item's text, so very unusual homebrew wording may not be understood — add those spells by hand.

## What happens on the sheet
Creating the character, or applying the plan, sets up the spellcasting entry, the focus spell entry, focus points and the daily slots from the class table. Slots are only ever raised — a number you set by hand stays.

- **Clerics** get their divine font as a separate *Healing Font* or *Harmful Font* entry with the extra slots (4 at level 1, 5 at level 5, 6 at level 15).
- Spells granted by feats, heritages or class features you add **directly on the sheet** (a witch lesson's hex, for example) are added automatically too (GM setting *Add class spells automatically*), and go again when you take the item off. The **Sync class spells** button on the Spells step does it by hand.
- If the class entry holds spells from an archetype's list, the builder warns you (GM setting *Warn about archetype spells in the class entry*).
- The GM can add table rules for daily slots — extra class slots on every rank, and slots in an archetype's spell entry. See [GM settings](GM-Settings#spells-and-table-rules).

Next: [Level plans](Level-Plans)
