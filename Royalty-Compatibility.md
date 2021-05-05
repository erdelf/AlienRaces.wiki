# Royalty Compatibility

The patches listed on this page are better placed inside a load folder for the Royalty expansion.

### Royalty Player Factions

The Empire faction in Royalty is set up to have negative relations with any faction not added to its non-hated list, which makes them permanent enemies of the player colony if they are in a custom race start scenario. 
The following patch adds a faction to the non-hated list, making them act normally:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Patch>
	<Operation Class="PatchOperationAdd">
		<xpath>/Defs/FactionDef[defName = "Empire"]/permanentEnemyToEveryoneExcept</xpath>
		<value>
			<li>CustomPlayerRaceFaction</li>
		</value>
	</Operation>
</Patch>
```

### Royalty Race Guests

Royalty quests also have guests and mercenaries that can appear. The problem is that, unless patched, the game will spawn a normal human with alien things instead, making necessary a mod like 'Real Faction Guest' or something similar. 
This patch actually makes race pawnkinds appear in quests, without the need of such mod:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>Royalty</li>
        </mods>
        <match Class="PatchOperationSequence">
            <operations>
            <!-- Guests -->
                <li Class="PatchOperationAdd">
                    <xpath>/Defs/QuestScriptDef/root[@Class="QuestNode_Sequence"]/nodes/li[@Class="QuestNode_IsSet"]/node[@Class="QuestNode_GetRandomPawnKindForFaction"]/choices</xpath>
                    <value>
                        <li>
                            <factionDef>CustomNPCRaceFaction</factionDef>
                            <pawnKinds>
                                <li>FirstGuestPawnkind</li>
                                <li>SecondGuestPawnkind</li>
                            </pawnKinds>
                        </li>  
                    </value>
                </li>
                <!-- Mercenaries -->
                <li Class="PatchOperationAdd">
                    <xpath>/Defs/QuestScriptDef/root[@Class="QuestNode_Sequence"]/nodes/li[@Class="QuestNode_GetRandomPawnKindForFaction"]/choices</xpath>
                    <value>
                        <li>
                            <factionDef>CustomNPCRaceFaction</factionDef>
                            <pawnKinds>
                                <li>FirstMercenaryPawnkind</li>
                                <li>SecondMercenaryPawnkind</li>
                                <li>ThirdMercenaryPawnkind</li>
                            </pawnKinds>
                        </li>  
                    </value>
                </li>
            </operations>
        </match>
    </Operation>
</Patch>
```