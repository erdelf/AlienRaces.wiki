# Backstories
## Backstory Preparation

To specify the tags for the backstory the game is searching for, we are creating our first `pawnKindDef`.

```xml
<PawnKindDef>
    <defName>ExampleAlienKind</defName>
    <label>Example Alien</label>
    <race>ExampleAlien</race>
    <backstoryFiltersOverride>
        <li>
            <categories>
                <li>ExampleAlienBackstory</li>
            </categories>
        </li>
    </backstoryFiltersOverride>
</PawnKindDef>
```

The difference between `<backstoryFilters>` and `<backstoryFiltersOverride>` is that `<backstoryFilters>` combines with the backstory filters in the faction def, while `<backstoryFiltersOverride>` ignores filters defined in the faction def and insists on using those defined in the pawnkind def only. For general race creation purposes, the override is recommended.

## Create a backstory

Backstories have their own Def that needs to be created.
Let's start with the basics
[PAWN_nameDef] for the name of the colonist, [PAWN_possessive] for the possessive noun & [PAWN_pronoun] for the pronoun of the colonist.

```xml
<AlienRace.AlienBackstoryDef>
    <defName>ExampleBackstorySoldier</defName>
    <title>Soldier of the Empire</title>
    <titleShort>Soldier</titleShort>
    <baseDesc>[PAWN_nameDef] is a soldier for the Empire</baseDesc>
</AlienRace.AlienBackstoryDef>
```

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
        <key>Social</key>
        <value>4</value>
      </li>
    </skillGains>
```

Forced traits are also a thing, and are defined the same way as in the race def.

```xml
    <forcedTraitsChance>
        <li>
            <defName>Beauty</defName>
            <degree>2</degree>
            <chance>50</chance>
        </li>
        <li>
            <defName>Gay</defName>
            <chance>50</chance>
        </li>
        <li>
            <defName>Psychopath</defName>
        </li>
    </forcedTraitsChance>
```

You can also forbid certain traits.
```xml
    <disallowedTraitsChance>
        <li>
            <defName>SpeedOffset</defName>
            <degree>2</degree>
            <chance>50</chance>
        </li>
        <li>
            <defName>Kind</defName>
            <chance>50</chance>
        </li>
        <li>
            <defName>Bloodlust</defName>
        </li>
    </disallowedTraitsChance>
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
      <Luciferium>7~25</Luciferium>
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