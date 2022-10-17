Advance Graphic Options is an expansion on dynamic criteria textures for body addons and race graphics.
Graphics can be picked from any combination of options through a tree and branch selection method.
Each graphic will match across a selection of subgraphic options and descend a layer before checking for more subgraphics until there is no more matching subgraphic options.

## Basic Layout
Graphic paths can be written out in two ways:

Long form
```xml
<graphicOptions>
  <path>Texture Path</path>
  <subgraphics>
    ...
  </subgraphics>
</graphicOptions>
```
Short form
```xml
<graphicOptions>Texture Path</graphicOptions>
```
Short form is used for graphics that only has itself as a potential texture path

Long form is for graphicOptions that contain subgraphics

## GraphicOptions
GraphicOptions is a generic name that is to be replaced with the context of use

Body Addons:
```xml
<bodyAddons>
  <li>
    <!--additional body addon specific content
    ...
    -->
    <path>Texture Path</path>
    <subgraphics>
      ...
    </subgraphics>
  </li>
</bodyAddons>
```
Graphic Settings:
```xml
<graphicPaths>
  <head>
    <path>Texture Path</path>
    <subgraphics>
      ...
    </subgraphics>
  </head>
</graphicPaths>
```

## Subgraphics
Subgraphics contains deeper levels of graphicOptions, but the name "subgraphics" is replaced with the criteria from a list of possible subgraphics. (list available at bottom of page)
```xml
<graphicOptions>
  <path>Texture Path</path>
  <hediffGraphics>
    <!--hediffName is replaced with the actual hediff name-->
    <hediffName>Texture Path</hediffName>
  </hediffGraphics>
</graphicOptions>
```
Multiple subgraphics can be connected together on the same layer and in deeper layers
```xml
<graphicOptions>
  <path>Texture Path</path>

  <!--Subgraphic 1-->
  <hediffGraphics>

    <!--individual hediff 1-->
    <hediffName>
      <path>Texture Path</path>

      <!--Sub-Subgraphic 1-->
      <lifeStageAgeGraphics>

        <!--Individual LifeStageAge 1-->
        <lifeStageAgeDef>Texture Path</lifeStageAgeDef>

        <!--Individual LifeStageAge 2-->
        <lifeStageAgeDef2>Texture Path</lifeStageAgeDef2>
      </lifeStageAgeGraphics>
    </hediffName>

    <!--indiviual hediff 2-->
    <hediffName2>Texture Path</hediffName2>
  </hediffGraphics>

  <!--Subgraphic 2-->
  <backstoryGraphics>

    <!--individual backstory 1-->
    <backstoryName>Texture Path</backstoryName>
  </backstoryGraphics>
</graphicOptions>
```


## Texture Path

Texture path is identical to the texture path in [Body Addons](https://github.com/erdelf/AlienRaces/wiki/Body-Addons#texture-path-required)
## Empty Texture Path
A texture path can be left empty inside the xml. If the final matching subgraphic has no path defined, then the search will return back one branch and continue to find a subgraphic match in the next branch.
```xml
<graphicOptions>
  <path>Texture Path</path>
  <hediffGraphics>
    <hediffName1>
      <!--no texture path defined here, check subgraphics-->
      <path/>
      <lifeStageAgeGraphics>
        <!--Check if pawn matches lifestage defined in subgraphic-->
        <lifeStageAgeDef>Texture Path</lifeStageAgeDef>
      </lifeStageAgeGraphics>
    </hediffName1>
    <!--if no subgraphics in hediff 1 are available, check if hediff 2 is applicable-->
    <hediffName2>Texture Path</hediffName2>
  </hediffGraphics>
</graphicOptions>
```
## Prioritization
Within the top layer, a prioritization order can be defined, this will dictate which order the subgraphic categories should be checked and is sorted in descending order

Default values are as shown:
```xml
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
```

## Subgraphic Options

<table>
<thead>
<tr><th align="left">Subgraphic</th><th align="left">Format</th><th align="left">Description</th></tr>
</thead>
<tbody>
<tr><td>
Hediff
</td><td>

```xml
<hediffGraphics>
  <BionicArm>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </BionicArm>
  <plague>Texture Path</plague>
</hediffGraphics>
```
</td><td>
need extra info for hediff graphics
</td></tr>
<tr><td>

Hediff Severity
</td><td>

```xml
<severity>
  <a0.8>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </a0.8>
  <a0.5>Texture Path</a0.5>
</severity>
```
</td><td>
Hediff severity is only available as a subgraphic of Hediff. 

The tag is the letter "a" plus the decimal value of the hediff severity. 

This is in <strong>descending</strong> order
</td></tr>
<tr><td>
Gender
</td><td>

```xml
<genderGraphics>
  <male>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </male>
  <female>Texture Path</female>
</genderGraphics>
```
</td><td>
need extra info for gender graphics
</td></tr>
<tr><td>
Body Type
</td><td>

```xml
<bodytypeGraphics>
  <thin>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </thin>
  <hulk>Texture Path</hulk>
</bodytypeGraphics>
```
</td><td>
need extra info for bodytype graphics
</td></tr>
<tr><td>
Head Type
</td><td>

```xml
<headtypeGraphics>
  <Male_AverageNormal>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </Male_AverageNormal>
  <Female_AverageNormal>Texture Path</Female_AverageNormal>
</headtypeGraphics>
```
</td><td>
need extra info for headtype graphics
</td></tr>
<tr><td>
Backstory
</td><td>

```xml
<backstoryGraphics>
  <CustomBackstory>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </CustomBackstory>
  <AnotherCustomBackstory>Texture Path</AnotherCustomBackstory>
</backstoryGraphics>
```
</td><td>
need extra info for backstory graphics
</td></tr>
<tr><td>
Traits
</td><td>

```xml
<traitGraphics>
  <CustomTrait>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </CustomTrait>
  <AnotherCustomTrait>Texture Path</AnotherCustomTrait>
</traitGraphics>
```
</td><td>
need extra info for trait graphics
</td></tr>
<tr><td>
LifeStage
</td><td>

```xml
<ageGraphics>
  <HumanlikeAdult>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </HumanlikeAdult>
  <HumanlikeTeenager>Texture Path</HumanlikeTeenager>
</ageGraphics>
```
</td><td>
need extra info for life stage graphics
</td></tr>
<tr><td>
Damage/Hitpoints
</td><td>

```xml
<damageGraphics>
  <a2>
    <path>Texture Path</path>
    <subgraphics>...</subgraphics>
  </a2>
  <a10>Texture Path</a10>
</damageGraphics>
```
</td><td>
Hitpoint thresholds, needs an assigned bodypart to work. 

The tag is the letter "a" plus the value of the hitpoint threshold. 

Graphics are in <strong>ascending</strong> hitpoint order
</td></tr>
</tbody>
</table>
