# Palworld 1.0 & v1.1 Breeding Changes — Verified Build `27199143` Diffs

Clean-room numerical diffs, deterministic breeding graph notes, and SHA-256 dataset receipts comparing **Palworld v1.1 "Side by Side"** (Steam Dedicated Server `AppID 2394010`, `Depot 2394012`, `public` branch, **BuildID `27199143`**, Manifest `3983503928244234837`, updated `2026-12-15 03:00:53 UTC`) against the **Palworld v1.0.5** baseline (`BuildID 25247047`, pinned to MIT-licensed `tylercamp/palcalc` `v28` / `v1.23.1`).

* **Live ad-free calculator & v1.1 verification board**: **[https://palbreedingtool.com/](https://palbreedingtool.com/)** · **[v1.1 Build 27199143 Diff Hub](https://palbreedingtool.com/guides/palworld-1-1-side-by-side/)**
* **Release payload files**:
  * [`v1_1_build27199143_diff.json`](./v1_1_build27199143_diff.json) — Complete structured clean-room diff (Q1–Q6: roster, `DT_PalCombiUnique`, World Tree egg pool weights, `Astralym` / `Chikipi (Gold)`, `Ancient Hatchery` + 5 Cakes, passives/skills, 50 skins, 8 Tower Boss allies)
  * [`v1_1_tower_boss_unlocks.csv`](./v1_1_tower_boss_unlocks.csv) — Machine-readable CSV of all 8 Tower Boss partner Pal cross-species unlocks (`DT_PalCombiUnique` rows `260`–`267`), replaced `v1.0.5` offspring, and World Tree overworld egg weights
* **Upstream & verification provenance**:
  * **Baseline (`v1.0.5` / `PalCalc v28`)**: [`tylercamp/palcalc`](https://github.com/tylercamp/palcalc) (MIT, commit `b9ecc3536eda`, `db.json` SHA-256 `aef4fc80be21c58ad0adbb1e80221d8e34b6a6976f7b8926288610176cc2803b`)
  * **Target (`v1.1` / Build `27199143`)**: `Pal-LinuxServer.pak` (`4,556,022,688` bytes, SHA-256 `9a44f6f8147553f353591ecd398ae712541e6e8e847fc80d33b17a5e576b0c3a`), extracted via Apache-2.0 [`FabianFG/CUE4Parse`](https://github.com/FabianFG/CUE4Parse) (`163,785` mounted paths, `462` DataTables)
* **Clean-room policy**: Contains only numeric parameters, enums, internal IDs, recipe counts, and short localized names (`en` / `zh-Hans` / `ja`). Zero copyrighted `.uasset` files, texture/image paths, or game lore prose.

---

## Executive Diff Summary (`v1.0.5` Build `25247047` → `v1.1` Build `27199143`)

| System / DataTable | `v1.0.5` Baseline (`25247047`) | `v1.1` Build `27199143` | Verified Delta |
| :--- | :---: | :---: | :--- |
| **Existing 299 Pals (`DT_PalMonsterParameter`)** | 299 species | 299 unchanged | **0 stat, BP, BPP, gender, or work changes** |
| **Playable Species Roster** | `299` | **`301`** | **`+2`** (`Astralym` `#204`, `Chikipi (Gold)` `#3`) |
| **Deterministic Matrix Outcomes** | `44,851` | **`45,452`** | **`8` existing pairs changed** (`+601` new pairs) |
| **Tower Boss Cross-Breeds (`DT_PalCombiUnique`)** | `0` (`self-only`) | **`8` (`rows 260–267`)** | **All 8 (`#185–#192`) cross-breedable again** |
| **World Tree Overworld Egg Pool (`worldtree_grade_01`)** | `0` Tower Boss Pals | **`7 / 8` (`2.38%` each)** | **`Shadowbeak` (`#189`) is in `0` egg spawners** |
| **Standard Display Passives (`DT_PassiveSkill_Main`)** | `115` | **`125`** | **`+10`** (`Homeostasis` + 9 boss/ally traits) & **5 Rank `4 → 6`** |
| **Pal Surgery Table (`DT_OperatingTablePassiveSkillDataTable`)** | `54` | **`54`** | **`0` added, `0` removed, `0` price changes** |
| **Learnable Active Skills (`DT_WazaMasterLevel`)** | `320` baseline | **`+7` new translated** | 3 `Astralym` moves + 4 Tower Boss melee combos |
| **Pal Dressing Facility Skins (`DT_SkinDataTable`)** | `29` (`27` + `2` Zoe) | **`50`** | **`+21` new** (`17` Pal skins + `4` duo Tower Boss skins) |

---

## 1. All 8 Tower Boss Cross-Species Unlocks (`DT_PalCombiUnique` Rows `260–267`)

In `v1.1` Build `27199143`, `DT_PalMonsterParameter.IgnoreCombi` remains `True` for all 8 Tower Boss partner Pals (`#185`–`#192`), so they still never appear from random Breeding Power averaging. Instead, **`DT_PalCombiUnique` rows `260`–`267` add dedicated cross-species fixed recipes** alongside their existing same-species locks—changing **exact `8 / 44,851` baseline pairs** while leaving the other `44,843` pairs identical:

| `DT_PalCombiUnique` Row | Parent A (`BP`) | Parent B (`BP`) | Formula Avg BP | Replaced `v1.0.5` Child | **New `v1.1` Child (`#Dex` / `BP`)** | World Tree Egg Pool (`432.6` total wt) |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: |
| `260` | `Beakon` (`1690`) | `Mossanda` (`2060`) | `1875` | `Valentail` (`1900`) | **`Grizzbolt`** (`#185` / `1020`) | `10.0` (`2.31%`) + Boss `0.3` (`0.07%`) = **`2.38%`** |
| `261` | `Petallia` (`1720`) | `Lullu` (`1990`) | `1855` | `Azurobe` (`1830`) | **`Lyleen`** (`#186` / `240`) | `10.0` (`2.31%`) + Boss `0.3` (`0.07%`) = **`2.38%`** |
| `262` | `Ragnahawk` (`1050`) | `Frostplume` (`860`) | `955` | `Venusa` (`970`) | **`Faleris`** (`#188` / `500`) | `10.0` (`2.31%`) + Boss `0.3` (`0.07%`) = **`2.38%`** |
| `263` | `Quivern` (`1210`) | `Azurmane` (`420`) | `815` | `Lapure` (`810`) | **`Orserk`** (`#187` / `120`) | `10.0` (`2.31%`) + Boss `0.3` (`0.07%`) = **`2.38%`** |
| `264` | `Maraith` (`1710`) | `Silvegis` (`560`) | `1135` | `Omascul` (`1140`) | **`Shadowbeak`** (`#189` / `550`) | **`0` (`0.00%` — absent from all egg pools!)** |
| `265` | `Wistella` (`1180`) | `Splatterina` (`780`) | `980` | `Sootseer` (`980`) | **`Selyne`** (`#190` / `360`) | `10.0` (`2.31%`) + Boss `0.3` (`0.07%`) = **`2.38%`** |
| `266` | `Lapure` (`810`) | `Cryolinx` (`1040`) | `925` | `Loomen` (`890`) | **`Bastigor`** (`#191` / `50`) | `10.0` (`2.31%`) + Boss `0.3` (`0.07%`) = **`2.38%`** |
| `267` | `Ophydia` (`230`) | `Eidrolon` (`300`) | `265` | `Knocklem` (`260`) | **`Shaolong`** (`#192` / `40`) | `10.0` (`2.31%`) + Boss `0.3` (`0.07%`) = **`2.38%`** |

> **Key Datamine Caveat (`Shadowbeak` Trap)**: Out of 14 regional egg spawner blueprints, only `bp_palmapobjectspawner_palegg_worldtree_grade_01` (`84` entries, total weight `432.6`) spawns Tower Boss partner Pals—and it only includes **7 of the 8** (`2.38%` combined normal + Alpha each, plus `LilyQueen_Dark` and `Horus_Water`). **`BlackGriffon` (`Shadowbeak`) is not present in ANY overworld Pal Egg spawner**; players must use `Maraith + Silvegis` (Row `264`), same-species `Shadowbeak + Shadowbeak` (Row `33`), or wild Lv. 50–80 captures (`sanctuary_3_dessert_060` / `worldtree_9_55_19`).

### Updated v1.1 Rule Buckets (`301` Species · `45,452` Deterministic Outcomes)

| Rule Bucket | `v1.0.5` Count | **`v1.1` Count** | Exact Rule |
| :--- | :---: | :---: | :--- |
| **Standard formula (`standard`)** | `183` | **`183`** | `Math.floor((BP_A + BP_B + 1) / 2)` (`.5` rounds upward; tie-broken by `CombiDuplicatePriority`) |
| **Override-sourced (`unique`)** | `88` | **`96`** | `89` two-pair / cross-breed overrides (81 existing + 8 Tower Boss unlocks) + `7` Terraria crossover rules |
| **Same-species only (`self-only`)** | `24` | **`16`** | `#185–#192` moved out into `unique`; Legendaries, Raid Bosses, `Mimog`, `Xenovader`, `Xenogard`, `Silvance`, `Dandilord`, etc. remain |
| **Gender-specific (`gender`)** | `2` | **`2`** | `Katress (♀) + Wixen (♂) → Katress Ignis`; `Katress (♂) + Wixen (♀) → Wixen Noct` |
| **Unbreedable / Wild-only (`unbreedable`)** | `2` | **`4`** | `Panthalus`, `Gumoss (Flower)`, plus **`Astralym` (`WorldTreeDragon`)** and **`Chikipi (Gold)` (`ChickenPal_Gold`)** |

---

## 2. New Playable Species: `Astralym` (`#204`) & `Chikipi (Gold)` (`#3`)

### `Astralym` (`WorldTreeDragon` / `BOSS_WorldTreeDragon_otomo`)
* **Catalog vs. Hatched Split**: `WorldTreeDragon` (`ZukanIndex 204`, `None/None`, `Rarity 10`, `XL`, `BP 10`, `BPP 1000`, `IgnoreCombi=True`, `WorkSuitability` all `0`) is the Palpedia definition; eggs and quest rewards spawn **`BOSS_WorldTreeDragon_otomo`** (`IsBoss=True`, guaranteed Rank 5 passive **`Homeostasis`**).
* **`Homeostasis` (`WorldTreeDragon`) Effects**: `AutoHPRegeneRate` (`ToSelf`: `1000.0`), `RideDamageInvalid_ForTrainer` (`ToTrainer`), and `WorldTreeDecayImmunity` (`ToSelfAndTrainer`).
* **Breeding Farm Behavior**: `DT_PalCombiUnique` contains **zero** recipes producing `WorldTreeDragon`. Pairing two `Astralym` (`BP 10`) falls back to the standard formula (`floor((10 + 10 + 1)/2) = 10`), matching the closest `rankCandidate` **`Aegidron`** (`DomeArmorDragon`, `BP 30`) rather than hatching another `Astralym`.
* **Repeatable Acquisition (`Sub_BossRejoin_WorldTreeDragon`)**: After initial completion of `Sub_BossCapture_WorldTreeDragon`, players can repeat `Sub_BossRejoin_WorldTreeDragon` by turning in **`100 × Paloxite Ingot`** (`WorldTreeIngot`, Lv. 74: `1 Soralite + 2 Paloxite + 1 World Tree Holy Water`) for `PalEgg_WorldTreeDragon_01` (`Astralym Egg`).
* **8 Learnable Moves (`DT_WazaMasterLevel`, `IgnoreRandomInherit=True` on unique/Psycho Gravity)**: `Earthgrazer` (Lv.1, Pwr `400`, `5s`), `Cascade Shower` (Lv.7, Pwr `500`, `5s`), `Hyper Blazar` (Lv.15, Pwr `700`, `20s`), `Dragon Meteor` (Lv.22, `600/30s`), `Rocky Impact` (Lv.30, `600/30s`), `Holy Burst` (Lv.40, `700/30s`), `Meteorain` (Lv.50, `700/30s`), `Psycho Gravity` (Lv.70, `700/30s`).

### `Chikipi (Gold)` (`ChickenPal_Gold`)
* **Stats & Role**: `ZukanIndex 3`, `Normal`, `Rarity 1`, `XS`, `BP 3080` (`BPP 308000`), `IgnoreCombi=True`, `Farming Lv. 1`, `Price 24,987,508`.
* **Drop & Mutation Source**: `100%` drop `Golden Egg` (`Egg_Gold`, sell value **`10,000,000g`**) + `Chikipi Poultry`. Not directly breedable via `DT_PalCombiUnique`; enters breeding via **`BP_PalGameSetting.Combi_SpecialMutationExtraCandidates`** (`Weight: 5`, alongside `Combi_SpecialMutationRate = 0.6` and `Radiant Mutated Egg` tiers `PalEgg_SpecialMutationPal_01..05`). Self-pairing resolves via `BP 3080` to regular `Chikipi`.

---

## 3. `Ancient Hatchery`, `Radiant Mutated Egg` & All 5 Breeding Cakes

### `Ancient Hatchery` (`MultiElectricHatchingPalEggWithBreed`)
* **Unlock**: **Lv. 76** (`IsBossTech=True`, `8` Tech Points)
* **Build Materials**: `100 × Paloxite Ingot` (`WorldTreeIngot`), `50 × AI Core` (`AIcore`), `30 × Ancient Civilization Parts` (`PalCrystal_Ex`), `20 × Ancient Civilization Core` (`AncientParts2`)
* **Parameters**: `RequiredBuildWork = 1,000,000`, `Electric` (`1,200` consumption), **`BreedRequiredRealTime = 10.0s`** (accepts all 5 Cakes `Cake..Cake05`), **`AutoWorkAmountBySec = 1,200.0`** (vs. `1.0` basic / `1.5` Electric / `2.0` Large-Scale Electric).
* **Mutation Parameters (`BP_PalGameSetting` & `SnowBoss`)**: `Combi_SpecialMutationRate = 0.6`; Victor's `DNA Modification` (`SnowBoss`) adds `LabResearchSpeed +30.0%` and `MutationRate +2.0` (`ToBuildObject`).

### Complete 5-Cake Recipe & Effect Table (`DT_ItemRecipeDataTable` + `DA_BreedingItemEffectData`)

| Item ID | Name | Tech Lv | `WorkAmount` | Exact Ingredients | `DA_BreedingItemEffectData` Verified Effect |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `Cake` | **Cake** | Lv. 17 | `200,000` | `5 Flour`, `8 Red Berries`, `7 Milk`, `8 Egg`, `2 Honey` | Base breeding consumable (no bonus) |
| `Cake02` | **Mushroom Cake** | Lv. 30 | `200,000` | `5 Flour`, `5 Mushroom`, `3 Cavern Mushroom`, `8 Egg`, `2 Honey` | `TalentBonusMin = 1`, `TalentBonusMax = 5` (+1 to +5 IV), `BreedCount = 1` |
| `Cake03` | **Vegetable Cake** | Lv. 47 | `300,000` | `8 Flour`, `8 Tomato`, `7 Lettuce`, `8 Egg`, `4 Honey` | **`BreedCount = 2`** (yields 2 eggs per cake) |
| `Cake04` | **Extravagant Vegetable Cake** | Lv. 60 | `500,000` | `12 Flour`, `8 Cotton Candy`, `10 Potato`, `6 Onion`, `8 Carrot` | `TalentBonusMin = 1..5`, **`MutationRateBonusPercent = 2.0`**, `BreedCount = 1` |
| `Cake05` | **Special Cake** | Lv. 74 | `600,000` | `20 Flour`, `8 Caramel Cotton Candy`, `15 Milk`, `15 Egg`, `2 Mammorest Meat` | **`bInheritAllActiveSkills = true`**, **`PassiveInheritCountOverride = 4`** |

---

## 4. Passives, Surgery Table & Tower Boss Allies (`v1.1` Diff)

* **Pal Surgery Table (`DT_OperatingTablePassiveSkillDataTable`)**: **`54 → 54` (`0` changes)** — still `19` Direct Gold (`13×10k + 6×50k`), `14` Permanent Implants (`+50k`), and `21` Consumable Chips (`14` Rank 4 + `7` Rank 5 at `0g`). All `10` new v1.1 traits remain unsupported by Surgery (`71` non-surgery traits total out of `125`).
* **5 Existing Passives Rank `4 → 6`**: `Babysitter` (`MutationPal_Babysitter`), `Heavily Armored` (`MutationPal_ExplosionResist`), `Idiosyncratic` (`MutationPal_Mutant`), `Immortality` (`MutationPal_Immortal`), and `Sky Strider` (`RideJumpCount_Increase2`).
* **10 New Standard Display Passives (`SortDisplayable`, non-`GYM_`)**: `Homeostasis` (`WorldTreeDragon`, Rank 5), `Gimme That!` (`GrassBoss` / Zoe), `Defender's Verdict` (`ForestBoss` / Lily), `Flameheart` (`ElectricBoss` / Axel), `Above the Law` (`DesertBoss` / Marcus), `DNA Modification` (`SnowBoss` / Victor), `Moonflower Blade` (`SakurajimaBoss` / Saya), `Conviction` (`SnowTigerBeastman_otomo`), `Tenacity` (`VikingBoss` / Bjorn), and `Still Waters` (`SorajimaBoss` / Auri).
* **8 Recruitable Tower Boss Allies (`DT_PalHumanParameter`)**: All 8 have `Handiwork Lv. 3` plus signature Lv. 3 work (`Zoe`: **Kindling Lv. 3**; `Lily`: Planting Lv. 3; `Marcus`: Medicine Lv. 3 + Transport Lv. 1; `Axel`: Gathering Lv. 3; `Victor`: Cooling Lv. 3; `Saya`: Watering Lv. 3; `Bjorn`: Transport Lv. 3; and v1.1 newcomer **`Auri` (`SorajimaBoss`)**: **Mining Lv. 3**).

---

## 5. Historical Reference: 8 Early Access Combos That Changed in Palworld 1.0

For players returning from Early Access (`v0.x`), those 8 famous spreadsheet traps also reflect `1.0` Breeding Power recalibration (rows 1–2) and retired `1.0` overrides (rows 3–8, note that #185–#191 later received *different* cross-species unlocks in `v1.1` rows `260–266`):

| Pre-1.0 Parent A | Pre-1.0 Parent B | Pre-1.0 Child | `1.0` & `v1.1` Child | Underlying Cause |
| :--- | :--- | :--- | :--- | :--- |
| Penking (`2070`) | Bushi (`1560`) | Anubis | **Sibelyx** (`1810`) | Standard BP recalibrated in 1.0: `floor((2070 + 1560 + 1) / 2) = 1815` |
| Chillet (`2330`) | Quivern (`1210`) | Anubis | **Hoodle** (`1770`) | Standard BP recalibrated in 1.0: `floor((2330 + 1210 + 1) / 2) = 1770` |
| Mossanda | Rayhound | Grizzbolt | **Lullu** | EA override retired (`v1.1` Grizzbolt uses **`Beakon + Mossanda`**) |
| Petallia | Mossanda | Lyleen | **Valentail** | EA override retired (`v1.1` Lyleen uses **`Petallia + Lullu`**) |
| Grizzbolt | Relaxaurus | Orserk | **Reptyro** | EA override retired (`v1.1` Orserk uses **`Quivern + Azurmane`**) |
| Vanwyrm | Anubis | Faleris | **Reptyro** | EA override retired (`v1.1` Faleris uses **`Ragnahawk + Frostplume`**) |
| Kitsun | Astegon | Shadowbeak | **Relaxaurus** | EA override retired (`v1.1` Shadowbeak uses **`Maraith + Silvegis`**) |
| Frostallion | Anubis | Bastigor | **Eidrolon** | EA override retired (`v1.1` Bastigor uses **`Lapure + Cryolinx`**) |

---

## Interactive Tools & Verification Links

* [Palworld v1.1 Breeding Pair, Parent, Path Finder & Transfer Chain Calculator](https://palbreedingtool.com/)
* [Palworld v1.1 "Side by Side" Build 27199143 Datamine & Verification Board](https://palbreedingtool.com/guides/palworld-1-1-side-by-side/)
* [Pal Surgery Table (54 Passives) & Pal Reverser Cost Calculator](https://palbreedingtool.com/guides/pal-surgery-table/)
* [Best Base Pals & 12 Work Suitabilities Lv 1–8 Finder](https://palbreedingtool.com/guides/best-base-pals/)
* [Breeding Speed & Ancient Hatchery Base Calculator](https://palbreedingtool.com/guides/breeding-speed-base/)
* [5 Breeding Cakes Bulk Ingredients & Radiant Mutation Odds Calculator](https://palbreedingtool.com/guides/breeding-cakes-mutations/)
* [Searchable 301-Pal v1.1 Breeding Chart](https://palbreedingtool.com/guides/breeding-chart/)

## License

Data tables, diffs, and documentation in this repository are released under the **MIT License**. Upstream baseline references [`tylercamp/palcalc`](https://github.com/tylercamp/palcalc) (MIT) and [`FabianFG/CUE4Parse`](https://github.com/FabianFG/CUE4Parse) (Apache-2.0). Unofficial community project; not affiliated with Pocketpair, Inc.
