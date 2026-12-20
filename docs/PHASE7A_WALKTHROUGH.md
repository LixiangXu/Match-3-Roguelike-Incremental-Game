# Phase 7a walkthrough: Divine Weapons

Expedition materials now have a use. The hub has a new **Forge** tab where you craft **Divine Weapons** from them. A Divine Weapon adds no damage. Each one **counters boss abilities**: a little at tier 1 and completely at tier 5. You carry **2** into runs and expeditions, so before a hard region you pick the two that answer its boss.

Phase 7 has three parts:
- **7a (this one):** crafting, upgrading, the 10 counters and the loadout.
- **7b:** risky enchanting and the Hall of Weapons.
- **7c:** Spirit puzzles and evolution.

## 1. The ten weapons

| Weapon | Counters | Tier 1 → tier 5 | Made from |
|---|---|---|---|
| Withering Halberd | Heal, Regenerate | heals −30% → no healing | Gear Core + Frost Shard |
| Sunfire Brazier | Freeze | 30% fewer ice tiles → no ice (tier 3+: ice needs 1 hit less) | Ember Gem + Gear Core |
| Rainbell | Burn (and Inferno) | 30% fewer fires → no fire (tier 3+: fire grows every other move) | Pearl + Frost Shard |
| Dawn Mirror | Revive | comes back with 30% less HP → no revive | Pearl + Thunder Feather |
| Starpiercer | Colossus, Armour | vs those bosses, 10% of hits crit ×2 → 30% crit ×3, and crits go through armour | Thunder Feather + Gear Core |
| Key of Hours | Lock, Colour Lock | 30% fewer chains and a 30% shorter Colour Lock → none | Jade Sap + Pearl |
| Lantern of Truth | Fog | 30% less fog → none | Ember Gem + Jade Sap |
| Jade Censer | Ooze | slime spreads to 30% fewer tiles → none | Ember Gem + Thunder Feather |
| Shattering Bell | Reflect | reflected waves heal 30% less → they hurt it instead | Gear Core + Thunder Feather |
| Prism Fang | Ward | off-colour hits do 15% through a ward → 60% | Frost Shard + Pearl |

Tiers 1–5 counter **30%, 45%, 60%, 80% and 100%**. Each weapon is made from **another region's** materials than the boss it beats. The Sunfire Brazier needs volcano Ember Gems and beats the glacier's Frost Wyrm, so farming one region opens the way to another.

**Costs:** tier 1 (the craft) is 20 of the main material and 10 of the second. Then 40/15, 70/25, 110/40 and 160/60. A full weapon costs 400 + 150. These are first guesses for the balance pass.

**Where materials come from:**
- Expeditions, as in Phase 6c.
- **Beating a boss in your own run** drops 6 of its region's material, shown on the win panel. The three run-only bosses drop one too: the Stone Golem drops Frost Shards, the Shadow Mage Thunder Feathers, and the Mountain Titan Gear Cores.

Petrify, Quake, Bomb Spawn, Drain, Shield, Weakness Shift and Charge have no weapon. You answer those with board play, as the design's "two counters, never a hard gate" rule says.

## 2. How the code fits together

```
DivineWeaponData (.tres)          what a weapon is: id, counter, materials, tier texts
Armory                            the list of all 10 (like a module-level registry)
MetaState.weapons / loadout       what you own (id → tier) and carry (2 ids); saved
MetaState.perks().counters        the loadout, turned into a Counters object for a run
Counters                          answers the boss rules' questions
LevelSession / BossState          ask Counters; never name a weapon
```

The key idea is **Counters**, `core/weapons/counters.gd`. Boss code never checks "does the player own a Sunfire Brazier?". It asks a question instead:

```gdscript
# BossState, when the boss casts Freeze:
cells.append_array(_countered(event, &"freeze", free_cells(model, ability.amount), counters))
var hits := maxi(1, ability.strength - counters.ice_hits_off())

# LevelSession, when the boss would revive:
var back := roundi(level.enemy_max_hp * revive_percent / 100.0 * counters.revive_factor())
```

With no weapons, every answer means "no change" (`heal_factor()` is 1.0 and `trim()` keeps every cell), so the old rules run as before. In Python terms, Counters is a strategy object handed to the rules. A new weapon needs only a `.tres` file, plus one new method here if its counter is new.

**How the counters reach a floor.** `MetaProgression.perks_for_run()` already built a `Perks` object for every run. Phase 7a adds `perks.counters`, and `RunState.make_session()` copies it onto each floor's `LevelSession`. Runs, the simulator, expeditions and offline catch-up all create runs through `Perks`, so weapons work in every one of them without touching each caller.

**Crits are dice.** The Starpiercer rolls a `RandomNumberGenerator` that `make_session()` seeds per floor (from the run seed and depth), so a run replays the same way. Rewind saves and restores the dice, and the Rainbell's every-other-move rhythm, in `BossState.snapshot()`.

## 3. The Forge tab in the Inspector's terms

`scenes/hub/forge_panel.gd` (class **ForgePanel**) is a VBoxContainer inside a ScrollContainer named **Forge** under the hub's TabContainer. Open `scenes/hub/hub.tscn` and look under `Margin/VBox/Tabs`. A TabContainer makes one tab per child and takes each tab's title from the child's **name**, which is why the node is called "Forge".

Like the Expeditions tab, it builds its cards in code in `refresh()`, and rebuilds them whenever `EventBus.meta_changed` fires. Each card shows:
- the icon and tier stars;
- what it counters, and the bosses that use those abilities (worked out from `run_config.tres` and the regions' Elites);
- what it does now and what the next tier does;
- the cost, with how much of each material you have;
- **Craft** / **Upgrade** and **Carry** / **Put down** buttons.

**Carry** is greyed out when both slots are full. The weapon icons are SVGs drawn by `tools/art/make_weapon_icons.py`.

The **Expeditions** tab now lists, on each region card, the weapons that help against its boss and Elite, with ✓ on the ones you carry.

## 4. In a fight

- **Badges:** carried weapons that answer the current boss sit as small badges along the bottom of its avatar. Hover one for its tier and effect. Passives stay along the top.
- **Pop-ups:** when a weapon steps in, a gold pop-up names it ("Sunfire Brazier: -2 tiles", "Withering Halberd: -12 HP", "CRIT ×3!", "Pierced +25", "No revive!", "Mirror broken!"), its badge punches, and a soft chime plays.
- **Blocked:** if a weapon blocks an ability completely, the boss's own pop-up says so ("Freeze blocked").

## 5. Test Mode

| Switch | Example | What it does |
|---|---|---|
| `weapons=` | `weapons=brazier:3,key` | Own these weapons at these tiers (default 5) and carry the first two. Any part of the id works. `weapons=all` owns all ten at tier 5. |
| `materials=` | `materials=500` | Set every region material to this amount (to try the Forge) |

Try a Frost Wyrm fight with the Brazier and the Key:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- boss=wyrm weapons=brazier:3,key:2 auto=script delay=0.6
```

Or open the Forge with materials to spend:

```bash
/Applications/Godot.app/Contents/MacOS/Godot --path . -- hub=1 tab=forge materials=300
```

`tests/test_weapons.gd` (158 checks) covers:
- the weapon data;
- every counter inside the real boss rules;
- crafting, upgrading and the loadout;
- saving, and older saves without weapons;
- boss drops.

## 6. Not yet

- **Enchanting** and the **Hall of Weapons** come in 7b.
- **AI rule words** about weapons ("IF carrying a counter for fire") are left for later.
- **One loadout:** expeditions use the same 2 weapons as your runs. The design's per-region saved loadouts can come with 7b.
- **Numbers:** tier strengths, costs and drop amounts are placeholders for the balance pass.
