*(This is a sub-page of [[General Settings|General-Settings]].)*

**RimWorld / Alien Races 1.4 Only** - This feature is not availble for RimWorld 1.3 and earlier.

Extended Graphics are an expansion of the old <code>hediffGraphics</code> alternate textures for [[Body Addons|Body-Addons]]:

Graphics can be picked from any combination of subgraphic options through a [Tree Structure](https://en.wikipedia.org/wiki/Tree_structure) selection method.
Each graphic will find a match across a selection of subgraphic options and descend a layer checking for more subgraphics until there is no more matching subgraphic options.
## Basic Layout
Extended Graphics can be written in two ways:

Long form: Used for extended graphics that contain subgraphics
```xml
<graphicOptions>
  <path>Texture Path</path>
  <!--Base Settings here-->
  <subgraphics>
    ...
  </subgraphics>
  <!--<prioritzation> if not using default values-->
</graphicOptions>
```
Short form: Used for graphics that only has itself as a potential texture path
```xml
<graphicOptions>Texture Path</graphicOptions>
```
### GraphicOptions
GraphicOptions is a generic name that is to be replaced with the context of use.

The first level is referred to as the root-level.

When Extended graphics is used for a body addon, "graphicOptions" is replaced with "li" and function identical to [Body Addons](https://github.com/erdelf/AlienRaces/wiki/Body-Addons):

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <generalSettings>
      <alienPartGenerator>
        <bodyAddons>
          <li>
            <path>Path/To/Base/Texture</path>
            <!--Body addon specific settings here-->
            <!-- extended graphics settings here -->
          </li>
        </bodyAddons>
      </alienPartGenerator>
    </generalSettings>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```

Extended Graphics can also be used instead of simple path strings in [[Graphic Paths|Graphic-Paths]] fields.

"GraphicOptions" is replaced with the term "head", "body", "skull", etc. depending on the referenced field:

```xml
<AlienRace.ThingDef_AlienRace>
  <alienRace>
    <graphicPaths>
      <body>
        <!-- extended graphics settings here -->
      </body>
      <bodyMasks>
        <!-- extended graphics settings here -->
      </bodyMasks>
      <head>
        <!-- extended graphics settings here -->
      </head>
      <headMasks>
        <!-- extended graphics settings here -->
      </headMasks>
      <skeleton>
        <!-- extended graphics settings here -->
      </skeleton>
      <skull>
        <!-- extended graphics settings here -->
      </skull>
      <stump>
        <!-- extended graphics settings here -->
      </stump>
    </graphicPaths>
  </alienRace>
</AlienRace.ThingDef_AlienRace>
```
Note that if using extended graphics, a folder cannot be referenced as the texture path, individual body/head paths must be constructed in the subgraphic tree.

### Subgraphics
Subgraphics contains deeper levels of Extended Graphics, but the name "subgraphics" is replaced with the criteria from a list of possible subgraphics and "graphicOptions" is replaced with the context of the subgraphic (see Nested Settings for subgraphic options)
```xml
<rootLevel>
  <path>Texture Path</path>
  <hediffGraphics>
    <!--hediffName is replaced with the actual hediff name-->
    <hediffName>Texture Path</hediffName>
  </hediffGraphics>
</rootLevel>
```
Multiple subgraphics can be connected together on the same layer and in deeper layers
```xml
<rootLevel>
  <path>Texture Path</path>
  <!--Base Settings-->
  <!--Subgraphic category 1-->
  <hediffGraphics>
    <!--individual hediff 1-->
    <hediffName>
      <path>Texture Path</path>
      <!--Sub-Subgraphic 1-->
      <ageGraphics>
        <!--Individual LifeStageAge 1-->
        <lifeStageDef>Texture Path</lifeStageDef>
        <!--Individual LifeStageAge 2-->
        <lifeStageDef2>Texture Path</lifeStageDef2>
      </ageGraphics>
    </hediffName>
    <!--indiviual hediff 2-->
    <hediffName2>Texture Path</hediffName2>
  </hediffGraphics>
  <!--Subgraphic category 2-->
  <backstoryGraphics>
    <!--individual backstory 1-->
    <backstoryName>Texture Path</backstoryName>
  </backstoryGraphics>
</rootLevel>
```

## Base Settings

The following settings are only available on the root-level tag:

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Default</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<debug>true</debug>
```
</td><td>
<code>true</code>
</td><td>
Enables debugging for the specified node. If enabled, will log various bits of data such as how many variants are loaded.
</td></tr>
<tr><td>

```xml
<linkVariantIndexWithPrevious>
  true
</linkVariantIndexWithPrevious>
```
</td><td>
<code>false</code>
</td><td>
If enabled and this node has one or more variant textures, then the exact variant used will be matched to the index of the node that directly precedes this one in the list. This can be used to match variants on paired nodes such as ear or horn BodyAddons.<br/><br/>

For body addons, this is resolved in the order of the body addons in their list. For graphics paths, this is resolved in the following order:<br/><br/>

<code>body &gt; bodyMasks &gt; skeleton &gt; head &gt; headMasks &gt; skull &gt; stump</code>
</td></tr>
<tr><td>

```xml
<drawSize>(1.0,1.0)</drawSize>
```
</td><td>
<code>(1.0,1.0)</code>
</td><td>
Sets the draw size of this graphic in tile units.
</td></tr>
<tr><td>

```xml
<drawSizePortrait>(0.0,0.0)</drawSizePortrait>
```
</td><td>
<code>(0.0,0.0)</code>
</td><td>
Sets the draw size of this graphic when used in portraits. By default or if set to (0,0), the default <code>drawSize</code> is used.
</td></tr>
<tr><td>

```xml
<bodyPart>CustomBodyPart</bodyPart>
```
or
```xml
<bodyPart>left ear</bodyPart>
```
</td><td>
(None)
</td><td>
If set, then only renders this graphics node if the specified body part is not destroyed. Typically used for Body Addons to link them to specific body parts such as ears or tails, and can either be the <code>def</code> or <code>label</code> node inside a race's BodyDef. If unspecified, then this node is always rendered.
</td></tr>
</table>

## Texture Path

Each of the following options can be specified in a similar fashion to [[Body Addons|Body-Addons]]. Note that texture paths are *not* strictly required for Extension Graphics as if a level is left empty, then it will automatically fall back to the level above it.

```xml
<path>Path/To/Texture/MyBodyAddon</path>
```

This uses the <code>Graphic_Multi</code> loader, meaning that textures are directional and the loader will look for files with <code>_north</code>, <code>_south</code>, <code>_east</code>, and <code>_west</code>, though if you omit <code>_west</code>, then the <code>_east</code> texture will automatically be mirrored.<br/><br/>

You can also add variant textures for your BodyAddons simply by appending numbers to additional variants:

```
MyBodyAddon_north.png
MyBodyAddon1_north.png
MyBodyAddon2_north.png
MyBodyAddon3_north.png
etc.
```

Color masks can also be used for by using standard Graphic_Multi mask naming:

```
MyBodyAddon_northm.png
MyBodyAddon1_northm.png
MyBodyAddon2_northm.png
MyBodyAddon3_northm.png
etc.
```

All Extension Graphics support both single and dual color masks, using red (<code>#FF0000</code>) for the <code>first</code> color in the channel, green (<code>#00FF00</code>) for the <code>second</code> color in the channel, and black (<code>#000000</code>) for no color.

### Empty Texture Path
A texture path can be left empty inside the xml. If the final matching subgraphic has no path defined, then the search will return back one level and continue to find a subgraphic match in the next branch.

```xml
<graphicOptions>
  <path>Texture Path</path>
  <hediffGraphics>
    <!--check if hediff 1 is applicable-->
    <hediffName1>
      <!--no texture path defined here, check subgraphics-->
      <path/>
      <ageGraphics>
        <!--Check if pawn matches lifestage defined in subgraphic-->
        <lifeStageAgeDef>Texture Path</lifeStageAgeDef>
      </ageGraphics>
    </hediffName1>
    <!--if no subgraphics in hediff 1 are available, check if hediff 2 is applicable-->
    <hediffName2>Texture Path</hediffName2>
  </hediffGraphics>
</graphicOptions>
```

## Nested Settings

The following settings are all optional and can be used at any layer of nesting:

<table>
<thead>
<tr><th align="left">Setting</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>

```xml
<hediffGraphics>
  <MyHediffDefName>Path/To/Alternate/Texture</MyHediffDefName>
</hediffGraphics>
```
*or*
```xml
<hediffGraphics>
  <MyHediffDefName>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </MyHediffDefName>
</hediffGraphics>
```
</td><td>
Use this alternate graphic if the specified <code>HediffDef</code> is detected on the pawn. If a <code>bodyPart</code> is specified on the root node, then the specified Hediff must be on the linked body part for this to activate.<br/><br/>

Note: if being used for a missing body part hediff, this needs to be in the first level of subgraphics under the root level
</td></tr>
<tr><td>

```xml
<hediffGraphics>
  <MyHediffDefName>
    <path>Path/To/Alternate/Texture</path>
    <severity>
      <a0.50>Path/To/Alternate/Severity/Texture</a0.50>
      <a0.25>
        <path>Path/To/Another/Alternate/Severity/Texture</path>
        <!-- nested settings can go here -->
      </a0.25>
    </severity>
  </MyHediffDefName>
</hediffGraphics>
```
</td><td>
An additional <code>severity</code> field can be used to specify additional alternate textures based on the severity of the specified <code>HediffDef</code>. This can only be used as a subgraphic underneath a hediffGraphics. A specific alternate texture will be used if the severity of the Hediff is at or above the specified severity. It should be in <strong>descending</strong> order.<br/><br/>

Note: The first character of the severity value tag must be a letter and will be discarded. This is due to XML tag name rules.
</td></tr>
<tr><td>

```xml
<genderGraphics>
  <Female>Path/To/Alternate/Texture</Female>
</genderGraphics>
```
*or*
```xml
<genderGraphics>
  <Female>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Female>
</genderGraphics>
```
</td><td>
If the pawn matches the specified Gender, then this alternate graphic will be used.
</td></tr>
<tr><td>

```xml
<bodytypeGraphics>
  <Hulk>Path/To/Alternate/Texture</Hulk>
</bodytypeGraphics>
```
*or*
```xml
<bodytypeGraphics>
  <Hulk>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Hulk>
</bodytypeGraphics>
```
</td><td>
If the pawn has the specified <strong>BodyTypeDef</strong>, then this alternate graphic will be used.
</td></tr>
<tr><td>

```xml
<headtypeGraphics>
  <Male_AverageNormal>Path/To/Alternate/Texture</Male_AverageNormal>
</headtypeGraphics>
```
*or*
```xml
<headtypeGraphics>
  <Male_AverageNormal>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Male_AverageNormal>
</headtypeGraphics>
```
</td><td>
If the pawn has the specified <strong>HeadTypeDef</strong>, then this alternate graphic will be used.
</td></tr>
<tr><td>

```xml
<backstoryGraphics>
  <MyCustomBackstoryDefName>Path/To/Alternate/Texture</MyCustomBackstoryDefName>
</backstoryGraphics>
```
*or*
```xml
<backstoryGraphics>
  <MyCustomBackstoryDefName>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </MyCustomBackstoryDefName>
</backstoryGraphics>
```
</td><td>
If the pawn has the specified <code>BackstoryDef</code>, then this alternate graphic will be used. Note that this can be any <strong>BackstoryDef</strong>, not just ones created using Alien Races.
</td></tr>
<tr><td>

```xml
<traitGraphics>
  <Beautiful>Path/To/Alternate/Texture</Beautiful>
</traitGraphics>
```
*or*
```xml
<traitGraphics>
  <Beautiful>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </Beautiful>
</traitGraphics>
```
</td><td>
If the pawn has the specified Trait, then this alternate graphic will be used. This can be the <code>defName</code> of a <code>TraitDef</code> or the label of a Trait's degreeData for spectrum traits.
</td></tr>
<tr><td>

```xml
<ageGraphics>
  <HumanlikeAdult>Path/To/Alternate/Texture</HumanlikeAdult>
</ageGraphics>
```
*or*
```xml
<ageGraphics>
  <HumanlikeAdult>
    <path>Path/To/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </HumanlikeAdult>
</ageGraphics>
```
</td><td>
If the pawn is currently at the specified <code>LifeStageDef</code>, then this alternate graphic will be used.
</td></tr>
<tr><td>

```xml
<damageGraphics>
  <a5>Path/To/Alternate/Texture</a5>
  <a10>
    <path>Path/To/Another/Alternate/Texture</path>
    <!-- nested settings can go here -->
  </a10>
</damageGraphics>
```
</td><td>
If the pawn's <code>bodyPart</code> is at or below the specified hit point level, then this alternate graphic will be used. This alternate requires that a <code>bodyPart</code> be set on the root tag to work, and should be in <strong>ascending</strong> order.<br/><br/>
                                                                                                                                                                                                        
Note: The first character of the severity value tag must be a letter and will be discarded. This is due to XML tag name rules.
</td></tr>
</tbody>
</table>

## Prioritization

Within the root layer, a prioritization order can be defined, this will dictate which order the subgraphic categories should be checked and is sorted in "first to last" order:

```xml
<rootLevel>
  <path>Path/To/Base/Texture</path>
  <!-- extension graphics options -->

  <prioritization>
    <li>Severity</li>
    <li>Hediff</li>
    <li>Gender</li>
    <li>Bodytype</li>
    <li>Headtype</li>
    <li>Backstory</li>
    <li>Trait</li>
    <li>Age</li>
    <li>Damage</li>
  </prioritization>

</rootLevel>
```

The default priority list is as shown above.

### Example

All of the above settings can be tested to create entire trees of alternate textures.

For example, the following <code>BodyAddon</code> might be used for a race with chicken-like tails:

```xml
<bodyAddons>
  <li>
    <path>ChickenRace/Pawn/Tail/DefaultTail</path>
    <bodyPart>Tail</bodyPart>

    <genderGraphics>
      <Male>
        <path>ChickenRace/Pawn/Tail/RoosterTail</path>
        <bodytypeGraphics>
          <Hulk>
            <path>ChickenRace/Pawn/Tail/GiantRoosterTail</path>
            <hediffGraphics>
              <ToxicBuildup>ChickenRace/Pawn/Tail/GiantIrradiatedRoosterTail</ToxicBuildup>
              <GoJuice>ChickenRace/Pawn/Tail/GiantSuperRoosterTail</GoJuice>
            </hediffGraphics>
          </Hulk>
        </bodytypeGraphics>
      </Male>
      <Female>
        <path>ChickenRace/Pawn/Tail/HenTail</path>
        <bodytypeGraphics>
          <Thin>ChickenRace/Pawn/Tail/SkinnyHenTail</Thin>
        </bodytypeGraphics>
        <traitGraphics>
          <Beautiful>ChickenRace/Pawn/Tail/GorgeousHenTail</Beautiful>
        </traitGraphics>
      </Female>
    </genderGraphics>
  </li>
</bodyAddons>
```
