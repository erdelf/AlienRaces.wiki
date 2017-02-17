To start creating a new alien race we need to create a new `AlienRace.ThingDef_AlienRace`.  
If you made animals before, most of that stays the same.

*Note: I won't explain the default ThingDef parameters here and will just add the relevant ones for clarity*
```xml
<AlienRace.ThingDef_AlienRace>
    <defName>ExampleAlien</defName>
    <label>Alien for example</label>
    <description>This alien is really special.. because it is used as an example</description>
</AlienRace.ThingDef_AlienRace>
```
*From the parameters of the default ThingDef the statBases and especially the raceProperties will be of interest to you.*

### General guideline
* If you don't want to change something from the human default, don't touch it.