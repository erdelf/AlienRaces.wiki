Credit: A lot of this wouldn't be possible with out [Dingo's xml documentation](https://ludeon.com/forums/index.php?topic=26498.0)

### Player Faction Defs
Here is the vanilla player faction xml in full:
```xml
<Defs>

 <FactionDef Abstract="True" Name="PlayerFactionBase">
    <homeIconPath>World/WorldObjects/DefaultFactionBase</homeIconPath>
    <colorSpectrum>
      <li>(0, 0.737, 0.847)</li>
    </colorSpectrum>
  </FactionDef> 
  <FactionDef ParentName="PlayerFactionBase">
    <defName>PlayerColony</defName>
    <label>New Arrivals</label>
    <description>Your own community.</description>
    <isPlayer>true</isPlayer>
    <basicMemberKind>Colonist</basicMemberKind>
    <pawnsPlural>colonists</pawnsPlural>
    <factionBaseNameMaker>NamerFactionBasePlayerColony</factionBaseNameMaker>
   <techLevel>Industrial</techLevel>
    <backstoryCategory>Civil</backstoryCategory>
    <expandingIconTexture>World/WorldObjects/Expanding/Town</expandingIconTexture>
    <startingResearchTags>
      <li>ClassicStart</li>
    </startingResearchTags>
    <hairTags>
      <li>Urban</li>
    </hairTags>
    <apparelStuffFilter>
      <thingDefs>
        <li>Synthread</li>
      </thingDefs>
    </apparelStuffFilter>
  </FactionDef>
 <FactionDef ParentName="PlayerFactionBase">
    <defName>PlayerTribe</defName>
    <label>New Tribe</label>
    <description>Your own tribe.</description>
    <isPlayer>true</isPlayer>
    <pawnsPlural>tribespeople</pawnsPlural>
    <basicMemberKind>Tribesperson</basicMemberKind>
    <factionBaseNameMaker>NamerFactionBasePlayerTribe</factionBaseNameMaker>
    <techLevel>Neolithic</techLevel>
    <backstoryCategory>Tribal</backstoryCategory>
    <pawnNameMaker>NamerPersonTribal</pawnNameMaker>
    <expandingIconTexture>World/WorldObjects/Expanding/Village</expandingIconTexture>
    <homeIconPath>World/WorldObjects/TribalFactionBase</homeIconPath>
    <startingResearchTags>
      <li>TribalStart</li>
    </startingResearchTags>
    <hairTags>
      <li>Tribal</li>
    </hairTags>
    <apparelStuffFilter>
      <thingDefs>
        <li>Cloth</li>
      </thingDefs>
    </apparelStuffFilter>
    </FactionDef>

</Defs>
```
The xml out lines the abstract for player factions, and the player factions for the **Crash Landed** and **Tribal** scenarios.
We will focus on the areas that are useful for alien race customization.

### Scenario Defs
To be able to play our custom faction, we need a scenario to select them with.