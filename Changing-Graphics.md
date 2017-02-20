#Changing Graphics
## Changing the base textures of your alien
The most important features is changing the textures of head and body of your alien. This is quite easily done with the following changes to our xml

```xml
<AlienRace.ThingDef_AlienRace>
    <defName>ExampleAlien</defName>
    <label>Alien for example</label>
    <description>This alien is really special.. because it is used as an example</description>
    
    <NakedBodyGraphicLocation>TestPawn/Base/</NakedBodyGraphicLocation>
    <NakedHeadGraphicLocation>TestPawn/Head/</NakedHeadGraphicLocation>
</AlienRace.ThingDef_AlienRace>
```
*Note: leaving these fields blank would cause the pawn to be without head or without body (the latter will cause errors). Not using these fields at all, will use the human default*

With no further settings changed, the game will search for the following files for the bodies: `TestPawn/Base/Naked_ + BodyType + _ + front/side/back`  
for the heads the path is: `TestPawn/Head/ + gender + Average_Normal_ + front/side/back`  
With `Average_Normal` beeing the default crownType.

Additional to the normal body and head graphics, you can change the dessicatedBody and skull graphics as well

```xml
    <DessicatedGraphicLocation>TestPawn/Dessicated/</DessicatedGraphicLocation>
    <SkullGraphicLocation>TestPawn/Skull/</SkullGraphicLocation>
```

Additional to that you can also define at which age the hair of your pawns gets grey/gray.
*Default is 40*
```xml
    <GetsGreyAt>50</GetsGreyAt> 
```
If you want you can even define that your people don't want hair at all
```xml
    <HasHair>false</HasHair>
```
This value has a default value of true, so you don't need to set it, if you want hair.

It is also possible to set custom hairTags. Set the respective tags in your HairDefs.

*Note: this will overwrite faction hairTags*
```xml
    <hairTags>
        <li>exampleTagHair</li>
    </hairTags>
```


After setting this the alien-related part of the xml looks like this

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
</AlienRace.ThingDef_AlienRace>
```

## Further graphic settings

Further Graphic Settings are done in the AlienPartGenerator. All following tags in this section are to be placed in there.
```xml
    <alienPartGenerator>
        
    </alienPartGenerator>
```

The first setting in here is the crownTypes for the headsearch. It is a list and per default set to only contain `Average_Normal`.

```xml
        <aliencrowntypes>
            <li>Test_Whatever</li>
            <li>Test_letsWriteSomethingElseHere</li>
        </aliencrowntypes>
```

Then we have the allowed bodyTypes. This is really helpful if you don't want to use all vanilla bodytypes.
Per default it is empty and will therefore be ignored. If the list is not empty, the bodytypes will be restricted to the listed ones.

```xml
        <alienbodytypes>
            <li>Hulk</li>
            <li>Thin</li>
        </alienbodytypes>
```

To automatically generate a custom skin or hair color, the following options will generate a weighted list for the game to choose from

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


Next is `UseGenderedHeads`. This basically just says if males and females should have different heads. If that is set to false, the head path of course changes and doesn't include gender anymore.

It is also possible to set a `customDrawSize`. This will change the size of the pawn beeing drawn, with (1.0, 1.0) beeing default values. There is also a seperate value for portrait draw size.

```xml
        <customDrawSize>(1.5, 1.5)</customDrawSize>
        <customPortraitDrawSize>(0.8, 0.8)</customPortraitDrawSize>
```

##Result XML

At the end, the xml I just created looks like this.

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
        <customPortraitDrawSize>(0.8, 0.8)</customPortraitDrawSize>
    </alienPartGenerator>
</AlienRace.ThingDef_AlienRace>
```

Congratulations, you changed the graphics of your pawn, but these aren't all of the things this framework allows.