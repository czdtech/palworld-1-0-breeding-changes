# Palworld 1.0 Breeding Changes & Deterministic Combo Dataset Notes

Open reference tables and verified parent-pair diffs for **Palworld 1.0** (`299` species, `44,851` deterministic breeding pair rows, PalCalc `v28` snapshot `2026-11-28`).

- **Live Interactive Calculator (Pair / Parent / Multi-Step BFS Path Finder):** [https://palbreedingtool.com/](https://palbreedingtool.com/)
- **Searchable 299-Pal 1.0 Breeding Chart:** [https://palbreedingtool.com/guides/breeding-chart/](https://palbreedingtool.com/guides/breeding-chart/)
- **Shortest 1.0 Starter Breeding Chains:** [https://palbreedingtool.com/guides/shortest-breeding-chains/](https://palbreedingtool.com/guides/shortest-breeding-chains/)
- **Formula & Override Methodology:** [https://palbreedingtool.com/methodology/](https://palbreedingtool.com/methodology/)

---

## 1. Palworld 1.0 Roster Breakdown (299 Species)

| Classification | Species Count | Rule Summary |
| :--- | :---: | :--- |
| **Multi-Pair Species** | `193` | Resolved via standard floor-rounded Breeding Power averaging `Math.floor((BP_a + BP_b + 1) / 2)` or wide override pools |
| **2-Pair Elemental / Variant Overrides** | `78` | Excluded from standard power averaging; hatch only from 1 dedicated cross-species pair + same-species self-breeding |
| **Same-Species Locks** | `26` | Sanctuary bosses (`#185–#191`), Legendaries, Raid Bosses, and dungeon crossovers that only hatch from identical parents |
| **Gender-Specific Variants** | `2` | [Katress Ignis](https://palbreedingtool.com/pals/katress-ignis/) (`Female Katress + Male Wixen`) & [Wixen Noct](https://palbreedingtool.com/pals/wixen-noct/) (`Male Katress + Female Wixen`) |

---

## 2. Retired Early-Access Recipes vs Verified 1.0 Outcomes

 CSV: [`data/retired_ea_combos_1_0.csv`](data/retired_ea_combos_1_0.csv) · Detailed breakdown: [Palworld 1.0 Breeding Changes Guide](https://palbreedingtool.com/guides/palworld-1-0-breeding-changes/)

| Legacy Parent Pair | Old Pre-1.0 Child | Verified 1.0 Child | Why It Changed in 1.0 |
| :--- | :--- | :--- | :--- |
| Penking + Bushi | Anubis | **Sibelyx** | Legacy override removed; (2070 + 1560 + 1) / 2 = 1815 matches Sibelyx (1810) |
| Chillet + Quivern | Anubis | **Hoodle** | 1.0 breeding power table updated; average resolves to Hoodle |
| Mossanda + Rayhound | Grizzbolt | **Lullu** | Sanctuary boss cross-breed retired; Grizzbolt is same-species only |
| Grizzbolt + Relaxaurus | Orserk | **Reptyro** | Sanctuary boss cross-breed retired; Orserk is same-species only |
| Kitsun + Astegon | Shadowbeak | **Relaxaurus** | Sanctuary boss cross-breed retired; Shadowbeak is same-species only |
| Vanwyrm + Anubis | Faleris | **Reptyro** | Base Faleris is same-species only (Faleris + Jormuntide -> Faleris Aqua works) |
| Petallia + Mossanda | Lyleen | **Valentail** | Base Lyleen is same-species only (Lyleen + Menasting -> Lyleen Noct works) |
| Frostallion + Anubis | Bastigor | **Eidrolon** | Bastigor is locked to Bastigor + Bastigor in 1.0 |

---

## 3. All 78 Two-Pair Override Recipes in Palworld 1.0

CSV: [`data/two_pair_variants_1_0.csv`](data/two_pair_variants_1_0.csv)

Every Pal below is filtered out of random breeding-power averaging and requires its exact cross-species recipe (or same-species self-breeding):

| Dex | Child Species | Exact Cross-Species Parent Pair | Calculator |
| :--- | :--- | :--- | :--- |
| #5 | [Fuack Ignis](https://palbreedingtool.com/pals/fuack-ignis/) | Flambelle + Fuack | [Verify](https://palbreedingtool.com/?p1=LavaGirl&p2=BluePlatypus) |
| #7 | [Celaray Lux](https://palbreedingtool.com/pals/celaray-lux/) | Univolt + Celaray | [Verify](https://palbreedingtool.com/?p1=Kirin&p2=FlyingManta) |
| #9 | [Croajiro Noct](https://palbreedingtool.com/pals/croajiro-noct/) | Croajiro + Bushi Noct | [Verify](https://palbreedingtool.com/?p1=KendoFrog&p2=Ronin_Dark) |
| #15 | [Jolthog Cryst](https://palbreedingtool.com/pals/jolthog-cryst/) | Pengullet + Jolthog | [Verify](https://palbreedingtool.com/?p1=Penguin&p2=Hedgehog) |
| #17 | [Pengullet Lux](https://palbreedingtool.com/pals/pengullet-lux/) | Sparkit + Pengullet | [Verify](https://palbreedingtool.com/?p1=ElecCat&p2=Penguin) |
| #18 | [Penking Lux](https://palbreedingtool.com/pals/penking-lux/) | Rayhound + Penking | [Verify](https://palbreedingtool.com/?p1=ThunderDog&p2=CaptainPenguin) |
| #21 | [Kingpaca Cryst](https://palbreedingtool.com/pals/kingpaca-cryst/) | Reindrix + Kingpaca | [Verify](https://palbreedingtool.com/?p1=IceDeer&p2=KingAlpaca) |
| #23 | [Tanzee Ignis](https://palbreedingtool.com/pals/tanzee-ignis/) | Flambelle + Tanzee | [Verify](https://palbreedingtool.com/?p1=LavaGirl&p2=Monkey) |
| #27 | [Mau Cryst](https://palbreedingtool.com/pals/mau-cryst/) | Mau + Pengullet | [Verify](https://palbreedingtool.com/?p1=Bastet&p2=Penguin) |
| #29 | [Foxparks Cryst](https://palbreedingtool.com/pals/foxparks-cryst/) | Foxcicle + Foxparks | [Verify](https://palbreedingtool.com/?p1=IceFox&p2=Kitsunebi) |
| #30 | [Killamari Primo](https://palbreedingtool.com/pals/killamari-primo/) | Ribbuny + Killamari | [Verify](https://palbreedingtool.com/?p1=PinkRabbit&p2=NegativeOctopus) |
| #32 | [Eikthyrdeer Terra](https://palbreedingtool.com/pals/eikthyrdeer-terra/) | Hangyu + Eikthyrdeer | [Verify](https://palbreedingtool.com/?p1=WindChimes&p2=Deer) |
| #34 | [Caprity Noct](https://palbreedingtool.com/pals/caprity-noct/) | Tarantriss + Caprity | [Verify](https://palbreedingtool.com/?p1=PurpleSpider&p2=BerryGoat) |
| #37 | [Turtacle Terra](https://palbreedingtool.com/pals/turtacle-terra/) | Digtoise + Turtacle | [Verify](https://palbreedingtool.com/?p1=DrillGame&p2=TentacleTurtle) |
| #38 | [Hangyu Cryst](https://palbreedingtool.com/pals/hangyu-cryst/) | Hangyu + Swee | [Verify](https://palbreedingtool.com/?p1=WindChimes&p2=MopBaby) |
| #39 | [Woolipop Terra](https://palbreedingtool.com/pals/woolipop-terra/) | Kikit + Woolipop | [Verify](https://palbreedingtool.com/?p1=SmallArmadillo&p2=SweetsSheep) |
| #41 | [Azurobe Cryst](https://palbreedingtool.com/pals/azurobe-cryst/) | Frostplume + Azurobe | [Verify](https://palbreedingtool.com/?p1=SnowPeafowl&p2=BlueDragon) |
| #44 | [Ribbuny Botan](https://palbreedingtool.com/pals/ribbuny-botan/) | Bristla + Ribbuny | [Verify](https://palbreedingtool.com/?p1=LittleBriarRose&p2=PinkRabbit) |
| #48 | [Gloopie Primo](https://palbreedingtool.com/pals/gloopie-primo/) | Valentail + Gloopie | [Verify](https://palbreedingtool.com/?p1=LongCat&p2=OctopusGirl) |
| #54 | [Univolt Cryst](https://palbreedingtool.com/pals/univolt-cryst/) | Frostplume + Univolt | [Verify](https://palbreedingtool.com/?p1=SnowPeafowl&p2=Kirin) |
| #55 | [Gobfin Ignis](https://palbreedingtool.com/pals/gobfin-ignis/) | Gobfin + Rooby | [Verify](https://palbreedingtool.com/?p1=SharkKid&p2=FlameBambi) |
| #56 | [Loupmoon Cryst](https://palbreedingtool.com/pals/loupmoon-cryst/) | Loupmoon + Sweepa | [Verify](https://palbreedingtool.com/?p1=Werewolf&p2=MopKing) |
| #63 | [Elphidran Aqua](https://palbreedingtool.com/pals/elphidran-aqua/) | Surfent + Elphidran | [Verify](https://palbreedingtool.com/?p1=Serpent&p2=FairyDragon) |
| #64 | [Vanwyrm Cryst](https://palbreedingtool.com/pals/vanwyrm-cryst/) | Foxcicle + Vanwyrm | [Verify](https://palbreedingtool.com/?p1=IceFox&p2=BirdDragon) |
| #72 | [Polapup Terra](https://palbreedingtool.com/pals/polapup-terra/) | Polapup + Surfent Terra | [Verify](https://palbreedingtool.com/?p1=IceSeal&p2=Serpent_Ground) |
| #73 | [Leezpunk Ignis](https://palbreedingtool.com/pals/leezpunk-ignis/) | Leezpunk + Flambelle | [Verify](https://palbreedingtool.com/?p1=LizardMan&p2=LavaGirl) |
| #74 | [Gorirat Terra](https://palbreedingtool.com/pals/gorirat-terra/) | Kikit + Gorirat | [Verify](https://palbreedingtool.com/?p1=SmallArmadillo&p2=Gorilla) |
| #75 | [Surfent Terra](https://palbreedingtool.com/pals/surfent-terra/) | Dumud + Surfent | [Verify](https://palbreedingtool.com/?p1=LazyCatfish&p2=Serpent) |
| #76 | [Robinquill Terra](https://palbreedingtool.com/pals/robinquill-terra/) | Robinquill + Fuddler | [Verify](https://palbreedingtool.com/?p1=RobinHood&p2=CuteMole) |
| #80 | [Helzephyr Lux](https://palbreedingtool.com/pals/helzephyr-lux/) | Beakon + Helzephyr | [Verify](https://palbreedingtool.com/?p1=ThunderBird&p2=HadesBird) |
| #81 | [Elgrove Cryst](https://palbreedingtool.com/pals/elgrove-cryst/) | Elgrove + Pierdon Cryst | [Verify](https://palbreedingtool.com/?p1=GrassMinotaur&p2=RockBeast_Ice) |
| #83 | [Fenglope Lux](https://palbreedingtool.com/pals/fenglope-lux/) | Azurmane + Fenglope | [Verify](https://palbreedingtool.com/?p1=BlueThunderHorse&p2=FengyunDeeper) |
| #84 | [Dinossom Lux](https://palbreedingtool.com/pals/dinossom-lux/) | Rayhound + Dinossom | [Verify](https://palbreedingtool.com/?p1=ThunderDog&p2=FlowerDinosaur) |
| #85 | [Bushi Noct](https://palbreedingtool.com/pals/bushi-noct/) | Sootseer + Bushi | [Verify](https://palbreedingtool.com/?p1=CandleGhost&p2=Ronin) |
| #87 | [Mammorest Cryst](https://palbreedingtool.com/pals/mammorest-cryst/) | Wumpo + Mammorest | [Verify](https://palbreedingtool.com/?p1=Yeti&p2=GrassMammoth) |
| #88 | [Finsider Ignis](https://palbreedingtool.com/pals/finsider-ignis/) | Finsider + Gobfin Ignis | [Verify](https://palbreedingtool.com/?p1=StuffedShark&p2=SharkKid_Fire) |
| #89 | [Petallia Ignis](https://palbreedingtool.com/pals/petallia-ignis/) | Petallia + Bushi | [Verify](https://palbreedingtool.com/?p1=FlowerDoll&p2=Ronin) |
| #91 | [Incineram Noct](https://palbreedingtool.com/pals/incineram-noct/) | Maraith + Incineram | [Verify](https://palbreedingtool.com/?p1=GhostBeast&p2=Baphomet) |
| #92 | [Dazzi Noct](https://palbreedingtool.com/pals/dazzi-noct/) | Omascul + Dazzi | [Verify](https://palbreedingtool.com/?p1=MysteryMask&p2=RaijinDaughter) |
| #93 | [Pyrin Noct](https://palbreedingtool.com/pals/pyrin-noct/) | Pyrin + Katress | [Verify](https://palbreedingtool.com/?p1=FireKirin&p2=CatMage) |
| #94 | [Relaxaurus Lux](https://palbreedingtool.com/pals/relaxaurus-lux/) | Relaxaurus + Sparkit | [Verify](https://palbreedingtool.com/?p1=LazyDragon&p2=ElecCat) |
| #96 | [Beakon Cryst](https://palbreedingtool.com/pals/beakon-cryst/) | Frostplume + Beakon | [Verify](https://palbreedingtool.com/?p1=SnowPeafowl&p2=ThunderBird) |
| #97 | [Ghangler Ignis](https://palbreedingtool.com/pals/ghangler-ignis/) | Sootseer + Ghangler | [Verify](https://palbreedingtool.com/?p1=CandleGhost&p2=GhostAnglerfish) |
| #98 | [Rayhound Cryst](https://palbreedingtool.com/pals/rayhound-cryst/) | Rayhound + Foxcicle | [Verify](https://palbreedingtool.com/?p1=ThunderDog&p2=IceFox) |
| #99 | [Menasting Terra](https://palbreedingtool.com/pals/menasting-terra/) | Knocklem + Menasting | [Verify](https://palbreedingtool.com/?p1=WingGolem&p2=DarkScorpion) |
| #100 | [Needoll Noct](https://palbreedingtool.com/pals/needoll-noct/) | Prunelia + Needoll | [Verify](https://palbreedingtool.com/?p1=BlueberryFairy&p2=CactusDoll) |
| #102 | [Mossanda Lux](https://palbreedingtool.com/pals/mossanda-lux/) | Grizzbolt + Mossanda | [Verify](https://palbreedingtool.com/?p1=ElecPanda&p2=GrassPanda) |
| #103 | [Chillet Ignis](https://palbreedingtool.com/pals/chillet-ignis/) | Chillet + Arsox | [Verify](https://palbreedingtool.com/?p1=WeaselDragon&p2=FlameBuffalo) |
| #105 | [Moldron Cryst](https://palbreedingtool.com/pals/moldron-cryst/) | Moldron + Reptyro Cryst | [Verify](https://palbreedingtool.com/?p1=VolcanoDragon&p2=VolcanicMonster_Ice) |
| #108 | [Broncherry Aqua](https://palbreedingtool.com/pals/broncherry-aqua/) | Broncherry + Fuack | [Verify](https://palbreedingtool.com/?p1=SakuraSaurus&p2=BluePlatypus) |
| #109 | [Dumud Gild](https://palbreedingtool.com/pals/dumud-gild/) | Dumud + Eikthyrdeer Terra | [Verify](https://palbreedingtool.com/?p1=LazyCatfish&p2=Deer_Ground) |
| #111 | [Kitsun Noct](https://palbreedingtool.com/pals/kitsun-noct/) | Nyafia + Kitsun | [Verify](https://palbreedingtool.com/?p1=BadCatgirl&p2=AmaterasuWolf) |
| #112 | [Blazehowl Noct](https://palbreedingtool.com/pals/blazehowl-noct/) | Blazehowl + Felbat | [Verify](https://palbreedingtool.com/?p1=Manticore&p2=CatVampire) |
| #113 | [Warsect Terra](https://palbreedingtool.com/pals/warsect-terra/) | Warsect + Digtoise | [Verify](https://palbreedingtool.com/?p1=HerculesBeetle&p2=DrillGame) |
| #116 | [Sibelyx Primo](https://palbreedingtool.com/pals/sibelyx-primo/) | Lapure + Sibelyx | [Verify](https://palbreedingtool.com/?p1=SleeveRabbit&p2=WhiteMoth) |
| #121 | [Jormuntide Ignis](https://palbreedingtool.com/pals/jormuntide-ignis/) | Jormuntide + Blazehowl | [Verify](https://palbreedingtool.com/?p1=Umihebi&p2=Manticore) |
| #122 | [Suzaku Aqua](https://palbreedingtool.com/pals/suzaku-aqua/) | Suzaku + Jormuntide | [Verify](https://palbreedingtool.com/?p1=Suzaku&p2=Umihebi) |
| #124 | [Quivern Botan](https://palbreedingtool.com/pals/quivern-botan/) | Lullu + Quivern | [Verify](https://palbreedingtool.com/?p1=LeafPrincess&p2=SkyDragon) |
| #128 | [Skutlass Ignis](https://palbreedingtool.com/pals/skutlass-ignis/) | Skutlass + Gobfin Ignis | [Verify](https://palbreedingtool.com/?p1=SwordCutlassfish&p2=SharkKid_Fire) |
| #129 | [Reptyro Cryst](https://palbreedingtool.com/pals/reptyro-cryst/) | Reptyro + Foxcicle | [Verify](https://palbreedingtool.com/?p1=VolcanicMonster&p2=IceFox) |
| #130 | [Starryon Primo](https://palbreedingtool.com/pals/starryon-primo/) | Celesdir + Starryon | [Verify](https://palbreedingtool.com/?p1=WhiteDeer&p2=NightBlueHorse) |
| #131 | [Pierdon Cryst](https://palbreedingtool.com/pals/pierdon-cryst/) | Wumpo + Pierdon | [Verify](https://palbreedingtool.com/?p1=Yeti&p2=RockBeast) |
| #132 | [Cryolinx Terra](https://palbreedingtool.com/pals/cryolinx-terra/) | Cryolinx + Dazemu | [Verify](https://palbreedingtool.com/?p1=WhiteTiger&p2=FeatherOstrich) |
| #138 | [Dualith Noct](https://palbreedingtool.com/pals/dualith-noct/) | Dualith + Sootseer | [Verify](https://palbreedingtool.com/?p1=GrassGolem&p2=CandleGhost) |
| #141 | [Prixter Lux](https://palbreedingtool.com/pals/prixter-lux/) | Prixter + Helzephyr Lux | [Verify](https://palbreedingtool.com/?p1=ScorpionMan&p2=HadesBird_Electric) |
| #142 | [Tetroise Primo](https://palbreedingtool.com/pals/tetroise-primo/) | Celesdir + Tetroise | [Verify](https://palbreedingtool.com/?p1=WhiteDeer&p2=CubeTurtle) |
| #148 | [Nitemary Botan](https://palbreedingtool.com/pals/nitemary-botan/) | Nitemary + Petallia | [Verify](https://palbreedingtool.com/?p1=GhostRabbit&p2=FlowerDoll) |
| #149 | [Smokie Cryst](https://palbreedingtool.com/pals/smokie-cryst/) | Smokie + Munchill | [Verify](https://palbreedingtool.com/?p1=BlackPuppy&p2=IceCrocodile) |
| #151 | [Whalaska Ignis](https://palbreedingtool.com/pals/whalaska-ignis/) | Whalaska + Chillet Ignis | [Verify](https://palbreedingtool.com/?p1=IceNarwhal&p2=WeaselDragon_Fire) |
| #157 | [Celesdir](https://palbreedingtool.com/pals/celesdir/) | Gildane + Eikthyrdeer Terra | [Verify](https://palbreedingtool.com/?p1=GoldenHorse&p2=Deer_Ground) |
| #157 | [Celesdir Noct](https://palbreedingtool.com/pals/celesdir-noct/) | Celesdir + Kitsun Noct | [Verify](https://palbreedingtool.com/?p1=WhiteDeer&p2=AmaterasuWolf_Dark) |
| #159 | [Knocklem Ignis](https://palbreedingtool.com/pals/knocklem-ignis/) | Knocklem + Ragnahawk | [Verify](https://palbreedingtool.com/?p1=WingGolem&p2=RedArmorBird) |
| #163 | [Snock Terra](https://palbreedingtool.com/pals/snock-lux/) | Snock + Turtacle Terra | [Verify](https://palbreedingtool.com/?p1=ElecSnail&p2=TentacleTurtle_Ground) |
| #169 | [Solmora Lux](https://palbreedingtool.com/pals/solmora-lux/) | Solmora + Slowatt | [Verify](https://palbreedingtool.com/?p1=KingSunfish&p2=ElecLizard) |
| #171 | [Eidrolon Ignis](https://palbreedingtool.com/pals/eidrolon-ignis/) | Eidrolon + Suzaku | [Verify](https://palbreedingtool.com/?p1=GhostDragon&p2=Suzaku) |
| #186 | [Lyleen Noct](https://palbreedingtool.com/pals/lyleen-noct/) | Lyleen + Menasting | [Verify](https://palbreedingtool.com/?p1=LilyQueen&p2=DarkScorpion) |
| #188 | [Faleris Aqua](https://palbreedingtool.com/pals/faleris-aqua/) | Faleris + Jormuntide | [Verify](https://palbreedingtool.com/?p1=Horus&p2=Umihebi) |
| #200 | [Frostallion Noct](https://palbreedingtool.com/pals/frostallion-noct/) | Frostallion + Helzephyr | [Verify](https://palbreedingtool.com/?p1=IceHorse&p2=HadesBird) |

---

## 4. Main-Paldex Same-Species Locked Bosses & Legendaries (`#1–#203`)

CSV: [`data/same_species_locks_1_0.csv`](data/same_species_locks_1_0.csv) · Trait preparation: [Passive Skills & Yakumo Prep Guide](https://palbreedingtool.com/guides/passive-skills-breeding/)

| Dex | Species | Required 1.0 Breeding Pair |
| :--- | :--- | :--- |
| #12 | [Gumoss](https://palbreedingtool.com/pals/gumoss-flower/) | `Gumoss + Gumoss` |
| #137 | [Blazamut Ryu](https://palbreedingtool.com/pals/blazamut-ryu/) | `Blazamut Ryu + Blazamut Ryu` |
| #144 | [Mimog](https://palbreedingtool.com/pals/mimog/) | `Mimog + Mimog` |
| #145 | [Xenovader](https://palbreedingtool.com/pals/xenovader/) | `Xenovader + Xenovader` |
| #146 | [Xenogard](https://palbreedingtool.com/pals/xenogard/) | `Xenogard + Xenogard` |
| #185 | [Grizzbolt](https://palbreedingtool.com/pals/grizzbolt/) | `Grizzbolt + Grizzbolt` |
| #186 | [Lyleen](https://palbreedingtool.com/pals/lyleen/) | `Lyleen + Lyleen` |
| #187 | [Orserk](https://palbreedingtool.com/pals/orserk/) | `Orserk + Orserk` |
| #188 | [Faleris](https://palbreedingtool.com/pals/faleris/) | `Faleris + Faleris` |
| #189 | [Shadowbeak](https://palbreedingtool.com/pals/shadowbeak/) | `Shadowbeak + Shadowbeak` |
| #190 | [Selyne](https://palbreedingtool.com/pals/selyne/) | `Selyne + Selyne` |
| #191 | [Bastigor](https://palbreedingtool.com/pals/bastigor/) | `Bastigor + Bastigor` |
| #192 | [Shaolong](https://palbreedingtool.com/pals/shaolong/) | `Shaolong + Shaolong` |
| #193 | [Silvance](https://palbreedingtool.com/pals/silvance/) | `Silvance + Silvance` |
| #194 | [Dandilord](https://palbreedingtool.com/pals/dandilord/) | `Dandilord + Dandilord` |
| #195 | [Bellanoir Libero](https://palbreedingtool.com/pals/bellanoir-libero/) | `Bellanoir Libero + Bellanoir Libero` |
| #196 | [Xenolord](https://palbreedingtool.com/pals/xenolord/) | `Xenolord + Xenolord` |
| #197 | [Hartalis](https://palbreedingtool.com/pals/hartalis/) | `Hartalis + Hartalis` |
| #198 | [Paladius](https://palbreedingtool.com/pals/paladius/) | `Paladius + Paladius` |
| #199 | [Necromus](https://palbreedingtool.com/pals/necromus/) | `Necromus + Necromus` |
| #200 | [Frostallion](https://palbreedingtool.com/pals/frostallion/) | `Frostallion + Frostallion` |
| #201 | [Neptilius](https://palbreedingtool.com/pals/neptilius/) | `Neptilius + Neptilius` |
| #202 | [Jetragon](https://palbreedingtool.com/pals/jetragon/) | `Jetragon + Jetragon` |
| #203 | [Panthalus](https://palbreedingtool.com/pals/panthalus/) | Unbreedable (`Panthalus + Panthalus -> Aegidron`) |

---

## Disclaimer

Unofficial fan-compiled reference repository; not affiliated with or endorsed by Pocketpair. No game binaries, textures, icons, or proprietary visual/audio assets are included.
