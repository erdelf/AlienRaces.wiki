# Thought Settings

All of the tags on this page, go in the tag `thoughtSettings`

```xml
        <thoughtSettings>

        </thoughtSettings>
```

## General settings

The most basic feature in the `thoughtSettings` is simply switching out thoughts for your race.  
You can define the original and the replacer thought.

```xml
            <replacerList>
                <li>
                    <original>AttendedParty</original>
                    <replacer>AlienAttendedParty</replacer> 
                </li>
            </replacerList>
```

It's also possible to define thoughts your race cannot get.

```xml
            <cannotReceiveThoughts>
                <li>Pain</li>
            </cannotReceiveThoughts>
```

For the rare cases when a race can't have thoughts at all...

```xml
            <cannotReceiveThoughtsAtAll>true</cannotReceiveThoughtsAtAll>
```

In case you want a whitelist for thoughts...

```xml
            <canStillReceiveThoughts>
                <li>Pain</li>
            </canStillReceiveThoughts>
```

You might want some thoughts to be reserved for your race alone.

```xml
            <restrictedThoughts>
                <li>AlienPain</li>
            </restrictedThoughts>
```


## Specific Settings


First, butchering humanlikes, which includes humans, as well as most `alienRaces`.  
You can set the thought the butcherer gets, as well as the thought everyone else gets.

In this example, with the default values.
```xml
            <butcherThoughtGeneral>
                <thought>ButcheredHumanlikeCorpse</thought>
                <knowThought>KnowButcheredHumanlikeCorpse</knowThought>
            </butcherThoughtGeneral>
```

And here is the setting for eating humanlikes.  
They are separated between the thought of eating humanlike meat directly, or as an ingredient in a meal.

```xml
            <ateThoughtGeneral>
                <thought>AteHumanlikeMeatDirect</thought>
                <ingredientThought>AteHumanlikeMeatAsIngredient</ingredientThought>
            </ateThoughtGeneral>
```


But you might want to set specific thoughts for butchering and eating specific humanlike races.  
This is also a good method to set specific thoughts for eating your own race.

```xml
            <butcherThoughtSpecific>
                <li>
                    <raceList>
                        <li>Human</li>
                    </raceList>
                    <thought>ButcheredHuman</thought>
                    <knowThought>KnowButcheredHuman</knowThought>
                </li>
            </butcherThoughtSpecific>
            <ateThoughtSpecific>
                <li>
                    <raceList>
                        <li>Human</li>
                    </raceList>
                    <thought>AteHumanlikeMeatDirect</thought>
                    <ingredientThought>AteHumanIngredient</ingredientThought>
                </li>
            </ateThoughtSpecific>
```