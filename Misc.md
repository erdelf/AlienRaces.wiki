# Miscellaneous

This here is the place for info that doesn't fit anywhere else.

## General

* Using `PAWN_alienRace` in any text that RimWorld uses keywords in, like `Pawn_pronoun`, `Pawn_nameDef` will replace it with a capitalized label of your race.

## DefExtension

AlienRace includes a DefExtension. That can be added to any kind of def, but the framework will of course only react to it in certain places.

This is an example entry for pawnKindDefs.
All these settings are also available in the generalSettings of alien race, but here they count only for this specific pawnkinddef.

```xml
<modExtensions>
   <li Class="AlienRace.Info">
       <usePawnKindBackstories>false</usePawnKindBackstories>
       <allowHumanBios>true</allowHumanBios>
       <maleGenderProbability>0.5</maleGenderProbability>
   </li>
</modExtensions>
```

## Custom Lifestages

Alien race allows you to have different bodies at different lifestages.
Instead of a normal life stage, you specify the class to the frameworks one, and reference a body
```xml
        <li Class="AlienRace.LifeStageAgeAlien">
          <def>AlienAdult</def>
          <minAge>30</minAge>
          <body>AdultAlienBody</body>
        </li>
```