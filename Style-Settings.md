# Style Settings

All of the tags on this page, go in the tag 'styleSettings'

```xml
        <styleSettings>

        </styleSettings>
```
## Basic Settings
Some basic settings for your race will be set here.

Key is for hair, tattoos & beards. They're represented as HairDef, TattooDef, BeardDef.
```xml
            <Key>HairDef</Key>
```
How to define if it has each _style_.
```xml
            <key>HairDef</key>
            <value>
                <hasStyle>false</hasStyle>
            </value>
```
Style tags override
It is also possible to set custom style tags. Set the respective tags in your HairDefs.

Core defs at `RimWorld\Data\Core\Defs\Misc\HairDefs\HairsGeneral.xml`
```xml
            <key>HairDef</key>
            <value>
                <hasStyle>true</hasStyle>
                <styleTagsOverride>
                    <li>Example_HairCategory</li>
                </styleTagsOverride>
            </value>
```
Shader. I don't know how this works but its in the code so it might be like shaderType.
```xml
            <key>HairDef</key>
            <value>
                <hasStyle>true</hasStyle>
                <shaderType>shaderName</shaderType>
            </value>
```
Full example.
```xml
            <styleSettings>
                <li>
                    <key>HairDef</key>
                    <value>
                        <hasStyle>false</hasStyle>
                    </value>
                </li>
                <li>
                    <key>TattooDef</key>
                    <value>
                        <hasStyle>false</hasStyle>
                    </value>
                </li>
                <li>
                    <key>BeardDef</key>
                    <value>
                        <hasStyle>true</hasStyle>
                        <styleTagsOverride>
                            <li>Example_HairCategory</li>
                        </styleTagsOverride>
                    </value>
                </li>
            </styleSettings>
```


