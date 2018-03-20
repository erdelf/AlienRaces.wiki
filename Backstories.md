# Backstories
## Backstory Preparation
In the race def we need to add a new tag to let the code know to search for new backstories.
This tag is in the [[general settings | general-settings]].
```xml
    <PawnsSpecificBackstories>true</PawnsSpecificBackstories>
```

To specify the tags for the backstory the game is searching for, we are creating our first `pawnKindDef`.

```xml
<PawnKindDef>
    <defName>ExampleAlienKind</defName>
    <label>Example Alien</label>
    <race>ExampleAlien</race>
    <backstoryCategory>ExampleAlienBackstory</backstoryCategory>
</PawnKindDef>
```

## Create a backstory

Backstories have their own Def that needs to be created.
Let's start with the basics

```xml
<AlienRace.BackstoryDef>
    <defName>ExampleBackstorySoldier</defName>
    <title>Soldier of the Empire</title>
    <titleShort>Soldier</titleShort>
    <baseDescription>NAME is a soldier for the Empire</baseDescription>
</AlienRace.BackstoryDef>
```
Here are some keywords that will be changed with their true value, if you insert them in the backstory description field.
`NAME` : Pawn.shortLabel
`HE` : he / she
`HIS` : his / her
`ALIENRACE` : AlienRace.ThingDef_AlienRace.label

Now we set the `bodyTypes` of the Backstory. We can either set a general `bodyType` or make gender specific ones. I will write both here to show how, but **global will overwrite gender specific ones**.
*Note: if the bodyType restriction in the alien part generator is active, it will be of higher priority and overwrite non-included `bodyTypes`*
```xml
    <bodyTypeGlobal>Hulk</bodyTypeGlobal>
    <bodyTypeMale>Male</bodyTypeMale>
    <bodyTypeFemale>Female</bodyTypeFemale>
```

It also needs an assigned slot to determine if it is a child- or adulthood backstory.

```xml
    <slot>Childhood</slot>
```

The spawncategory has to be the same as the one we set in the `PawnkindDef`
```xml
    <spawnCategories>
      <li>ExampleAlienBackstory</li>
    </spawnCategories>
```

As `skillGains` are an important part of backstories, you can set them as well.

```xml
    <skillGains>
      <li>
        <defName>Social</defName>
        <amount>4</amount>
      </li>
    </skillGains>
```

Forced traits are also a thing, and are defined the same way as in the race def.

```xml
    <forcedTraits>
        <li>
            <defname>Beauty</defname>
            <degree>2</degree>
            <chance>50</chance>
        </li>
        <li>
            <defname>Gay</defname>
            <chance>50</chance>
        </li>
        <li>
            <defname>Psychopath</defname>
        </li>
    </forcedTraits>
```

You can also forbid certain traits.
```xml
    <disallowedTraits>
        <li>
            <defname>SpeedOffset</defname>
            <degree>2</degree>
            <chance>50</chance>
        </li>
        <li>
            <defname>Kind</defname>
            <chance>50</chance>
        </li>
        <li>
            <defname>Bloodlust</defname>
        </li>
    </disallowedTraits>
```

Disabling of certain `workTypes` is also possible.

```xml
    <workDisables>
        <li>Artistic</li>
    </workDisables>
```
If you want to disable more than half of them. you can also just explicitly allow certain `workTypes`.
This will disable every worktype that is not listed in here.
```xml
    <workAllows>
        <li>Animals</li>
    </workAllows>
```

Gender-based commonality for backstories is also possible. (*Default is 100 for both*)

```xml
    <maleCommonality>50</maleCommonality>
    <femaleCommonality>50</femaleCommonality>
```


To link a childhood story with an appropriate adult one, you can set the link here.
If you link in an adult story, the backstory won't be selected randomly.
```xml
    <linkedBackstory>RandomBackstoryDefname</linkedBackstory>
```

A backstory can even modify your relation chance. This list of tags is explained in [[Relation-Settings| Relation-Settings]].

```xml
    <relationSettings>
       //You know the drill
    </relationSettings>
```

A backstory can even apply a hediff to the pawn.

```xml
    <forcedHediffs>
      <li>hediffName</li>
    </forcedHediffs>
```
or force the pawn to spawn with things in his inventory.

```xml
    <forcedItems>
      <li>Gun_Revolver</li>
    </forcedItems>
```
If age is important for your backstory, you can limit the allowed age of the pawn.

```xml
    <bioAgeRange>
        <min>15</min>
        <max>70</max>
    </bioAgeRange>
    <chronoAgeRange>
        <min>15</min>
        <max>70</max>
    </chronoAgeRange>
```


There is no specified limit on the amount of backstories you can inject.