#Non-Graphic Settings
## Basic Settings

For this, we are going back out of the alien part generator and continue with non-graphic settings.

Starting with immunity to age related problems like Carcinoma, bad back, frail etc.
```xml
    <ImmuneToAge>true</ImmuneToAge>
```

It is also possible to force traits on the race. Optionally, with a specified chance and gender commonality.  
*Note: Be aware that the gender commonality fires as a second chance after the normal chance is set. That means a 50% chance and a male commonality of 50% will result in a 25% chance for males to get it.*


```xml
    <ForcedRaceTraitEntries>
        <li>
            <defname>NaturalMood</defname>
            <degree>2</degree>
            <chance>50</chance>
            <commonalityMale>50</commonalityMale>
            <commonalityFemale>20</commanilityMale>
        </li>
        <li>
            <defname>Nerves</defname>
            <degree>2</degree>
            <chance>50</chance>
            <commonalityMale>50</commonalityMale>
        </li>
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
    </ForcedRaceTraitEntries>
```


Since not all races think the same way about all thinks, it is also possible to block specific thoughts from appearing.

```xml
    <cannotReceiveThoughts>
      <li>Pain</li>
    </cannotReceiveThoughts>
```

Some races would also react differently to a humanlike beeing butchered than humans. You can assign your custom thoughts here, with seperation when the butcherer is of the same race as the corpse. Here are the default values

```xml
        <butcherThoughtSame>ButcheredHumanlikeCorpse</butcherThoughtSame>
        <butcherKnowThoughtSame>KnowButcheredHumanlikeCorpse</butcherKnowThoughtSame>
        <butcherThoughtDifferent>ButcheredHumanlikeCorpse</butcherThoughtDifferent>
        <butcherKnowThoughtDifferent>KnowButcheredHumanlikeCorpse</butcherKnowThoughtDifferent>
```


In case the alienRace doesn't have equal gender distribution, you can set that as well.
```xml
    <MaleGenderProbability>0.3</MaleGenderProbability>    
```

##Race Restricted Apparel

Some things are just not made to be used by everyone. Maybe your race has a unique Physiology or some technology that allows only them to use it.. regardless of the lore reason, there is a solution.

```xml
    <raceRestrictedApparel>
        <li>Apparel_TestArmor</li>
    </raceRestrictedApparel>
```
This will allow only your race to use the listed apparel things.

If you want you can even restrict your race to only use the race restricted apparel  
*Note: This will result in nothing if the restricted apparel list is not specified
```xml
    <onlyUseRacerestrictedApparel>true</onlyUseRacerestrictedApparel>
```

##Result XML
```xml
<AlienRace.ThingDef_AlienRace>
    <defName>ExampleAlien</defName>
    <label>Alien for example</label>
    <description>This alien is really special.. because it is used as an example</description>
    
    <NakedBodyGraphicLocation>TestPawn/Base/</NakedBodyGraphicLocation>
    <NakedHeadGraphicLocation>TestPawn/Head/</NakedHeadGraphicLocation>
    <DessicatedGraphicLocation>TestPawn/Dessicated/</DessicatedGraphicLocation>
    <SkullGraphicLocation>TestPawn/Skull/</SkullGraphicLocation>
    <GetsGreyAt>50</GetsGreyAt>

    <alienPartGenerator>
        <aliencrowntypes>
            <li>Test_Whatever</li>
        </aliencrowntypes>
        <alienbodytypes>
            <li>Hulk</li>
            <li>Thin</li>
        </alienbodytypes>
        <alienskincolorgen Class="ColorGenerator_Options">
            <options>
                <li>
                    <weight>10</weight>
                    <only>RGBA(1.0,1.0,1.0,1)</only>
                </li>
                <li>
                    <weight>5</weight>
                    <only>RGBA(0.7,0.6,0.6,1)</only>
                </li>
                <li>
                    <weight>5</weight>
                    <only>RGBA(0.5,0.3,0.0,1)</only>
                </li>
            </options>
        </alienskincolorgen>
        <alienhaircolorgen Class="ColorGenerator_Options">
            <options>
                <li>
                    <weight>5</weight>
                    <only>RGBA(0.51,0.77,0.86,1)</only>
                </li>
                <li>
                    <weight>5</weight>
                    <only>RGBA(0.70,0.65,0.82,1)</only>
                </li>
                <li>
                    <weight>5</weight>
                    <only>RGBA(0.61,0.75,0.91,1)</only>
                </li>
                <li>
                    <weight>5</weight>
                    <only>RGBA(0.79,0.86,0.96,1)</only>
                </li>
            </options>
        </alienhaircolorgen>
        <customDrawSize>(1.5, 1.5)</customDrawSize>
    </alienPartGenerator>

    <ImmuneToAge>true</ImmuneToAge>
    <ForcedRaceTraitEntries>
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
	</ForcedRaceTraitEntries>
    <cannotReceiveThoughts>
      <li>Pain</li>
    </cannotReceiveThoughts>
    <butcherThoughtSame>ButcheredHumanlikeCorpse</butcherThoughtSame>
    <butcherKnowThoughtSame>KnowButcheredHumanlikeCorpse</butcherKnowThoughtSame>
    <butcherThoughtDifferent>ButcheredHumanlikeCorpse</butcherThoughtDifferent>
    <butcherKnowThoughtDifferent>KnowButcheredHumanlikeCorpse</butcherKnowThoughtDifferent>
    <MaleGenderProbability>0.3</MaleGenderProbability>    
    <raceRestrictedApparel>
        <li>Apparel_TestArmor</li>
    </raceRestrictedApparel>
    <onlyUseRacerestrictedApparel>true</onlyUseRacerestrictedApparel>
</AlienRace.ThingDef_AlienRace>
```