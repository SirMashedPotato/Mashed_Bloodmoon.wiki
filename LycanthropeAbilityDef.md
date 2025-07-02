`LycanthropeAbilityDef` are used to create abilities that can only be used in beast form. These abilities are automatically added upon entering beast form, and removed upon leaving it.

## Basic Def

```xml
	<Mashed_Bloodmoon.LycanthropeAbilityDef>
	    <defName>Mashed_Bloodmoon_AdrenalineRush</defName>
	    <label>adrenaline rush</label>
	    <description>Cause adrenaline to surge throughout the body, completely nullifying pain and staunching bleeding for a short duration.</description>
	    <abilityDef>Mashed_Bloodmoon_AdrenalineRush</abilityDef>
	    <purchaseHeartCost>25</purchaseHeartCost>
	    <backgroundTexPath>UI/Widgets/DesButBG</backgroundTexPath>
	</Mashed_Bloodmoon.LycanthropeAbilityDef>
```

| Field | Explanation |
|-----:|---------------|
|`description`|A shortened description used solely for the Upgrade Beast Form window.|
|`abilityDef`|The `AbilityDef` that is linked to this def. Only supports the base game `AbilityDef`, or anything that inherits from it.|
|`purchaseHeartCost`|The cost in consumed hearts to purchase this ability. Defs that do not define this will not be purchasable.|
|`backgroundTexPath`|A texture path used solely for the Upgrade Beast Form window. The default value is shown here, and does not need to be defined in XML.|


***


## Requirement Workers

`LycanthropeAbilityDef` supports the defining of a list of `LycanthropeRequirementWorker`. These allow the purchase of an ability to be locked until specific requirements are met.

In the following example, a lycanthrope must complete 10 beast hunts before they can purchase the ability.

```xml
	<Mashed_Bloodmoon.LycanthropeAbilityDef>
	    <defName>Mashed_Bloodmoon_HuntsmansBounty</defName>
	    <label>huntsman's bounty</label>
	    <description>Place a bounty on a target. Successfully killing the target in time will grant a gold reward based on the targets combat power.</description>
	    <abilityDef>Mashed_Bloodmoon_HuntsmansBounty</abilityDef>
	    <purchaseHeartCost>15</purchaseHeartCost>
	    <requirementWorkers>
	        <li Class="Mashed_Bloodmoon.RequirementWorker_BeastHuntCount">
	            <requiredCount>10</requiredCount>
	        </li>
	    </requirementWorkers>
	</Mashed_Bloodmoon.LycanthropeAbilityDef>
```