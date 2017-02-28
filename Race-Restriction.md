#Race Restriction

All of the tags on this page, go in the tag `raceRestriction`

```xml
        <raceRestriction>

        </raceRestriction>
```

## Research

Race restricted research is something quite useful.  
You can easily define projects that can only be done by your race.  
Optionally you could even define certain apparel that the pawn has to wear to be able to research.

Additionally, the defined and every derived node will not be visible on the research screen until the conditions are met.

```xml
            <researchList>
                <li>
                    <projects>
                        <li>ChargedShot</li>
                    </projects>
                    <apparelList>
                       <li>Apparel_TestJacker</li>
                    </apparelList>
                </li>
            </researchList>
```

## Apparel, Weapons and Recipes

The restriction for apparel, weapons and recipes is pretty much the same.
You can define the lists with apparels, weapons and recipes only your race can use.

```xml
            <apparelList>
                <li>Apparel_TestArmor</li>
            </apparelList>

            <weaponList>
                <li>Weapon_Test</li>
            </weaponList>

            <recipeList>
                <li>TestRecipe</li>
            </recipeList>
```

Optionally, you can also restrict your race to only use race restricted apparel, weapons or recipes.
This will disable use of every thing not on this list.

```xml
            <onlyUseRaceRestrictedApparel>true</onlyUseRaceRestrictedApparel>
            <onlyUseRaceRestrictedWeapons>true</onlyUseRaceRestrictedWeapons>
            <onlyDoRaceRestrictedRecipes>true</onlyDoRaceRestrictedRecipes>
```

##Buildings
The definition of restricted buildings is the same as for apparel, weapons and recipes.

```xml
            <buildingList>
                <li>Workbench_Example</li>
            </buildingList>
            <onlyBuildRaceRestrictedBuildings>true</onlyBuildRaceRestrictedBuildings>
```

While the definition is the same, the effect isn't.  
The restricted buildings won't appear in the architect list when the specified race isn't in your faction and only your race will be able to construct it.

##Plants

```xml
            <plantList>
                <li>TestPlant</li>
            </plantList>
            <onlyDoRaceRestrictedPlants>true</onlyDoRaceRestrictedPlants>
```
Only your race will be able to grow and harvest this plant.

Another possibility is to let concepts trigger when the player get's a pawn of your race.

```xml
            <conceptList>
                <li>TestConcept</li>
            </conceptList>
```

You can also race restrict work givers specifically for your race.

```xml
            <workGiverList>
                <li>TestWorkGiver</li>
            </workGiverList>
```

## Result race restriction

```xml
<raceRestriction>
    <apparelList>
        <li>Apparel_TestArmor</li>
    </apparelList>
    <onlyUseRaceRestrictedApparel>true</onlyUseRaceRestrictedApparel>

    <weaponList>
        <li>Weapon_Test</li>
    </weaponList>
    <onlyUseRaceRestrictedWeapons>true</onlyUseRaceRestrictedWeapons>

    <buildingList>
        <li>Workbench_Example</li>
    </buildingList>
    <onlyBuildRaceRestrictedBuildings>true</onlyBuildRaceRestrictedBuildings>

    <recipeList>
        <li>TestRecipe</li>
    </recipeList>
    <onlyDoRaceRestrictedRecipes>true</onlyDoRaceRestrictedRecipes>

    <plantList>
        <li>TestPlant</li>
    </plantList>
    <onlyDoRaceRestrictedPlants>true</onlyDoRaceRestrictedPlants>

    <conceptList>
        <li>TestConcept</li>
    </conceptList>

    <workGiverList>
        <li>TestWorkGiver</li>
    </workGiverList>

    <researchList>
        <li>
            <projects>
                <li>ChargedShot</li>
            </projects>
            <apparelList>
                <li>Apparel_TestJacker</li>
            </apparelList>
        </li>
    </researchList>
</raceRestriction>
```