*(This is a sub-page of [[General Settings|General-Settings]].)*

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

You can create any number of BodyAddons simply by creating a <code>&lt;li&gt;</code> tag for each one:

```xml
<bodyAddons>
  <li>
    <!-- Settings for first BodyAddon -->
  </li>
  <li>
    <!-- Settings for second BodyAddon -->
  </li>
  <li>
    <!-- Settings for third BodyAddon, and so on... -->
  </li>
</bodyAddons>
```

## Settings

First we set the path of the image

```xml
                <path>Things/Tails/Tail</path>
```

Now, it searches for the tail at that specific path

`Things/Tails/Tail`

If you want to add more texture variants, simply add a number to your textures name.

`Things/Tails/Tail1`
`Things/Tails/Tail2`
`etc.`

Let's link a bodypart to it so it can be hidden if that bodypart gets lost.

```xml
                <bodyPart>Tail</bodyPart>
```
Notice that you can use a bodyPart custom label to identify it. It's helpful for bodyparts that appear twice or more in the body definition.
```xml
                <bodyPart>right eye</bodyPart>
```

Now we determine if the bodyaddon is in front or behind the body (for north any layering info is mirrored).

```xml
                <inFrontOfBody>false</inFrontOfBody>
```

If you want the addon to not mirror (so north has the part in front).

```xml
                <layerInvert>false</layerInvert>
```

For more precise aligning, use the layerOffset

```xml
                <layerOffset>0.02</layerOffset>
```

We can also angle the bodypart

```xml
                <angle>20</angle>
```

Usually the body addon is associated somewhere around the body, but it is also possible to align it with the head.
```xml
                <alignWithHead>true</alignWithHead>
```

You can also specify custom drawsizes for your addons, and if these are scaled with current pawn draw size.
For horizontal rotations, those are by default switched.

```xml
                <drawSize>(1.25,0.8)</drawSize>
                <drawSizePortrait>(1.25,0.8)</drawSizePortrait>
                <drawRotated>false</drawRotated>
                <scaleWithPawnDrawsize>true</scaleWithPawnDrawsize>
```

If your bodyaddon is in the lower body section, you probably want to hide it while in bed.
```xml
                <drawnInBed>false</drawnInBed>
```

Your bodyaddon might not make much sense being drawn when the corpse is desiccated.
```xml
                <drawnDesiccated>false</drawnDesiccated>
```


For coloring, you can use the previously declared color channels.
Again `base` (no coloration), `skin`, `hair` and `tattoo` are automatically created.

```xml
                <colorChannel>skin</colorChannel>
```

In the case where you have multiple variants and you want multiple bodyparts to have the same variant selection, you can link your variantindex with the previous bodypart in the list.

```xml
                <linkVariantIndexWithPrevious>true</linkVariantIndexWithPrevious>
```

In the case you want the body addon to change graphics based on hediffs, you can do that as well.
You can use the hediffname as tag name.
Variants here work independently of the original, so you don't have to keep the same number of variants.

```xml
                <hediffGraphics>
                    <BionicTail>Things/Tails/TailXBionic</BionicTail>
                    <BionicSuperTail>Things/Tails/TailXBionicSuper</BionicSuperTail>
                </hediffGraphics>
```

Alternatively, you can have different graphics depending on an hediff severity.
```xml
                <hediffGraphics>
                    <Frostbite>
                        <path>Things/Tails/TailMinorFrostBite</path>
                        <severity>
                           <a0.8>Things/Tails/TailExtremeFrostBite</a0.8>
                           <a0.5>Things/Tails/TailMajorFrostBite</a0.5>
                           <a0.2>Things/Tails/TailMinorFrostBite</a0.2>
                        </severity>
                    </Frostbite>
                </hediffGraphics>
```
Notice severities are listed in a decreasing order and their tags begin with an 'a'. It's mandatory for the hediff graphics to apply properly.

You can also do the same for backstory dependant graphics.


```xml
                <backstoryGraphics>
                    <YouthSoldier>Things/Tails/TailXYouthSoldier</YouthSoldier>
                    <Winerunner>Things/Tails/TailXWinerunner</Winerunner>
                </backstoryGraphics>
```

By default, backstory graphics are prioritized over hediff graphics, however, this order can be changed with the prioritization tag

```xml
		<prioritization>
			<li>Hediff</li>
			<li>Backstory</li>
		</prioritization>
```
Now.. drawing additional parts on the body of course needs a few offsets to determine where you want it.
Sadly, a lot changes between different body- and crowntypes.

So, the offsets are based on pawn rotation, bodytype and crowntype.
It's important to note that bodytype and crowntype offsets are added onto each other.

You can also set directional layeroffsets here.

```xml
                <offsets>
                    <south>
                        <layerOffset>0.25</layerOffset>
                        <bodyTypes>
                            <Male>(0.42,-0.22)</Male>
                            <Female>(0.42,-0.22)</Female>
                            <Fat>(0.42,-0.22)</Fat>
                            <Thin>(0.42,-0.22)</Thin>
                        </bodyTypes>
                        <crownTypes>
                            <Average_Normal>(0.42,-0.22)</Average_Normal>
                        </crownTypes>
                    </south>
                    <north>
                        <bodyTypes>
                            <Male>(0,-0.55)</Male>
                            <Female>(0,-0.55)</Female>
                            <Fat>(0,-0.55)</Fat>
                            <Thin>(0,-0.55)</Thin>
                        </bodyTypes>
                        <crownTypes>
                            <Average_Normal>(0.55,-0.55)</Average_Normal>
                        </crownTypes>
                    </north>
                    <east>
                        <bodyTypes>
                            <Male>(-0.42,-0.22)</Male>
                            <Female>(-0.42,-0.22)</Female>
                            <Fat>(-0.42,-0.22)</Fat>
                            <Thin>(-0.42,-0.22)</Thin>
                        </bodyTypes>
                        <crownTypes>
                            <Average_Normal>(-0.42, 0.22)</Average_Normal>
                        </crownTypes>
                    </east>
                </offsets>
```

It is also to note that on the colonist bar in the portraits offsets are a bit different than in the normal game, so you can set the offsets separately in this section as well.
Following is a snippet from above with slightly changed portrait offsets added.

```xml
                        <bodyTypes>
                            <Male>(0.42,-0.22)</Male>
                            <Female>(0.42,-0.22)</Female>
                            <Fat>(0.42,-0.22)</Fat>
                            <Thin>(0.42,-0.22)</Thin>
                        </bodyTypes>
                        <portraitBodyTypes>
                            <Male>(0.43,-0.21)</Male>
                            <Female>(0.52,-0.12)</Female>
                            <Fat>(0.902,-0.42)</Fat>
                            <Thin>(0.22,-0.12)</Thin>
                        </portraitBodyTypes>
                        <crownTypes>
                            <Average_Normal>(0.42,-0.22)</Average_Normal>
                        </crownTypes>
                        <portraitCrownTypes>
                            <Average_Normal>(0.5,-0.2)</Average_Normal>
                        </portraitCrownTypes>
```

It is also possible for bodyaddons to only appear when a certain backstory is there.
The value is the identifier, which is the defName for custom backstories.

```xml
                <backstoryRequirement>Backstory001</backstoryRequirement>
```

It is also possible to change the default shaderType for these bodyaddons (_default: **Cutout**_). Please note that if a mask is found, the framework will automatically use CutoutComplex, as it is the only one with mask support.

```xml
                <shaderType>Transparent</shaderType>
```

You can also make it hidden under specific clothing, based on tags or bodypartgroups.

```xml
                <hiddenUnderApparelTag>
                      <li>HideThisShit</li>
                </hiddenUnderApparelTag>
                <hiddenUnderApparelFor>
                      <li>FullHead</li>
                </hiddenUnderApparelFor>
```

This is just all one bodyaddon, you can basically add as many as you want.
Some use cases for example are tails, ears or tentacles.

### Example
If done correctly, your setup should look like the example below. Values have been omitted to encourage use of custom values, if you think something is not needed for your body addon, then omit it unless noted as required. Tag names with parentheses must be replaced with the customized tag.
```xml

	<bodyAddons>
		<li>
			<path>				</path> <!--Required-->
			<bodyPart>			</bodyPart>
			<inFrontOfBody>			</inFrontOfBody>
			<layerInvert>			</layerInvert>
			<layerOffset>			</layerOffset>
			<angle>				</angle>
			<alignWithHead>			</alignWithHead>
			<drawSize>			</drawSize>
			<drawSizePortrait>		</drawSizePortrait>
			<drawRotated>			</drawRotated>
			<scaleWithPawnDrawsize>		</scaleWithPawnDrawsize>
			<drawnInBed>			</drawnInBed>
			<drawnDesiccated>		</drawnDesiccated>
			<colorChannel>			</colorChannel>
			<linkVariantIndexWithPrevious>		</linkVariantIndexWithPrevious>
			
			<offsets>
				<south>
					<layerOffset>		</layerOffset>
					
					<bodyTypes>
						<(bodyTypeName)>		</(bodyTypeName)>
					</bodyTypes>
					<crownTypes>
						<(crownTypeName)>		</(crownTypeName)>
					</crownTypes>
					
					<portraitBodyTypes>
						<(bodyTypeName)>		</(bodyTypeName)>
					</portraitBodyTypes>
					<portraitCrownTypes>
						<(crownTypeName)>		</(crownTypeName)>
					</portraitCrownTypes>
				</south>
				<north>
					
				</north>
				<east>
					
				</east>
			</offsets>
			
			<hediffGraphics>
				<(hediffDefName)>	Path	</(hediffDefName)>
				<(hediffDefName)>
					<path>		</path>
					<severity>
						<a(severityDecimal))>	Path	</a(severityDecimal)>
					</severity>
				</(hediffDefName)>
			</hediffGraphics>
			<backstoryGraphics>
				<(backstoryDefName)>	Path	</(backstoryDefName)>
			</backstoryGraphics>
			<prioritization>
				<li>	</li>
				<li>	</li>
			</prioritization>

			<backstoryRequirement>		</backstoryRequirement>
			<shaderType>		</shaderType>
			<hiddenUnderApparelTag>
				  <li>		</li>
			</hiddenUnderApparelTag>
			<hiddenUnderApparelFor>
				  <li>		</li>
			</hiddenUnderApparelFor>
		</li>
	</bodyAddons>
```