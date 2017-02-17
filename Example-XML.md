Here are the defs I created through the tutorial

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
    <MaleGenderProbability>0.3</MaleGenderProbability>    
    <raceRestrictedApparel>
        <li>Apparel_TestArmor</li>
    </raceRestrictedApparel>
    <onlyUseRacerestrictedApparel>true</onlyUseRacerestrictedApparel>
    <PawnsSpecificBackstories>true</PawnsSpecificBackstories>
    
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
</AlienRace.ThingDef_AlienRace>

<PawnKindDef>
    <defName>ExampleAlienKind</defName>
    <label>Example Alien </label>
    <race>ExampleAlien</race>
    <backstoryCategory>ExampleAlienBackstory</backstoryCategory>
</PawnKindDef>

<AlienRace.BackstoryDef>
    <defName>ExampleBackstorySoldier</defName>
    <title>Soldier</title>
    <baseDescription>NAME is a soldier for the Empire</baseDescription>
    <bodyTypeGlobal>Hulk</bodyTypeGlobal>
    <bodyTypeMale>Male</bodyTypeMale>
    <bodyTypeFemale>Female</bodyTypeFemale>
    <slot>Childhood</slot>
    <spawnCategories>
      <li>ExampleAlienBackstory</li>
    </spawnCategories>
    <skillGains>
      <li>
        <defName>Social</defName>
        <amount>4</amount>
      </li>
    </skillGains>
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
    <workDisables>
        <li>Artistic</li>
    </workDisables>
</AlienRace.BackstoryDef>
```