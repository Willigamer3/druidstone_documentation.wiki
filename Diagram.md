```mermaid
  flowchart TD
    A["`**Dawnstone Meadow**`"
* Trufflecap Heaven
* The Oak Shield's Demand]
    direction LR
    A line2@--> a1["`**Stormhold Keep**`"
* The Beacon Fires of Stormhold]

    direction TD
    A line1@==> B["`**Emnia Wood**`"
* The Pyriform Egg]

    B line3@==> C["`**Phirian Wetlands**`"
* The Graves of Brothers Grim]
    direction LR
    C line5@--> trial1@{ shape: hex, label: "**Trial of the Cryon Blocks**" }
    C line6@--> c1["`**The Placid Glade**`"
* The Shido in Trouble]
    c1 line7@-.-> c1a("`**Azure Coastal Cave**`"
* The Sparkling Shards)

    direction TD
    C line4@==> D["`**Bummur Cave**`"
* The Prisoner]
    direction LR
    D line9@--> d1["`**Oakfield Grove**`"
* The Young Usurper]
    d1 line10@--> d1a["`**Smoketop Crag**`"
* Deathtrap Dungeon
* Tick Tock]
    d1 line11@-.-> trialcustom1@{ shape: hex, label: "**Trial of the Mythical Gates**" }

    direction TD
    D line8@==> E["`**Trial'goth Mines**`"
* The Back Door
* The Dark Ritual]
    direction LR
    E line13@--> trial2@{ shape: hex, label: "**Trial of the Statuary**" }
    E line14@--> e1["`**Thorn Lake**`"
* Captives]

    E line12@==> F["`**The Glistening Cove**`"
* Seldanna Flowers]

    F line15@==> G["`**Arken Temple**`"
* The Arken Temple
* Ritual of the Moon]
    direction LR
    G line18@--> trial3@{ shape: hex, label: "**Trial of Fire**" }

    direction TD
    G line16@==> H["`**Ishargo Highlands**`"
* Icy Death] line17@=== I["`**The Fortress**`"
* Captured
* The Escape]
    direction LR
    I line20@--> trial4@{ shape: hex, label: "**Trial of Lightning**" }
    I line21@--> i1["`**Village of Jaharka**`"
* The Necromancer]
    i1 line22@--> i1a["`**Crescentwood Cemetery**`"
* The Tomb of the Fungus King]

    direction TD
    I line19@==> J["`**Sanctuary**`"
* Battle of the Sanctuary]

    J line23@==> K["`**Niederdorf Mansion**`"
* Niederdorf Mansion
* Asylum
* Battle of Brothers]
    direction LR
    K line25@--> trial5@{ shape: hex, label: "**Trial of the Illumentalist**" }

    direction TD
    K line24@==> L["`**Monastery of Plurality**`"
* Slumbering Evil]

    L line26@==> M["`**Old Bymyrian Ruins**`"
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
line8@{ curve: stepAfter }
line9@{ curve: stepAfter }
line10@{ curve: stepAfter }
line11@{ curve: stepAfter }
line12@{ curve: stepAfter }
line13@{ curve: stepAfter }
line14@{ curve: stepAfter }
line15@{ curve: stepAfter }
line16@{ curve: stepAfter }
line17@{ curve: stepAfter }
line18@{ curve: stepAfter }
line19@{ curve: stepAfter }
line20@{ curve: stepAfter }
line21@{ curve: stepAfter }
line22@{ curve: stepAfter }
line23@{ curve: stepAfter }
line24@{ curve: stepAfter }
line25@{ curve: stepAfter }
line26@{ curve: stepAfter }

click A callback "Tooltip for a callback"
```