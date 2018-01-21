### General guideline
* If you don't want to change something from the human default, don't touch it.

### Let's start

To start creating a new alien race we need to first copy the BasePawn Abstract from the source files in the mod. Pasted here for convenience. This is needed because abstracts don't work across mods, so we can't reach the core basePawn.
```xml
<ThingDef Name="BasePawn" Abstract="True">
    <thingClass>Pawn</thingClass>
    <category>Pawn</category>
    <selectable>true</selectable>
    <tickerType>Normal</tickerType>
    <altitudeLayer>Pawn</altitudeLayer>
    <useHitPoints>false</useHitPoints>
    <hasTooltip>true</hasTooltip>
    <soundImpactDefault>BulletImpactFlesh</soundImpactDefault>
    <inspectorTabs>
        <li>ITab_Pawn_Health</li>
        <li>ITab_Pawn_Needs</li>
        <li>ITab_Pawn_Character</li>
        <li>ITab_Pawn_Training</li>
        <li>ITab_Pawn_Gear</li>
        <li>ITab_Pawn_Guest</li>
        <li>ITab_Pawn_Prisoner</li>
        <li>ITab_Pawn_Social</li>
        <li>ITab_Pawn_Combat</li>
    </inspectorTabs>
    <comps>
        <li>
            <compClass>CompAttachBase</compClass>
        </li>
    </comps>
    <drawGUIOverlay>true</drawGUIOverlay>
</ThingDef>
```

Now we create a new `AlienRace.ThingDef_AlienRace` and set the BasePawn as the parent.  
*Note: I won't include the parent part in the following xml*

```xml
<AlienRace.ThingDef_AlienRace ParentName="BasePawn">
    <defName>ExampleAlien</defName>
    <label>Alien for example</label>
    <description>This alien is really special.. because it is used as an example</description>
</AlienRace.ThingDef_AlienRace>
```
*From the parameters of the default ThingDef the statBases and especially the raceProperties will be of interest to you.*

A real important part, is that all following settings regarding aliens, will be written in the `alienRace` tag.
In there the settings are placed in seperate categories, which will be explained seperately in the following pages.
```xml
<AlienRace.ThingDef_AlienRace ParentName="BasePawn">
    <defName>ExampleAlien</defName>
    <label>Alien for example</label>
    <description>This alien is really special.. because it is used as an example</description>
    <alienRace>
        <generalSettings>

        </generalSettings>
        <graphicPaths>

        </graphicPaths>
        <hairSettings>

        </hairSettings>
        <pawnKindSettings>

        </pawnKindSettings>
        <thoughtSettings>

        </thoughtSettings>
        <relationSettings>

        </relationSettings>
        <raceRestriction>

        </raceRestriction>
    </alienRace>
</AlienRace.ThingDef_AlienRace>
```