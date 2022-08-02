### General guideline
* If you don't want to change something from the human default, don't touch it.

### Let's start

To create an alien race, the two most important components are the race def and the pawn kind def. The race def holds all the information about the physical attributes and capabilities of the alien race, while the pawn kind def creates the pawn and links together the backstory, faction details, and race together as a sort of preset loadout that can spawn.

Let's start with creating a new `AlienRace.ThingDef_AlienRace` and set the HumanRace as the parent.

```xml
<AlienRace.ThingDef_AlienRace ParentName="HumanRace">
    <defName>ExampleAlien</defName>
    <label>Alien for example</label>
    <description>This alien is really special.. because it is used as an example</description>
</AlienRace.ThingDef_AlienRace>
```
*If you want to vary from humans quite heavily, inherit from BasePawn instead*
*From the parameters of the default ThingDef the statBases and especially the raceProperties will be of interest to you.*

*Note: I won't include the parent part in the following xml*

A real important part, is that all following settings regarding aliens, will be written in the `alienRace` tag.
In there the settings are placed in separate categories, which will be explained separately in the following pages.
```xml
<AlienRace.ThingDef_AlienRace ParentName="HumanRace">
    <defName>ExampleAlien</defName>
    <label>Alien for example</label>
    <description>This alien is really special.. because it is used as an example</description>
    <alienRace>
        <generalSettings>

        </generalSettings>
        <graphicPaths>

        </graphicPaths>
        <styleSettings>

        </styleSettings>
        <thoughtSettings>

        </thoughtSettings>
        <relationSettings>

        </relationSettings>
        <raceRestriction>

        </raceRestriction>
        <compatibility>

        </compatibility>
    </alienRace>
</AlienRace.ThingDef_AlienRace>
```