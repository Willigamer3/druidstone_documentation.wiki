Here is a timeline of the missions throughout the game; the further down you go, the closer you get to the end of the game, following the main storyline. You can also hover your mouse over the sites/missions to reveal a tooltip containing various details about the levels. The timeline also includes mods that follow the game’s storyline (thus excluding any mods that do not require you to complete specific ingame missions)\
*You can also use the buttons on the sides to scroll, zoom and move through the timeline*
### Legend:
```mermaid
  flowchart TD
    typo1["`**Main/Story Site**`"
* Mission Name]
style typo1 stroke:#fff,stroke-width:3px
typo2["`**Optional/Secondary Site**`"
* Mission Name]
typo3@{ shape: hex, label: "**Trial/Puzzle Site**" }
typo4("`**Mod Site**`"
* Mission Name)
typo5@{ shape: trap-b, label: "**Mod Trial/Puzzle Site**" }
typo4:::foobartypo
typo5:::foobartypo
classDef foobartypo stroke:#3A97DE
```
***
### Timeline:
```mermaid
  flowchart TD
    A["`**Dawnstone Meadow**`"
* Trufflecap Heaven
* The Oak Shield's Demand]
    direction LR
    A line1@--> a1["`**Stormhold Keep**`"
* The Beacon Fires of Stormhold]

    direction TD
    A line2@==> B["`**Emnia Wood**`"
* The Pyriform Egg]

    B line3@==> C["`**Phirian Wetlands**`"
* The Graves of Brothers Grim]
    direction LR
    C line4@--> trial1@{ shape: hex, label: "**Trial of the Cryon Blocks**" }
    C line5@--> c1["`**The Placid Glade**`"
* The Shido in Trouble]
    c1 linecustom1@-.-> c1a("`**Azure Coastal Cave**`"
* The Sparkling Shards)

    direction TD
    C line6@==> D["`**Bummur Cave**`"
* The Prisoner]
    direction LR
    D line7@--> d1["`**Oakfield Grove**`"
* The Young Usurper]
    d1 line8@--> d1a["`**Smoketop Crag**`"
* Deathtrap Dungeon
* Tick Tock]
    d1 linecustom2@-.-> trialcustom1@{ shape: trap-b, label: "**Trial of the Mythical Gates**" }

    direction TD
    D line9@==> E["`**Trial'goth Mines**`"
* The Back Door
* The Dark Ritual]
    direction LR
    E line10@--> trial2@{ shape: hex, label: "**Trial of the Statuary**" }
    E line11@--> e1["`**Thorn Lake**`"
* Captives]

    E line12@==> F["`**The Glistening Cove**`"
* Seldanna Flowers]
    e1 & F linecustom3@-.-> e1f1("`**Shatterwood Soak**`"
* The Prodigy)
    F linecustom4@-.-> trialcustom2@{ shape: trap-b, label: "**Trial of the Rolling Stone**" }

    F line13@==> G["`**Arken Temple**`"
* The Arken Temple
* Ritual of the Moon]
    direction LR
    G line14@--> trial3@{ shape: hex, label: "**Trial of Fire**" }
    G linecustom5@-.-> g1("`**Millerlow Valley**`"
* Prohibited Notes)

    direction TD
    G line15@==> H["`**Ishargo Highlands**`"
* Icy Death] line16@ === I["`**The Fortress**`"
* Captured
* The Escape]
    direction LR
    I line17@--> trial4@{ shape: hex, label: "**Trial of Lightning**" }
    I line18@--> i1["`**Village of Jaharka**`"
* The Necromancer]
    i1 line19@--> i1a["`**Crescentwood Cemetery**`"
* The Tomb of the Fungus King]

    direction TD
    I line20@==> J["`**Sanctuary**`"
* Battle of the Sanctuary]
    direction LR
    J linecustom8@-.-> j1("`**Pilgrim's Path**`"
* Ancient Corridor)

    direction TD
    J line21@==> K["`**Niederdorf Mansion**`"
* Niederdorf Mansion
* Asylum
* Battle of Brothers]
    direction LR
    K line22@--> trial5@{ shape: hex, label: "**Trial of the Illumentalist**" }
    i1a & K linecustom6@-.-> k1("`**Outpost**`"
* Confession) linecustom7@ === k1a("`**Cult’s Bastion**`"
* The Crimson Gate
* Mad Eye's Revenge
* Way Out
* The Rebirth)

    direction TD
    K line23@==> L["`**Monastery of Plurality**`"
* Slumbering Evil]

    L line24@==> M["`**Old Bymyrian Ruins**`"
* Temple of the Stone
* The Black-hooded Man
* The Void
* Zero Seed]

    direction LR
    j1 linecustom9@-.-> corruptaby1("`**Infected Valley**`"
* The Abandoned Camp)
corruptaby1 linecustom10@-.-> corruptaby2("`**Cave of Nameless**`"
* Lost Treasures
* Devotion to Darkness)
corruptaby1 linecustom11@-.-> corruptaby3("`**Bog of Brudersay**`"
* The Ancient Relic)
corruptaby1 linecustom12@-.-> corruptaby4("`**Ruinstone**`"
* The Ritual of the Stone)
corruptaby1 linecustom13@-.-> corruptaby5("`**Ikraetheion**`"
* The Silent Courtyard
* The Forgotten Walls
* The Altas)
corruptaby2 linecustom14@-.-> corruptaby6("`**Restmeadow Manor**`"
* Gloomy Questions
* Illusions Deprived
* The Height of Failure
* The Misunderstood Purpose
* Call me Fear !)
corruptaby6 linecustom15@-.-> corruptaby2 
corruptaby1 linecustom16@-.-> trialcustom3@{ shape: trap-b, label: "**Trial of Floors**" }
    direction TD


line1@{ curve: stepAfter }
line2@{ curve: stepAfter }
line3@{ curve: stepAfter }
line4@{ curve: stepAfter }
line5@{ curve: stepAfter }
line6@{ curve: stepAfter }
line7@{ curve: stepAfter }
line8@{ curve: stepBefore }
line9@{ curve: stepAfter }
line10@{ curve: stepAfter }
line11@{ curve: stepBefore }
line12@{ curve: stepBefore }
line13@{ curve: stepAfter }
line14@{ curve: stepBefore }
line15@{ curve: stepAfter }
line16@{ curve: stepBefore }
line17@{ curve: stepAfter }
line18@{ curve: stepBefore }
line19@{ curve: stepAfter }
line20@{ curve: stepBefore }
line21@{ curve: stepAfter }
line22@{ curve: stepBefore }
line23@{ curve: stepBefore }
line24@{ curve: stepAfter }

linecustom1@{ curve: stepAfter }
linecustom2@{ curve: stepBefore }
linecustom3@{ curve: stepAfter }
linecustom4@{ curve: stepAfter }
linecustom5@{ curve: stepAfter }
linecustom6@{ curve: stepBefore }
linecustom7@{ curve: stepAfter }
linecustom8@{ curve: stepAfter }
linecustom9@{ curve: stepAfter }
linecustom10@{ curve: stepAfter }
linecustom11@{ curve: stepAfter }
linecustom12@{ curve: stepAfter }
linecustom13@{ curve: stepAfter }
linecustom14@{ curve: stepAfter }
linecustom15@{ curve: stepAfter }
linecustom16@{ curve: stepAfter }


click A callback "#2 Total Ennemies HP: 57 (75 with crysts hps)"
click a1 callback "Total Ennemies HP: 74 (90 with extra spawns)"
click B callback "Total Ennemies HP: 76 (86 with wasp nest)"
click C callback "Total Ennemies HP: 76"
click c1 callback "Total Ennemies HP: 83"
click D callback "Total Ennemies HP: 143"
click d1 callback "Total Ennemies HP: 69"
click d1a callback "#1 Total Ennemies HP: 109 ----------#2 Total Ennemies HP: 96"
click E callback "#1 Total Ennemies HP: 126 ----------#2 Total Ennemies HP: 111"
click e1 callback "Total Ennemies HP: 151"
click F callback "Total Ennemies HP: 142"
click G callback "#1 Total Ennemies HP: 159 ----------#2 Total Ennemies HP: 58 (98 with darkness orbs)"
click H callback "Total Ennemies HP: 118 (123 with ice shards)"
click I callback "#1 Total Ennemies HP: 79 ------------#2 Total Ennemies HP: 150 (165 with darkness orb)"
click i1 callback "Total Ennemies HP: 30 (well it's infinies one, but you know it's more a puzzle fight than real total hps ennemies standing so...)"
click i1a callback "Total Ennemies HP: 263 (293 with void haunt boss)"
click J callback "Total Ennemies HP: 124"
click K callback "Total Ennemies HP: 30 (Battle Brothers)"
click L callback "Total Ennemies HP: 149"
click M callback "#1 Total Ennemies HP: 249 ------------#2 Total Ennemies HP: 217 ------------#3 Total Ennemies HP: 200 ------------#4 Total Ennemies HP: ~200 (Consider this as a large NOT accurate average AT ALL; I have included the number of times the final boss recovers hps + her summoning + larves/infector/stalker they respawns, but depending the rng/game battle, you can have way much less total hps or way much more)"

click trialcustom1 callback "------------ Mod: The Journey ------------"
click trialcustom2 callback "------------ Mod: The Journey ------------"
click c1a callback "------------ Mod: The Journey ------------Total Ennemies HP: --"
click e1f1 callback "------------ Mod: The Journey ------------Total Ennemies HP: --"
click g1 callback "------------ Mod: The Journey ------------Total Ennemies HP: --"
click k1 callback "---------- Mod: Whispers Flame ---------Total Ennemies HP: --"
click k1a callback "---------- Mod: Whispers Flame ---------Total Ennemies HP: --"
click j1 callback "---------- Mod: Corrupt Abyss ----------Total Ennemies HP: --"
click corruptaby1 callback "---------- Mod: Corrupt Abyss ----------Total Ennemies HP: --"
click corruptaby2 callback "---------- Mod: Corrupt Abyss ----------Total Ennemies HP: --"
click corruptaby3 callback "---------- Mod: Corrupt Abyss ----------Total Ennemies HP: --"
click corruptaby4 callback "---------- Mod: Corrupt Abyss ----------Total Ennemies HP: --"
click corruptaby5 callback "---------- Mod: Corrupt Abyss ----------Total Ennemies HP: --"
click corruptaby6 callback "---------- Mod: Corrupt Abyss ----------Total Ennemies HP: --"


style A stroke:#fff,stroke-width:3px
style B stroke:#fff,stroke-width:3px
style C stroke:#fff,stroke-width:3px
style D stroke:#fff,stroke-width:3px
style E stroke:#fff,stroke-width:3px
style F stroke:#fff,stroke-width:3px
style G stroke:#fff,stroke-width:3px
style H stroke:#fff,stroke-width:3px
style I stroke:#fff,stroke-width:3px
style J stroke:#fff,stroke-width:3px
style K stroke:#fff,stroke-width:3px
style L stroke:#fff,stroke-width:3px
style M stroke:#fff,stroke-width:3px

trialcustom1:::foobarthejourney
trialcustom2:::foobarthejourney
c1a:::foobarthejourney
e1f1:::foobarthejourney
g1:::foobarthejourney
classDef foobarthejourney stroke:#4DB04D
k1:::foobarwhispersflame
k1a:::foobarwhispersflame
classDef foobarwhispersflame stroke:#E30000
j1:::foobarcorruptabyss
corruptaby1:::foobarcorruptabyss
corruptaby2:::foobarcorruptabyss
corruptaby3:::foobarcorruptabyss
corruptaby4:::foobarcorruptabyss
corruptaby5:::foobarcorruptabyss
corruptaby6:::foobarcorruptabyss
trialcustom3:::foobarcorruptabyss
classDef foobarcorruptabyss stroke:#DF00E3
```
<img width="20" height="20" alt="power_gem" src="https://github.com/user-attachments/assets/2154ddff-1ac9-49f9-9e56-bab4a724ec5f" />