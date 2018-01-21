# Relation Settings

All of the tags on this page, go in the tag `relationSettings`

```xml
        <relationSettings>
             
        </relationSettings>
```

## Relation chance modifiers

There are eight base relations that are calculated with a specific chance on pawn generation, here you can modify the chances to your needs. The base chance gets multiplied with the value you use here.

```xml
            <relationChanceModifierLover>1</relationChanceModifierLover>
            <relationChanceModifierExLover>1</relationChanceModifierExLover>

            <relationChanceModifierFiance>1</relationChanceModifierFiance>
            <relationChanceModifierSpouse>1</relationChanceModifierSpouse>
            <relationChanceModifierExSpouse>1</relationChanceModifierExSpouse>

            <relationChanceModifierParent>1</relationChanceModifierParent>
            <relationChanceModifierChild>1</relationChanceModifierChild>
            <relationChanceModifierSibling>1</relationChanceModifierSibling>

```

It's also possible to rename relations for your race

```xml
            <renamer>
               <li>
                  <relation>Parent</relation>
                  <label>AlienFather</label>
                  <femaleLabel>AlienMother</femaleLabel>
               </li>
            </renamer>
```

## Resulting Relation Settings
```xml
        <relationSettings>
            <relationChanceModifierLover>1</relationChanceModifierLover>
            <relationChanceModifierExLover>1</relationChanceModifierExLover>

            <relationChanceModifierFiance>1</relationChanceModifierFiance>
            <relationChanceModifierSpouse>1</relationChanceModifierSpouse>
            <relationChanceModifierExSpouse>1</relationChanceModifierExSpouse>

            <relationChanceModifierParent>1</relationChanceModifierParent>
            <relationChanceModifierChild>1</relationChanceModifierChild>
            <relationChanceModifierSibling>1</relationChanceModifierSibling>

            <renamer>
               <li>
                  <relation>Parent</relation>
                  <label>AlienFather</label>
                  <femaleLabel>AlienMother</femaleLabel>
               </li>
            </renamer>
        </relationSettings>
```