# General Settings

All of the tags on this page, go in the tag `generalSettings`

```xml
        <generalSettings>

        </generalSettings>
```

## Basic Settings
Some basic settings for your race will be set here.

Custom gender distribution in your race (_human: **0.5**_)
```xml
            <MaleGenderProbability>0.3</MaleGenderProbability>
```

To set custom backstories in [[Backstories | Backstories]] you need to activate pawn specific backstories
```xml
            <PawnsSpecificBackstories>true</PawnsSpecificBackstories>
```

Immunity to age related problems like Carcinoma, Bad back, Frail etc.
```xml
            <ImmuneToAge>true</ImmuneToAge>
```

In the rare case your race sleeps upright, you can set this as well.

```xml
            <CanLayDown>false</CanLayDown>
```

If your race has their own beds, you can set them here.

```xml
            <validBeds>
		<li>Dummy_Bed</li>
	    </validBeds>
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

To disable traits for your race.

```xml
            <disallowedTraits>
               <li>Industriousness</li>
            </disallowedTraits>
```


A starting goodwill for a faction with your race as basemember can also be set.

```xml
            <factionRelations>
                <li>
                    <factions>
                       <li>FactionExample</li>
                    </factions>
                    <goodwill>
                       <min>-100</min>
                       <max>100</max>
                    </goodwill>
                </li>               
            </factionRelations>
```

You can also set specific settings regarding the use of chemicals (drugs).  
Either setting race specific reactions to it or just straight up not making it ingestible.

```xml
            <chemicalSettings>
                <li>
                    <chemical>Smokeleaf</chemical>
                    <reactions>
                        <li Class="IngestionOutcomeDoer_GiveHediff">
                                <hediff>LungFailure</hediff>
                                <severity>0.75</severity>
                        </li>
                    </reactions>
                </li>
                <li>
                    <chemical>Luciferium</chemical>
                    <ingestible>false</ingestible>
                </li>
            </chemicalSettings>
```

Some races might have additional melee attacks that do more damage than the usual human damage. That might be unwanted in a social fight, so you can set the maximum damage for social fights. Default is unlimited.

```xml
            <maxDamageForSocialfight>6</maxDamageForSocialfight>
```

## Alien Part Generator
The alien part generator solves a few graphic problems for the alien races.

All tags in this section go into the alien part generator tag, which itself is still in the general settings tag.
```xml
            <alienPartGenerator>

            </alienPartGenerator>
```

The first setting in here is the `crownTypes` for the headpath search (this will be further explained in [[graphic paths | Graphic-Paths]]. It is a list and per default set to only contain `Average_Normal`. It is a great way to add more variants of head shapes.

```xml
                <aliencrowntypes>
                    <li>Average_Normal</li>
                    <li>Test_letsWriteSomethingElseHere</li>
                </aliencrowntypes>
```

Then we have the allowed `bodyTypes`. This is really helpful if you don't want to use all vanilla bodytypes.
If you enter a list, the `bodyTypes` of your race will be restricted to the listed ones.

```xml
            <alienbodytypes>
                <li>Hulk</li>
                <li>Thin</li>
            </alienbodytypes>
```


To automatically generate a custom skin or hair color, the following options will generate a weighted list for the game to choose from.

```xml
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
            <alienskinsecondcolorgen Class="ColorGenerator_Options">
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
            </alienskinsecondcolorgen>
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
```

Also, just in case hair and skin color aren't supposed to be different but still randomised.

```xml
             <useSkincolorForHair>true</useSkincolorForHair>
```

Next is `UseGenderedHeads`. This basically just says if males and females should have different paths to heads. There are two states; `true` or `false`.

```xml
            <UseGenderedHeads>false</UseGenderedHeads>
```

It is also possible to set a `customDrawSize`. This will change the size of the pawn being drawn, **with (1.0, 1.0) being default values**. There is also a separate value for portrait draw size.

```xml
            <customDrawSize>(1.5, 1.5)</customDrawSize>
            <customPortraitDrawSize>(0.8, 0.8)</customPortraitDrawSize>
```

If your race has a tail and it should only be drawn when the respective bodypart is there, you can set the bodypart here. It's also possible to choose here if the tail is supposed to use skin or hair color.

```xml
            <TailBodyPart>Tail</TailBodyPart>
            <UseSkinColorForTail>false</UseSkinColorForTail>
```

## Resulting general settings

```xml
<generalSettings>
    <MaleGenderProbability>0.3</MaleGenderProbability>
    <PawnsSpecificBackstories>true</PawnsSpecificBackstories>
    <ImmuneToAge>true</ImmuneToAge>
    <CanLayDown>false</CanLayDown>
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
    <disallowedTraits>
        <li>Industriousness</li>
    </disallowedTraits>
    <factionRelations>
        <li>
            <factions>
                <li>FactionExample</li>
            </factions>
            <goodwill>
                <min>-100</min>
                <max>100</max>
            </goodwill>
        </li>               
    </factionRelations>
    <chemicalSettings>
        <li>
            <chemical>Smokeleaf</chemical>
            <reactions>
                <li Class="IngestionOutcomeDoer_GiveHediff">
                        <hediff>LungFailure</hediff>
                        <severity>0.75</severity>
                </li>
            </reactions>
        </li>
        <li>
            <chemical>Luciferium</chemical>
            <ingestible>false</ingestible>
        </li>
    </chemicalSettings>
    <alienPartGenerator>
        <aliencrowntypes>
            <li>Average_Normal</li>
            <li>Test_letsWriteSomethingElseHere</li>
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
            <alienskinsecondcolorgen Class="ColorGenerator_Options">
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
            </alienskinsecondcolorgen>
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
        <customPortraitDrawSize>(0.8, 0.8)</customPortraitDrawSize>
        <TailBodyPart>Tail</TailBodyPart>
        <UseSkinColorForTail>false</UseSkinColorForTail>
    </alienPartGenerator>
</generalSettings>
```