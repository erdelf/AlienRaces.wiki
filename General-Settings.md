# General Settings

All of the settings specified in this page go inside the `<generalSettings>` tag of your race Def's `<alienRace>` properties.

```xml
<AlienRace.ThingDef_AlienRace>
    <alienRace>
        <generalSettings>
            <!-- General settings go here. -->
        </generalSettings>
    </alienRace>
</AlienRace.ThingDef_AlienRace>
```

Unless explicitly specified, **all settings are OPTIONAL**. It is strongly recommended that you omit any setting you do not actually need, especially if you are inheriting your race Def from `HumanRace`.

## Basic Settings
Some basic settings for your race will be set here.

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Default Value</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<maleGenderProbability>0.3</maleGenderProbability>
```
</td><td>
<code>0.5</code>
</td><td>
Sets the gender balance of your race. (For example, a <code>maleGenderProbability</code> of 0.3 means that 30% of your randomly generated race members will be male and 70% will be female.)
</td></tr>
<tr><td>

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
</td><td>
(None)
</td><td>
Adds forced traits to your race, optionally with a specified chance and/or gender commonality. Note that gender commonality acts as a "second roll" during generation; if you have <code>chance</code> set to 50 and <code>maleCommonality</code> set to 50, then there will be a 25% chance that male members of your race get the specified trait.<br/><br/>Forced traits do not count towards the regular trait limit for your race.<br/><br/>Multiple entries belonging to the same spectrum trait will be rolled sequentially, with later entries being ignored if an earlier roll succeeds. For example, if you specify <code>Industriousness</code> with a <code>degree</code> of 1 at 50 <code>chance</code> followed by <code>Industriousness</code> with a <code>degree</code> of 2 at 100 <code>chance</code>, then all members of your race will generate with either Hard Worker or Industrious at a 50/50 chance.
</td></tr>
<tr><td>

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
</td><td>
(None)
</td><td>
Disallows traits from generating on your race. Uses the same syntax as <code>forcedRaceTraitEntries</code>.<br/><br/>By default, completely disallows the specified trait; if a <code>chance</code> is specified, then it will effectively reduce the commonality of that trait for your race. For example, if you specify a <code>chance</code> of 10 for a trait, then it will only generate 1/10th as often as it would on humans.
</td></tr>
<tr><td>

```xml
<traitCount>2~3</traitCount>
<additionalTraits>1~5</additionalTraits>
```
</td><td>
<code>2~3</code><br/><code>0</code>
</td><td>
Changes the number of traits that members of your race will generate with.<br/><br/>Note that <code>additionalTraits</code> is effectively redundant as the two ranges are simply added together to determine the number of traits your race generates with.
</td></tr>
<tr><td>

```xml
<immuneToAge>true</immuneToAge>
```
</td><td>
<code>false</code>
</td><td>
Disables age-related ailments from affecting your race, such as Bad Back, Frail, and Dementia. Specifically, this disables HediffGiver_Birthday subclasses from running against your race.
</td></tr>
<tr><td>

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
</td><td>
(None)
</td><td>
Lets you alter the way your race members react to certain drugs by adding <code>IngestionOutcomeDoer</code> nodes or disable certain drugs from being taken by your race at all. Note that <code><chemical</code> refers to ChemicalDef defNames such as <code>Psychite</code> or <code>Alcohol</code> and not ingestible ThingDefs such as <code>Yayo</code> or <code>Beer</code>.
</td></tr>
<tr><td>

```xml
<validBeds>
  <li>AlienRaceDefName</li>
</validBeds>
```
</td><td>
(None)
</td><td>
If set, makes it so that members of your race can only sleep on the specified beds. By default (or if left empty), your race members can sleep on any bed that is also valid for humans.
</td></tr>
<tr><td>

```xml
<maxDamageForSocialfight>6</maxDamageForSocialfight>
```
</td><td>
<code>int.MaxValue</code>
</td><td>
Allows you to limit the amount of melee damage a member of your race can inflict with a single attack in a social fight. Useful for races with powerful unarmed attacks, as ones significantly more powerful than human attacks might inflict serious damage in a social fight.
</td></tr>
<tr><td>

```xml
<allowHumanBios>true</allowHumanBios>
```
</td><td>
<code>false</code>
</td><td>
Allows you to enable human <code>PawnBio</code> entries to be used for your race. These are the "preset" or "backer" pawns that are included in the vanilla game that represent specific characters created by Ludeon staff and early backers. May not work well if your race uses all custom backstories.
</td></tr>
<tr><td>

```xml
<immuneToXenophobia>true</immuneToXenophobia>
```
</td><td>
<code>false</code>
</td><td>
If set to <code>true</code>, then humans will not have xenophobic or xenophilic thoughts towards members of your race (from the Xenophobia and Xenophilia traits, respectively).
</td></tr>
<tr><td>

```xml
<notXenophobistTowards>
    <li>OtherAlien</li>
    <li>AnotherAlien</li>
</notXenophobistTowards>
```
</td><td>
(None)
</td><td>
Allows you to specify races that your race will not consider a different race for Xenophobia or Xenophilia. Also allows romantic interactions between your race and the specified race(s).<br/><br/>Generally used to designate genetically similar subraces.
</td></tr>
<tr><td>

```xml
<minAgeForAdulthood>315</minAgeForAdulthood>
```
</td><td>
<code>20</code>
</td><td>
Sets the minimum age for members of your race to be eligible for an adulthood backstory.
</td></tr>
<tr><td>

```xml
<humanRecipeImport>true</humanRecipeImport>
```
</td><td>
<code>false</code>
</td><td>
If set to <code>true</code>, copies all entries from the HumanRace <code>recipes</code> list to your race.<br/><br/>Note that if you inherited your race Def from HumanRace, then your race will already have inherited all human recipes unless you specifically set <code>Inherit="False"</code> on your race's <code>recipe</code> list.
</td></tr>
<tr><td>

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
</td><td>
As Shown
</td><td>
Allows you to customize the value curve for how often members of your race will engage in romantic interactions, where the left side value is the age in years and the right side is the mean time between interactions in hours. For example, using the default human curve as shown, a pawn with an age of 26 will have a midpoint value between 1.5 and 4.0 of approximately 3.25.
</td></tr>
<tr><td>

```xml
<canLayDown>false</canLayDown>
```
</td><td>
<code>true</code>
</td><td>
Determines whether your race sleeps on beds at all. If set to <code>false</code>, then your race members will sleep upright instead.
</td></tr>
<tr><td>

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
</td><td>
(None)
</td><td>
<strong>RimWorld version 1.2 or earlier only.</strong><br/><br/>Allows you to set a custom starting goodwill for a faction using a member of your race as a <code>basemember</code>. This no longer works in RimWorld version 1.3 or later, as starting goodwill was replaced by the <code>permanentEnemy</code> and <code>naturalEnemy</code> flags; all factions that do not have either flag set will be set to a random starting goodwill.
</td></tr>
</tbody>
</table>

## Alien Part Generator
These settings let you customize various graphical aspects of your race.

All tags in this section go into the <code>alienPartGenerator</code> tag, which itself is inside the <code>generalSettings</code> tag.

```xml
<AlienRace.ThingDef_AlienRace>
    <alienRace>
        <generalSettings>
            <alienPartGenerator>
                <!-- Alien part generator settings go here -->
            </alienPartGenerator>
        </generalSettings>
    </alienRace>
</AlienRace.ThingDef_AlienRace>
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

*(For more information, see the [[BodyAddons|Body-Addons]] page.)*

BodyAddons are used to render additional visible body parts on members of your race, such as distinctive ears, tails, horns, or other distinguishing features. This feature is an extension of the tail drawer in early versions of this framework.

BodyAddons are listed in the <code>bodyAddons</code> tag inside of <code>alienPartGenerator</code>.

```xml
<AlienRace.ThingDef_AlienRace>
    <alienRace>
        <generalSettings>
            <alienPartGenerator>
                <bodyAddons>
                    <!-- Body addons are listed here -->
                </bodyAddons>
            </alienPartGenerator>
        </generalSettings>
    </alienRace>
</AlienRace.ThingDef_AlienRace>
```

