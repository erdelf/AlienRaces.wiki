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
            <maleGenderProbability>0.3</maleGenderProbability>
```

Immunity to age related problems like Carcinoma, Bad back, Frail etc.
```xml
            <immuneToAge>true</immuneToAge>
```

In the rare case your race sleeps upright, you can set this as well.

```xml
            <canLayDown>false</canLayDown>
```

If your race has their own beds, you can set them here.

```xml
	 	   <validBeds>
				<li>Dummy_Bed</li>
		    </validBeds>
```

You can also set specific settings regarding the use of chemicals (drugs).  
Either setting race specific reactions to it or just straight up not making it ingestible.

```xml
            <chemicalSettings>
                <li>
                    <chemical>Smokeleaf</chemical>
                    <reactions>
                        <li Class="IngestionOutcomeDoer_GiveHediff">
                                <hediffDef>LungFailure</hediffDef>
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
It is also possible to force traits on the race. Optionally, with a specified chance and gender commonality.  
*Note: Be aware that the gender commonality fires as a second chance after the normal chance is set. That means a 50% chance and a male commonality of 50% will result in a 25% chance for males to get it.*

```xml
            <forcedRaceTraitEntries>
                <li>
                    <defName>NaturalMood</defName>
                    <degree>2</degree>
                    <chance>50</chance>
                    <commonalityMale>50</commonalityMale>
                    <commonalityFemale>20</commonalityFemale>
                </li>
                <li>
                    <defName>Nerves</defName>
                    <degree>2</degree>
                    <chance>50</chance>
                    <commonalityMale>50</commonalityMale>
                </li>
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
            </forcedRaceTraitEntries>
```

To disable traits for your race, you basically use the same syntax.

```xml
            <disallowedTraits>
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
            </disallowedTraits>
```

You can also set the amount of traits and additional traits the race is supposed to get.
(Yes, these tags are redundant at the moment, getting added to each other in the end.)

```xml
            <traitCount>2~3</traitCount>
            <additionalTraits>1~5</additionalTraits>
```



A starting goodwill for a faction with your race as basemember can also be set. **(1.2 or lower feature, not used in 1.3)**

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

Some races might have additional melee attacks that do more damage than the usual human damage. That might be unwanted in a social fight, so you can set the maximum damage for social fights. Default is unlimited.

```xml
            <maxDamageForSocialfight>6</maxDamageForSocialfight>
```

In the case that you want to enable human pawn bios for your race.

```xml
           <allowHumanBios>true</allowHumanBios>
```

If it doesn't make sense for your race to be a target for xenophobia (or xenophilia), you can disable it here.
```xml
           <immuneToXenophobia>true</immuneToXenophobia>
```

If your race happens to be genetically close to another race.. or just doesn't consider it so different after all, you can disable your race hating on specific other races here
```xml
           <notXenophobistTowards>
              <li>OtherAlien</li>
              <li>AnotherAlien</li>
           </notXenophobistTowards>
```

Minimal age for adult backstories

```xml
           <minAgeForAdulthood>9245</minAgeForAdulthood>
```

If your race wants to import the human recipes, set `humanRecipeImport` to true. 
It does a basic check if there are any valid bodyparts in the body of your race before it imports.
```xml
           <humanRecipeImport>true</humanRecipeImport>
```

You can also specify a custom lovin' interval for your race based on age (example uses human values, left number is age, right is hours)
The more points that are provided, the more detailed the output can be. With only one point, only a horizontal line can be generated, with 2 points, a line with a slope value, with 3+ points, curves can be generated.

```xml
           <lovinIntervalHoursFromAge>
              <points>
                <li>(16, 1.5)</li>
                <li>(22, 1.5)</li>
                <li>(30, 4)</li>
                <li>(50, 12)</li>
                <li>(75, 36)</li>
              </points>
           </lovinIntervalHoursFromAge>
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

Alternatively, you can also [[specify a custom bodyType specific to your race|Misc#custom-bodytypes]].

```xml
            <alienbodytypes>
                <li>Hulk</li>
                <li>Thin</li>
                <li>YourRaceBody</li>
            </alienbodytypes>
```

Next is `useGenderedHeads` and `useGenderedBodies`. This basically just says if males and females should have different paths to heads or bodies. There are two states; `true` or `false`. _(Default beeing true and false respectively)_

```xml
            <useGenderedHeads>false</useGenderedHeads>
            <useGenderedBodies>true</useGenderedBodies>
```

It is also possible to set a `customDrawSize`. This will change the size of the pawn being drawn, **with (1.0, 1.0) being default values**. There is also a separate value for portrait draw size. You can also set the head sizes if you want different ones for the heads.

```xml
            <customDrawSize>(1.5, 1.5)</customDrawSize>
            <customHeadDrawSize>(1.25, 1.25)</customHeadDrawSize>
            <customPortraitDrawSize>(0.8, 0.8)</customPortraitDrawSize>
            <customPortraitHeadDrawSize>(0.7, 0.7)</customPortraitHeadDrawSize>
```

With custom drawsizes there is also sometimes the problem of misaligned heads.

```xml
            <headOffset>(0.25, 0.15)</headOffset>
```

There's also the option to do it per facing.

```xml
          <headOffsetDirectional>
            <north>(0.0, 0.1)</north>
            <south>(0.0, 0.1)</south>
            <east>(-0.1, 0.1)</east>
            <west>(0.1, 0.1)</west>
          </headOffsetDirectional>
```


In case the race also has a custom head body part, you can specify it here.

```xml
            <headBodyPartDef>AlienHead</headBodyPartDef>
```

You can also define at which age the hair of your pawns gets grey/gray. *(human: `40`)*
```xml
            <getsGreyAt>50</getsGreyAt> 
```

For consistent coloring on the pawn, a channel system was introduced.
You can declare the channels here and they will be used for hair and skin, and you can use them in the coloring for the bodyaddons.
The colorgenerators are only evaluated once per pawn, so they will be consistent across the pawn.
The following 4 channels are predefined but can be overriden, just use the same name in your xml like in the example:

| Channel       | Value         |
| ------------- |:-------------:|
| base          | no recoloring |
| skin          | skin color    |
| hair          | hair color    |
| tattoo        | tattoo color  |

The color system works on a 0.0 to 1.0 scale, in RGBA.

RGB means Red, Green, Blue, and A means Alpha, or Opacity. This makes Red (1.000, 0.000, 0.000, 1). This can be exchanged for a 0-255 scale, meaning the color blue would be (0,0,255,255). Remember this, as it's a common problem.


```xml
<colorChannels>
    <li>
        <name>skin</name>
        <first Class="ColorGenerator_Options">
            <options>
                <li>
                    <weight>10</weight>
                    <only>RGBA(0.000, 1.000, 0.000, 1.000)</only>
                </li>
                <li>
                    <weight>10</weight>
                    <only>RGBA(0.000, 0.500, 1.000, 1.000)</only>
                </li>
                <li>
                    <weight>10</weight>
                    <only>RGBA(0.000, 0.000, 1.000, 1.000)</only>
                </li>
            </options>
        </first>
        <second Class="ColorGenerator_Options">
            <options>
                <li>
                    <weight>10</weight>
                    <only>RGBA(0.500, 1.000, 0.000, 1.000)</only>
                </li>
            </options>
        </second>
    </li>
</colorChannels>
```

You can also refer to a different channel while declaring a new one, for example if you wanted to have the hair channel have the same first color as the second skin channel color, you would declare it like this.

```xml
<colorChannels>
    <li>
        <name>hair</name>
        <first Class="AlienRace.ColorGenerator_CustomAlienChannel">
            <colorChannel>skin_2</colorChannel>
        </first>
        <second Class="ColorGenerator_Options">
            <options>
                <li>
                    <weight>10</weight>
                    <only>RGBA(0.500, 1.000, 0.000, 1.000)</only>
                </li>
            </options>
        </second>
    </li>
</colorChannels>
```

### BodyAddons

You can also add optional body addons to your race.
You may be familiar with the old tail drawer; this is basically an extension of that.
It draws additional bodyparts on the body of your race.

Features of that include texture variants, alternate textures based on hediffs (like installed bodyparts), various offsets and hiding when the linked bodypart is missing.

To add body addons to your race, inside the alien part generator tags, add the bodyAddons tags and follow the instrutions in [[Body Addons|Body-Addons]] for each addon

```xml
	<generalSettings>
		...
		<alienPartGenerator>
			...
			<bodyAddons>
			...
			</bodyAddons>
		</alienPartGenerator>
	</generalSettings>
```

### Example

If done correctly, your setup should look like the example below. Values have been omitted to encourage use of custom values, if you think something is not needed for your race, then omit it unless noted as required.
```xml
	<generalSettings>
		<maleGenderProbability>		</maleGenderProbability>
		<immuneToAge>			</immuneToAge>
		<canLayDown>			</canLayDown>
		<validBeds>
			<li>	</li>
		</validBeds>
		<chemicalSettings>
			<li>
				<chemical>		</chemical>
				<reactions>
					<li Class="IngestionOutcomeDoer_GiveHediff"> <!--example class from vanilla, can use custom classes-->
						<hediffDef>		</hediffDef>
						<severity>		</severity>
					</li>
				</reactions>
				<ingestible>	</ingestible>
			</li>
		</chemicalSettings>
		<forcedRaceTraitEntries>
			<li>
				<defName>	</defName>
				<degree>	</degree>
				<chance>	</chance>
				<commonalityMale>		</commonalityMale>
				<commonalityFemale>		</commonalityFemale>
			</li>
		</forcedRaceTraitEntries>
		<disallowedTraits>
			<li>
				<defName>	</defName>
				<degree>	</degree>
				<chance>	</chance>
			</li>
		</disallowedTraits>
		<traitCount>			</traitCount>
		<additionalTraits>		</additionalTraits>
		<factionRelations> <!--1.2 or lower feature, not needed in 1.3 up-->
			<li>
				<factions>
					<li>	</li>
				</factions>
				<goodwill>
					<min>	</min>
					<max>	</max>
				</goodwill>
			</li>               
		</factionRelations>
		<maxDamageForSocialfight>	</maxDamageForSocialfight>
		<allowHumanBios>		</allowHumanBios>
		<immuneToXenophobia>		</immuneToXenophobia>
		<notXenophobistTowards>
			<li>		</li>
		</notXenophobistTowards>
		<minAgeForAdulthood>		</minAgeForAdulthood>
		<humanRecipeImport>		</humanRecipeImport>
		<lovinIntervalHoursFromAge>
			<points> <!--at least 2-3 points are required to create a curve-->
			    <li>	</li>
			    <li>	</li>
			</points>
		</lovinIntervalHoursFromAge>
		<alienPartGenerator>
			<aliencrowntypes>
				<li>	</li>
			</aliencrowntypes>
		        <alienbodytypes>
				<li>	</li>
			</alienbodytypes>
			<useGenderedHeads>		</useGenderedHeads>
			<useGenderedBodies>		</useGenderedBodies>
			<customDrawSize>		</customDrawSize>
			<customHeadDrawSize>		</customHeadDrawSize>
			<customPortraitDrawSize>	</customPortraitDrawSize>
			<customPortraitHeadDrawSize>	</customPortraitHeadDrawSize>
			<headOffset>			</headOffset>
			<headOffsetDirectional>
				<north>		</north>
				<south>		</south>
				<east>		</east>
				<west>		</west>
			</headOffsetDirectional>
			<headBodyPartDef>		</headBodyPartDef>
			<getsGreyAt>			</getsGreyAt>
			<colorChannels>
				<li>
					<name>		</name>
					<first Class="ColorGenerator_Options">
						<options>
							<li>
								<weight>	</weight>
								<only>		</only>
							</li>
						</options>
					</first>
					<second Class="AlienRace.ColorGenerator_CustomAlienChannel">
						<colorChannel>		</colorChannel>
					</second>
				</li>
			</colorChannels>
			<bodyAddons>
			</bodyAddons>
		</alienPartGenerator>
	</generalSettings>
```