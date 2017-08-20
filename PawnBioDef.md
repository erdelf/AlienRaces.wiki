# PawnBioDefs
## Create a PawnBioDefs

Well, for the start, let's link a child- and adulthood def, as well as a gender and name.

```xml
<AlienRace.PawnBioDef>
    <defName>ExamplePawnBioSuperSoldier</defName>
    <childhoodDef>yourChildhoodBackstoryDefname</childhoodDef>
    <adulthoodDef>yourAdulthoodBackstoryDefname</adulthoodDef>
    <gender>Either</gender> <!-- other options are Male and Female -->
    <name>
      <first>Kwai-chang</first>
      <last>Caine</last>
      <nick>Caine</nick>
    </name>
    <factionLeader>true</factionLeader>
</AlienRace.PawnBioDef>
```

Now, let's get to race specific tags.
You can set races that can use this pawnBio (humans included)

```xml
    <validRaces>
      <li>Human</li>
      <li>YourAlien</li>
    </validRaces>
```

Also, like with backstories, you can setup forced hediffs.

```xml
    <forcedHediffs>
      <li>hediffName</li>
    </forcedHediffs>
```