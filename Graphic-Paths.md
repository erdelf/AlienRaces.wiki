**Note**: This page is currently out of date and being rewritten Please check out the [[1.4 Migration Guide|RimWorld-1.4-Migration]] on what's changed in the meantime.

# Graphic Paths

All of the tags on this page, go in the tag `graphicPaths`
```xml
        <graphicPaths>

        </graphicPaths>
```

## Setting the default

The `GraphicPath` tag is a list which uses the first entry as the default.  
In the respective entries you can set the path to the heads, bodies, dessicated bodies and skulls.

```xml
            <li>
                <body>TestPawn/Base/</body>
                <head>TestPawn/Head/</head>
                <skeleton>TestPawn/Dessicated/</skeleton>
                <skull>TestPawn/Skull/</skull>
                <stump>TestPawn/Stump</stump>
            </li>
```
*Note: leaving these fields blank would cause the pawn to be without head or without body. Not using these fields at all, will use the human default*

With no further settings changed, the game will search for the following files for the bodies: `TestPawn/Base/gender + _ + Naked_ + BodyType + _ + south/east/north/west`  
for the heads the path is:  
`TestPawn/Head/ gender + _ + crownType + _ + south/east/north/west`  
With `Average_Normal` being the default `crownType`.

If **non gendered** crowns or bodytypes are used, then omit the gender term in the file path name.

You can also optionally give a folder with random masks to use for the head or body graphics. Variant rules apply the same as with body addons.
```xml
                <headMasks>TestPawn/Head/Masks</headMasks>
                <bodyMasks>TestPawn/Body/Masks</bodyMasks>
```


## Setting graphics for lifestages
Besides the normal graphic settings, it is also possible to assign new graphic paths to seperate lifestages.
For all listed lifeStages, the listed graphics will be used instead of the default ones.

There are also a variety of custom graphic settings you can set that would only count for the set life stages.
```xml
            <li>
                <lifeStageDefs>
                    <li>HumanlikeAdult</li>
                </lifeStageDefs>
                <body>TestPawn/BaseAdult/</body>
                <head>TestPawn/HeadAdults/</head>
                <skeleton>TestPawn/Dessicated/</skeleton>
                <skull>TestPawn/Skull/</skull>

                <customDrawSize>(1.2, 1.2)</customDrawSize>
                <customPortraitDrawSize>(1.2, 1.2)</customPortraitDrawSize>
                <customHeadDrawSize>(1.2, 1.2)</customHeadDrawSize>
                <customPortraitHeadDrawSize>(1.2, 1.2)</customPortraitHeadDrawSize>
                <headOffset>(0.1, 0.2)</headOffset>
                <headOffsetDirectional>
                    <north>(0.1, 0.1)</north>
                    <east>(0.1, 0.1)</east>
                    <south>(0.1, 0.1)</south>
                    <west>(0.1, 0.1)</west>
                </headOffsetDirectional>
                <skinShader>CutoutSkin</skinShader>
            </li>
```

## Resulting Graphic Paths

```xml
        <graphicPaths>
            <li>
                <body>TestPawn/Base/</body>
                <head>TestPawn/Head/</head>
                <skeleton>TestPawn/Dessicated/</skeleton>
                <skull>TestPawn/Skull/</skull>
            </li>
            <li>
                <lifeStageDefs>
                    <li>HumanlikeAdult</li>
                </lifeStageDefs>
                <body>TestPawn/BaseAdult/</body>
                <head>TestPawn/HeadAdults/</head>
                <skeleton>TestPawn/Dessicated/</skeleton>
                <skull>TestPawn/Skull/</skull>

                <customDrawSize>(1.2, 1.2)</customDrawSize>
                <customPortraitDrawSize>(1.2, 1.2)</customPortraitDrawSize>
                <customHeadDrawSize>(1.2, 1.2)</customHeadDrawSize>
                <customPortraitHeadDrawSize>(1.2, 1.2)</customPortraitHeadDrawSize>
                <headOffset>(0.1, 0.2)</headOffset>
                <headOffsetDirectional>
                    <north>(0.1, 0.1)</north>
                    <east>(0.1, 0.1)</east>
                    <south>(0.1, 0.1)</south>
                    <west>(0.1, 0.1)</west>
                </headOffsetDirectional>
                <skinShader>CutoutSkin</skinShader>
            </li>
        </graphicPaths>
```