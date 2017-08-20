# Race Restriction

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

            <traitList>
                <li>Industriousness</li>
            </traitList>            

            <foodList>
                <li>SimpleMealAlienVariant</li>
            </foodList>            
```

Optionally, you can also restrict your race to only use race restricted apparel, weapons or recipes.
This will disable use of every thing not on this list.

```xml
            <onlyUseRaceRestrictedApparel>true</onlyUseRaceRestrictedApparel>
            <onlyUseRaceRestrictedWeapons>true</onlyUseRaceRestrictedWeapons>
            <onlyDoRaceRestrictedRecipes>true</onlyDoRaceRestrictedRecipes>
            <onlyGetRaceRestrictedTraits>true</onlyGetRaceRestrictedTraits>
            <onlyEatRaceRestrictedFood>true</onlyEatRaceRestrictedFood>
```

## Buildings
The definition of restricted buildings is the same as for apparel, weapons and recipes.

```xml
            <buildingList>
                <li>Workbench_Example</li>
            </buildingList>
            <onlyBuildRaceRestrictedBuildings>true</onlyBuildRaceRestrictedBuildings>
```

While the definition is the same, the effect isn't.  
The restricted buildings won't appear in the architect list when the specified race isn't in your faction and only your race will be able to construct it.

## Plants

```xml
            <plantList>
                <li>TestPlant</li>
            </plantList>
            <onlyDoRaceRestrictedPlants>true</onlyDoRaceRestrictedPlants>
```
Only your race will be able to grow and harvest this plant.

Another possibility is to let concepts trigger when the player gets a pawn of your race.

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

## Whitelisting

Since you might want to restrict your race to only restricted things, but not restrict vanilla things, you can also whitelist apparel, weapons, recipes, buildings and plants. That means your race can use them without restricting it to them

```xml
            <whiteApparelList>
                <li>Apparel_TestArmor2</li>
            </whiteApparelList>

            <whiteWeaponList>
                <li>Weapon_Test2</li>
            </whiteWeaponList>

            <whiteRecipeList>
                <li>TestRecipe2</li>
            </whiteRecipeList>

            <whitePlantList>
                <li>TestPlant2</li>
            </whitePlantList>

            <whiteBuildingList>
                <li>Workbench_Example2</li>
            </whiteBuildingList>

            <whiteFoodList>
                <li>MealVariant</li>
            </whiteFoodList>

            <whiteTraitList>
                <li>Workbench_Example2</li>
            </whiteTraitList>
```


## Result race restriction

```xml
<raceRestriction>
    <apparelList>
        <li>Apparel_TestArmor</li>
    </apparelList>
    <onlyUseRaceRestrictedApparel>true</onlyUseRaceRestrictedApparel>

    <whiteApparelList>
     <li>Apparel_TestArmor2</li>
    </whiteApparelList>

    <weaponList>
        <li>Weapon_Test</li>
    </weaponList>
    <onlyUseRaceRestrictedWeapons>true</onlyUseRaceRestrictedWeapons>

    <whiteWeaponList>
        <li>Weapon_Test2</li>
    </whiteWeaponList>

    <buildingList>
        <li>Workbench_Example</li>
    </buildingList>
    <onlyBuildRaceRestrictedBuildings>true</onlyBuildRaceRestrictedBuildings>

    <whiteBuildingList>
        <li>Workbench_Example2</li>
    </whiteBuildingList>

    <recipeList>
        <li>TestRecipe</li>
    </recipeList>
    <onlyDoRaceRestrictedRecipes>true</onlyDoRaceRestrictedRecipes>

    <whiteRecipeList>
        <li>TestRecipe2</li>
    </whiteRecipeList>

    <plantList>
        <li>TestPlant</li>
    </plantList>
    <onlyDoRaceRestrictedPlants>true</onlyDoRaceRestrictedPlants>

    <whitePlantList>
        <li>TestPlant2</li>
    </whitePlantList>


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