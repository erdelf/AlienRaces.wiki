# Race Settings
```xml
<AlienRace.RaceSettings>
    <defName>myRaceSettings</defName>
</AlienRace.RaceSettings>
```

## Backstory tag insertion

if you want to add new categories to existing backstories.

```xml
<backstoryTagInsertion>
    <li>
        <backstories>
            <li>Adventurer</li>
        </backstories>
        <spawnCategories>
            <li>myCategory</li>
        </spawnCategories>
    </li>
</backstoryTagInsertion>
```

## PawnKindDef
### Preparation

To assign a race to a `PawnKindDef`, you just have to assign the race tag.

```xml
<PawnKindDef>
    <defName>ExampleAlienKind</defName>
    <label>Example Alien </label>
    <race>ExampleAlien</race>
</PawnKindDef>
```

### Injecting PawnKindDefs

The settings regarding `PawnKindDefs` go into the `pawnKindSettings` tag

```xml
<pawnKindSettings>

</pawnKindSettings>
```


To inject the races in any meaningful way outside of general factions, you use the race `thingDef` again.
First, we have slave and refugee kind settings. The chance determines how high the probability of choosing one of the `kindDefs` listed in this entry is.

```xml
    <alienslavekinds>
        <li>
            <kindDefs>
                <li>ExampleAlienKind</li>
            </kindDefs>
            <chance>10.0</chance>
        </li>
    </alienslavekinds>

    <alienrefugeekinds>
        <li>
            <kindDefs>
                <li>ExampleAlienKind</li>
            </kindDefs>
            <chance>10.0</chance>
        </li>
    </alienrefugeekinds>
```

Of course you can also insert `kindDefs` into the starting pawns of the player that get rolled at the beginning. Similar settings are used here, with the addition of a `factionDef` that determines for which kind of factiontype your pawn is.

```xml
    <startingColonists>
        <li>
            <pawnKindEntries>
                <li>
                    <kindDefs>
                        <li>ExampleAlienKind</li>
                    </kindDefs>
                    <chance>10.0</chance>
                </li>
            </pawnKindEntries>
            <factionDefs>
                <li>PlayerColony</li> 
            </factionDefs>
        </li>
    </startingColonists>
```

You can also set custom chances for wanderers joining the colony. The syntax is the same as for starting colonists.

*Note: Custom factions will get their own race as wanderers unless another race get's rolled.*

```xml
    <alienwandererkinds>
        <li>
            <pawnKindEntries>
                <li>
                    <kindDefs>
                        <li>ExampleAlienKind</li>
                    </kindDefs>
                    <chance>10.0</chance>
                </li>
            </pawnKindEntries>
            <factionDefs>
                <li>PlayerColony</li> 
            </factionDefs>
        </li>
    </alienwandererkinds>
```