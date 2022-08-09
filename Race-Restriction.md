# Race Restriction

All of the tags on this page go under `raceRestriction`:

```xml
        <raceRestriction>

        </raceRestriction>
```

## Research

You can define certain research projects that can only be unlocked by members of your race, and optionally also require pawns to wear certain apparel in order to conduct the corresponding research.

Additionally, the defined and every derived node will not be visible on the research screen until the race condition is met.

```xml
            <researchList>
                <li>
                    <projects>
                        <li>ChargedShot</li>
                    </projects>
                    <!-- Optional -->
                    <apparelList>
                       <li>Apparel_YourRaceResearchGoggles</li>
                       <li>Apparel_YourRaceLabCoat</li>
                    </apparelList>
                </li>
		<!-- You can also specify other restricted projects, with their own research apparel requirements -->
            </researchList>
```

## Apparel

```xml
            <!-- Apparel that only your race is allowed to wear -->
            <apparelList>
                <li>Apparel_YourRaceArmor</li>
            </apparelList>
			
            <!-- Apparel that your race can wear without exclusively restricting it to them -->
            <whiteApparelList>
                <li>Apparel_Duster</li>
            </whiteApparelList>
			
            <!-- Apparel that your race is never allowed to wear -->
            <blackApparelList>
                <li>Apparel_Parka</li>
            </blackApparelList>
			
            <!-- If true, your race will only be allowed to wear apparel from apparelList and whiteApparelList; defaults to false if unspecified -->
            <onlyUseRaceRestrictedApparel>true</onlyUseRaceRestrictedApparel>
```

## Weapons

```xml
            <!-- Weapons that only your race is allowed to use -->
            <weaponList>
                <li>Weapon_YourRaceLaserGun</li>
            </weaponList>
			
            <!-- Weapons that your race can use without exclusively restricting it to them -->
            <whiteWeaponList>
                <li>MeleeWeapon_BreachAxe</li>
            </whiteWeaponList>
			
            <!-- Weapons that your race is never allowed to use -->
            <blackWeaponList>
                <li>Gun_ChargeRifle</li>
            </blackWeaponList>
			
            <!-- If true, your race will only be allowed to use weapons from weaponList and whiteWeaponList; defaults to false if unspecified -->
            <onlyUseRaceRestrictedWeapons>true</onlyUseRaceRestrictedWeapons>
```

## Buildings

Note that the restricted buildings will be hidden from the game's Architect Menu, unless a member of your race is in the player's faction.

(It may take up to 2~3 hours for the menu to be updated after your race joins the player faction/colony)

```xml
            <!-- Buildings that only your race is allowed to construct -->
            <buildingList>
                <li>Building_YourRaceObelisk</li>
            </buildingList>
			
            <!-- Buildings that your race can construct without exclusively restricting it to them -->
            <whiteBuildingList>
                <li>SculptureSmall</li>
            </whiteBuildingList>
			
            <!-- Buildings that your race is never allowed to construct -->
            <blackBuildingList>
                <li>SculptureGrand</li>
            </blackBuildingList>
			
            <!-- If true, your race will only be allowed to construct buildings from buildingList and whiteBuildingList; defaults to false if unspecified -->
            <onlyBuildRaceRestrictedBuildings>true</onlyBuildRaceRestrictedBuildings>
```

## Recipes

```xml
            <!-- Recipes that only your race is allowed to craft from -->
            <recipeList>
                <li>Refine_YourRaceExoticCrystal</li>
            </recipeList>
			
            <!-- Recipes that your race can craft from without exclusively restricting it to them -->
            <whiteRecipeList>
                <li>Make_StoneBlocksAny</li>
            </whiteRecipeList>
			
            <!-- Recipes that your race is never allowed to craft from -->
            <blackRecipeList>
                <li>Make_Kibble</li>
            </blackRecipeList>
			
            <!-- If true, your race will only be allowed to craft from recipes from recipeList and whiteRecipeList; defaults to false if unspecified -->
            <onlyDoRaceRestrictedRecipes>true</onlyDoRaceRestrictedRecipes>
```

## Plants

```xml
            <!-- Plants that only your race is allowed to grow and harvest -->
            <plantList>
                <li>YourRaceCropPlant</li>
            </plantList>
			
            <!-- Plants that your race can grow and harvest without exclusively restricting it to them -->
            <whitePlantList>
                <li>Plant_Potato</li>
            </whitePlantList>
			
            <!-- Recipes that your race is never allowed to grow and harvest -->
            <blackPlantList>
                <li>Plant_Smokeleaf</li>
            </blackPlantList>
			
            <!-- If true, your race will only be allowed to grow and harvest from plants plantList and whitePlantList; defaults to false if unspecified -->
            <onlyDoRaceRestrictedPlants>true</onlyDoRaceRestrictedPlants>
```

## Traits

```xml
            <!-- Traits that only your race will have a chance to spawn with -->
            <traitList>
                <li>YourRace_Trait_TooSmartForTheirOwnGood</li>
            </traitList>
			
            <!-- Traits that your race can spawn with without exclusively restricting it to them -->
            <whiteTraitList>
                <li>Gourmand</li>
            </whiteTraitList>
			
            <!-- Traits that your race will never spawn with -->
            <blackTraitList>
                <li>Nudist</li>
            </blackTraitList>
			
            <!-- If true, your race will only have a chance to spawn with traits from traitList and whiteTraitList; defaults to false if unspecified -->
            <onlyGetRaceRestrictedTraits>true</onlyGetRaceRestrictedTraits>
```

## Food

```xml
            <!-- Food that only your race can consume -->
            <foodList>
                <li>MealWithVitalNutrientsYourRaceNeeds</li>
            </foodList>
			
            <!-- Food that your race can consume with without exclusively restricting it to them -->
            <whiteFoodList>
                <li>MealLavish</li>
            </whiteFoodList>
			
            <!-- Food that your race will never consume -->
            <blackFoodList>
                <li>MealNutrientPaste</li>
            </blackFoodList>
			
            <!-- If true, your race will only consume food from foodList and whiteFoodList; defaults to false if unspecified -->
            <onlyEatRaceRestrictedFood>true</onlyEatRaceRestrictedFood>
```

## Pets and Animals

```xml
            <!-- Animals that only your race can tame -->
            <petList>
                <li>YourRaceCompanionAnimal</li>
            </petList>
			
            <!-- Animals that your race can tame with without exclusively restricting it to them -->
            <whitePetList>
                <li>Thrumbo</li>
            </whitePetList>
			
            <!-- Animals that your race will never tame -->
            <blackPetList>
                <li>Rat</li>
            </blackPetList>
			
            <!-- If true, your race will only tame animals from petList and whitePetList; defaults to false if unspecified -->
            <onlyTameRaceRestrictedPets>true</onlyTameRaceRestrictedPets>
```

## Concepts

You can have concepts/guides/tutorials that will automatically appear in the game's Learning Helper (on the top-right corner of the screen) when a member of your race joins a player's faction for the first time.

```xml
            <conceptList>
                <li>SpecialAbilitiesOfYourRace</li>
            </conceptList>
```

## WorkGivers

You can restrict certain WorkGivers such that only members of your race can work certain jobs, do bills at certain workbenches etc.

```xml
            <workGiverList>
                <li>WorkGiver_OnlyYourRaceCanDo</li>
            </workGiverList>
```