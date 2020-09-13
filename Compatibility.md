# Compatibility Settings

All of the tags on this page, go in the tag `compatibility`
```xml
        <compatibility>

        </compatibility>
```

Now these tags don't affect anything directly. This is for other mods to check stuff they care about, for example the zombie mod doesn't want to infect androids.


First we define if the race is made out of flesh *(human: `true`)*
```xml
            <isFlesh>true</isFlesh>
```

Now if the race is actually sentient with free will etc. *(human: `true`)*
```xml
            <isSentient>true</isSentient> 
```

If the race has blood. *(human: `true`)*
```xml
            <hasBlood>true</hasBlood>
```