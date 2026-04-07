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

    F line13@==> G["`**Arken Temple**`"
* The Arken Temple
* Ritual of the Moon]
    direction LR
    G line14@--> trial3@{ shape: hex, label: "**Trial of Fire**" }
    G linecustom4@-.-> g1("`**Millerlow Valley**`"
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

    J line21@==> K["`**Niederdorf Mansion**`"
* Niederdorf Mansion
* Asylum
* Battle of Brothers]
    direction LR
    K line22@--> trial5@{ shape: hex, label: "**Trial of the Illumentalist**" }

    direction TD
    K line23@==> L["`**Monastery of Plurality**`"
* Slumbering Evil]

    L line24@==> M["`**Old Bymyrian Ruins**`"
* Temple of the Stone
* The Black-hooded Man
* The Void
* Zero Seed]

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
click c1a callback "------------ Mod: The Journey ------------Total Ennemies HP: --"
click e1f1 callback "------------ Mod: The Journey ------------Total Ennemies HP: --"
click g1 callback "------------ Mod: The Journey ------------Total Ennemies HP: --"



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
c1a:::foobarthejourney
e1f1:::foobarthejourney
g1:::foobarthejourney
classDef foobarthejourney stroke:#4DB04D