# Miscellaneous

This here is the place for info that doesn't fit anywhere else.

## General

* Using `PAWN_alienRace` in any text that RimWorld uses keywords in, like `Pawn_pronoun`, `Pawn_nameDef` will replace it with a capitalized label of your race.

## DefExtension

AlienRace includes a DefExtension. That can be added to any kind of def, but the framework will of course only react to it in certain places.

This is an example entry for pawnKindDefs.
All these settings are also available in the generalSettings of alien race, but here they count only for this specific pawnkinddef.

```xml
<modExtensions>
   <li Class="AlienRace.Info">
       <allowHumanBios>true</allowHumanBios>
       <maleGenderProbability>50</maleGenderProbability>
   </li>
</modExtensions>
```

## Custom Lifestages

Alien race allows you to have different bodies at different lifestages.
Instead of a normal life stage, you specify the class to the frameworks one, and reference a body
```xml
        <li Class="AlienRace.LifeStageAgeAlien">
          <def>AlienAdult</def>
          <minAge>30</minAge>
          <body>AdultAlienBody</body>
        </li>
```

## Custom BodyTypes

If none of the default BodyTypeDefs (Male, Female, Thin, Fat and Hulk) are appropriate for your race's body anatomy, you can define custom BodyTypes in `YourRaceMod\Defs\BodyTypeDefs\BodyTypes_YourRaceName.xml`.

**Note:** For RimWorld 1.3, all BodyTypeDefs must have `woundAnchors` defined - otherwise, when members of your race are injured, their body add-ons and hair may not render properly while they are lying in bed.

```xml
	<BodyTypeDef>
		<defName>YourRaceBody</defName>
		<label>Your race body type</label>
		<headOffset>(0.0, 0.165)</headOffset>
		<bodyNakedGraphicPath>Things/Pawn/Humanlike/Body/Naked_YourRaceBody</bodyNakedGraphicPath>
		<bodyDessicatedGraphicPath>Things/Pawn/Humanlike/Bodies/Dessicated/Dessicated_YourRaceBody</bodyDessicatedGraphicPath>
		<woundAnchors>

			<!-- FullHead -->

			<li>
				<rotation>South</rotation>
				<group>FullHead</group>
				<offset>(0, 0, 0.22)</offset>
				<range>0.1</range>
				<layer>Head</layer>
				<debugColor>(0,1,1,1)</debugColor>
			</li>

			<li>
				<rotation>West</rotation>
				<group>FullHead</group>
				<offset>(0, 0, 0.22)</offset>
				<range>0.2</range>
				<layer>Head</layer>
				<debugColor>(0,1,1,1)</debugColor>
			</li>
			
			<!-- LeftEye -->
			
			<li>
				<rotation>South</rotation>
				<tag>LeftEye</tag>
				<canMirror>false</canMirror>
				<offset>(0.095, 0, 0.26)</offset>
				<range>0</range>
				<layer>Head</layer>
				<debugColor>(0,0,0,1)</debugColor>
			</li>
			
			<li>
				<rotation>West</rotation>
				<tag>LeftEye</tag>
				<canMirror>false</canMirror>
				<offset>(-0.22, 0, 0.26)</offset>
				<range>0</range>
				<layer>Head</layer>
				<debugColor>(0,0,0,1)</debugColor>
			</li>
			
			<!-- RightEye -->
			
			<li>
				<rotation>South</rotation>
				<tag>RightEye</tag>
				<canMirror>false</canMirror>
				<offset>(-0.095, 0, 0.26)</offset>
				<range>0</range>
				<layer>Head</layer>
				<debugColor>(1,1,1,1)</debugColor>
			</li>
			
			<li>
				<rotation>East</rotation>
				<tag>RightEye</tag>
				<canMirror>false</canMirror>
				<offset>(0.22, 0, 0.26)</offset>
				<range>0</range>
				<layer>Head</layer>
				<debugColor>(1,1,1,1)</debugColor>
			</li>			

			<!-- Torso -->

			<li>
				<rotation>South</rotation>
				<group>Torso</group>
				<offset>(0,0,-0.20)</offset>
				<range>0.15</range>
				<debugColor>(1,0,0,1)</debugColor>
			</li>

			<li>
				<rotation>West</rotation>
				<group>Torso</group>
				<offset>(0,0,-0.20)</offset>
				<range>0.2</range>
				<debugColor>(1,0,0,1)</debugColor>
			</li>
			
			<!-- LeftShoulder -->
			
			<li>
				<rotation>South</rotation>
				<tag>LeftShoulder</tag>
				<offset>(-0.1,0,0.05)</offset>
				<range>0.075</range>
				<debugColor>(1,1,0,1)</debugColor>
			</li>
			
			<li>
				<rotation>East</rotation>
				<tag>LeftShoulder</tag>
				<offset>(-0.05,0,0.1)</offset>
				<range>0.15</range>
				<canMirror>false</canMirror>
				<debugColor>(1,1,0,1)</debugColor>
			</li>
			
			<!-- RightShoulder -->
			
			<li>
				<rotation>South</rotation>
				<tag>RightShoulder</tag>
				<offset>(0.1,0,0.05)</offset>
				<range>0.075</range>
				<debugColor>(1,0,1,1)</debugColor>
			</li>
			
			<li>
				<rotation>West</rotation>
				<tag>RightShoulder</tag>
				<offset>(0.05,0,0.1)</offset>
				<range>0.15</range>
				<canMirror>false</canMirror>
				<debugColor>(1,0,1,1)</debugColor>
			</li>			
			
			<!-- LeftLeg -->
			
			<li>
				<rotation>South</rotation>
				<tag>LeftLeg</tag>
				<offset>(-0.075,0,-0.375)</offset>
				<range>0.1</range>
				<debugColor>(0,1,0,1)</debugColor>
			</li>
			
			<li>
				<rotation>East</rotation>
				<tag>LeftLeg</tag>
				<offset>(-0.05,0,-0.3)</offset>
				<range>0.15</range>
				<canMirror>false</canMirror>
				<debugColor>(0,1,0,1)</debugColor>
			</li>
			
			<!-- RightLeg -->
			
			<li>
				<rotation>South</rotation>
				<tag>RightLeg</tag>
				<offset>(0.075,0,-0.375)</offset>
				<range>0.1</range>
				<debugColor>(0,0,1,1)</debugColor>
			</li>
			
			<li>
				<rotation>West</rotation>
				<tag>RightLeg</tag>
				<offset>(0.05,0,-0.3)</offset>
				<range>0.15</range>
				<canMirror>false</canMirror>
				<debugColor>(0,0,1,1)</debugColor>
			</li>
			
		</woundAnchors>
	</BodyTypeDef>
```