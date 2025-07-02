# LycanthropeAbilityDef

Used to create abilities that can only be used in beast form. These abilities are automatically added upon entering beast form, and removed upon leaving it.

## In XML

```xml
<Mashed_Bloodmoon.LycanthropeAbilityDef>
    <defName>Mashed_Bloodmoon_AdrenalineRush</defName>
    <label>adrenaline rush</label>
    <description>Cause adrenaline to surge throughout the body, completely nullifying pain and staunching bleeding for a short duration.</description>
    <abilityDef>Mashed_Bloodmoon_AdrenalineRush</abilityDef>
    <purchaseHeartCost>25</purchaseHeartCost>
</Mashed_Bloodmoon.LycanthropeAbilityDef>
```

| Field | Explanation |
|-----:|---------------|
|`description`|A shortened description used solely for the Upgrade Beast Form window.|
|`abilityDef`|The `AbilityDef` that is linked to this def. Must not be null.|
|`purchaseHeartCost`|The cost in consumed hearts to purchase this ability. Defs that do not define this will not be purchasable.|
