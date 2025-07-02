`LycanthropeBeastFormDef` are used to create different beast forms for a lycanthrope to transform into.

## Basic Def

```xml
	<Mashed_Bloodmoon.LycanthropeBeastFormDef>
		<defName>Mashed_Bloodmoon_WerewolfLegacy</defName>
		<label>werewolf (Legacy)</label>
		<artist>SirMashedPotato</artist>
		<graphicData>
			<texPath>Things/Pawn/Mashed_Lycanthrope/Mashed_Bloodmoon_WerewolfLegacy/Mashed_Bloodmoon_WerewolfLegacy</texPath>
			<color>(53,54,50)</color>
			<colorTwo>(123,112,93)</colorTwo>
			<colorThree>(233,208,138)</colorThree>
			<drawSize>1.4</drawSize>
		</graphicData>
		<renderNodeProperties>
			<li>
				<debugLabel>lycanthrope eye glow</debugLabel>
				<nodeClass>Mashed_Bloodmoon.PawnRenderNode_LycanthropeTertiaryColor</nodeClass>
				<workerClass>Mashed_Bloodmoon.PawnRenderNodeWorker_LycanthropeScaled</workerClass>
				<texPath>Things/Pawn/Mashed_Lycanthrope/Mashed_Bloodmoon_WerewolfLegacy/Mashed_Bloodmoon_WerewolfLegacyEyeGlow</texPath>
				<shaderTypeDef>TransparentPostLight</shaderTypeDef>
				<overlayLayer>Body</overlayLayer>
				<baseLayer>2</baseLayer>
				<rotDrawMode>Fresh</rotDrawMode>
			</li>
		</renderNodeProperties>
	</Mashed_Bloodmoon.LycanthropeBeastFormDef>
```

| Field | Explanation |
|-----:|---------------|
|`description`|A shortened description used solely for the Upgrade Beast Form window.|
|`abilityDef`|The `AbilityDef` that is linked to this def. Only supports the base game `AbilityDef`, or anything that inherits from it.|
|`purchaseHeartCost`|The cost in consumed hearts to purchase this ability. Defs that do not define this will not be purchasable.|
|`backgroundTexPath`|A texture path used solely for the Upgrade Beast Form window. The default value is shown here, and does not need to be defined in XML.|


***


## Requirement Workers

`LycanthropeBeastFormDef` supports the defining of a list of `LycanthropeRequirementWorker`. These allow the use of a beast form to be locked until specific requirements are met.

In the following example, a lycanthrope must complete a specific beast hunt before they can use the beast form.

```xml

```

## Transformation Workers

`LycanthropeBeastFormDef` supports the defining of a list of `LycanthropeTransformationWorker`. These allow for beast forms that are more than just cosmetic.

In the following example, the lycanthrope gains an additional `hediff` upon transformation.

```xml

```