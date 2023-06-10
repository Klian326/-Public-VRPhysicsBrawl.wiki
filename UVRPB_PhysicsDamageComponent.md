Parent: [UActorComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

_meta=(BlueprintSpawnableComponent)_
***

Actor Component used to handle Physics Damage using Hit data

## Properties

### Damage

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/11048fea-0b8e-49be-bcee-c6f052028a25)

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **TimeBetweenTwoHits** : Time between two hits can happen

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **DamageRange** : Damage range to apply, it will be random if bUseImpactForceRange == false, otherwise this value will be mapped upon the "ImpactForceRange" value as min-max

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bUseImpactForceRange** : Should map the DamageRange value upon the ImpactForceRange? The weapon will apply damage proportionally to the hit impulse

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **ImpactForceRange** : Impact force range to map the damage on, output values are clamped

* ![Icon_Class](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/3e55b4b3-1df8-4ecf-b107-a11277ccd3fb) **PhysicsDamageType** : Physics damage type to apply for gameplay purposes

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **EffectsDataTable** : Data table to use for gathering damage visual effects, based on Physical Materials

### Filters

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/c2ee13aa-c444-471b-8216-cf53ae89b648)

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **ImpactForceRangeFilter** : DamageFilter - The impact impulse must be between these values to be accepted as valid damage (Min-Max). Set this value to FVector2D(0.0f, 0.0f) to avoid this filter (any impulse scale)

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **LinearVelocityRangeFilter** : DamageFilter - The linear velocity must be between these values to be accepted as valid damage (Min-Max). Set this value to FVector2D(0.0f, 0.0f) to avoid this filter (any linear velocity).

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **AngularVelocityRangeFilter** : DamageFilter - The angular velocity must be between these values to be accepted as valid damage (Min-Max). Set this value to FVector2D(0.0f, 0.0f) to avoid this filter (any angular velocity).

### Physics

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/34087a6d-2550-4db9-879a-c76b3b0da0cb)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bShouldStick** : Enables the ability to "Stick" when meeting certain requirements applying damage

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **StickImpactForce** : Minimum impact force needed to stick this weapon

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **StickForce** : Force you'll need to break the constraint once this weapon is sticking to something

* ![Icon_Set_Name](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/aa504237-6062-4c8e-94e2-6325d46d62cb) **PhysicalMaterialStickWhitelist** : Physical Materials this weapon can attach to, only PMs from this list will be taken in account. Leave this empty if you don't need it

* ![Icon_Set_Name](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/aa504237-6062-4c8e-94e2-6325d46d62cb) **PhysicalMaterialStickBlacklist** : The system will prevent this weapon from sticking to the Physical Materials specified in this list. Has no effect when using the Whitelist

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **StickConstraintProfileInstance** : ConstraintProfile when sticking to something. Setting the linear limit to something greater than 0 will enable the ability to penetrate by the specified limit

***

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bApplyField** : Should apply a PhysicsField when damage event happen?

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **PhysicsFieldData** : Specify the HitField data


### Debug

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/52067cd0-372f-4c67-90ba-dd45f3801ed7)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bDebugEnabled** : Show debug

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bContactDebugEnabled** : Show small debug crosses on collisions. Orange = not in damage volume / Green = in damage volume

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bDamageDebugTextEnabled** : Show text debug on screen containing physics damage infos

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bFieldDebugEnabled** : Trace a cyano sphere to show the extent of the Chaos destruction force field applied to the scene

## Functions

### Damage

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/1845772d-0c30-4eae-b35b-bb36972111e3)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **TimerBetweenTwoHitsIsValid** : Returns true if timer between two hits is still running, preventing another damage to happen

* v͟o͟i͟d͟ **StartTimerBetweenTwoHits** : Start a timer between two hits, preventing another damage to happen

* v͟o͟i͟d͟ **ResetTimerBetweenTwoHits** : Reset (re-trigger) a timer between two hits, preventing another damage to happen

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **CalculateDamage** : Calculates the damage, based on the class properties (DamageRange, ImpactForceRange, EffectsDataTable)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **CalculateDamageAndSpawnEffects** : Calculates the damage, based on the class properties (DamageRange, ImpactForceRange, EffectsDataTable), and spawn impact visual/sound effects

* v͟o͟i͟d͟ **ApplyPhysicsPointDamage** : Calculates the damage, based on the class properties (DamageRange, ImpactForceRange, EffectsDataTable), and spawn impact visual/sound effects. Also apply the damage as "PointDamage"

### Areas

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/9cb4558f-9c6b-45d7-b493-f30fb251a2c4)

* ![Icon_Array_Pointer](https://github.com/Klian326/UnrealDocResources/assets/48155922/f5ae5f56-8a01-4a77-bd6a-bb6bfbf0ca5d) **GetDamageAreas** : Returns an Array of DamageAreas. These Box Components are used to determine which volume of the weapon can be used to apply damage on impact

* v͟o͟i͟d͟ **SetDamageAreas** : Set a list of BoxComponents used to determine which volume of the weapon can be used to apply damage on impact

* v͟o͟i͟d͟ **ClearDamageAreas** : Clear all the BoxComponents previously used to determine which volume of the weapon can be used to apply damage on impact

* v͟o͟i͟d͟ **AddDamageArea** : Add a BoxComponents, it will be used to determine which volume of the weapon can be used to apply damage on impact

* v͟o͟i͟d͟ **RemoveDamageArea** : Removes one specific BoxComponent previously used to determine which volume of the weapon can be used to apply damage on impact

* ![Icon_Array_Pointer](https://github.com/Klian326/UnrealDocResources/assets/48155922/f5ae5f56-8a01-4a77-bd6a-bb6bfbf0ca5d) **OverlappingAnyDamageArea** : Returns true if the provided location is contained in any of the listed "DamageAreas". When debug is enabled, Orange crosses rappresent impacts outside any damage area. Green crosses rappresent impacts inside any damage area

### Stick

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/17de14c3-32cf-46e8-ae9b-9e22167613be)

* ![Icon_Map_Pointer-float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/5afc7458-f000-48f4-bdd1-eee72353d0d7) GetStickDirections : Get the list of ArrowComponents used to determinate if a specific impact can enable the "Stick" functionality. The float parameter is used to specify a tollerance about that direction. If the impact normal is within any of those thresholds, the weapon can stick

* v͟o͟i͟d͟ **SetStickDirections** : Set a list of ArrowComponents used to determinate if a specific impact can enable the "Stick" functionality. The float parameter is used to specify a tollerance about that direction. If the impact normal is within any of those thresholds, the weapon can stick

* v͟o͟i͟d͟ **ClearStickDirections** : Clear the list of ArrowComponents used to determinate if a specific impact can enable the "Stick" functionality

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **AddStickDirection** : Add an entry to the list of ArrowComponents used to determinate if a specific impact can enable the "Stick" functionality. The float parameter is used to specify a tollerance about that direction. If the impact normal is within any of those thresholds, the weapon can stick

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **AddStickDirections** : Add multiple entries to the list of ArrowComponents used to determinate if a specific impact can enable the "Stick" functionality..

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **RemoveStickDirections** : Remove a specific entry from the list of ArrowComponents used to determinate if a specific impact can enable the "Stick" functionality

* v͟o͟i͟d͟ **StickWithComponent** : This fuction will create a dynamic constraint to stick the two interacting components together

### Physics

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/786e41ba-9b5b-4f17-9054-e78552302f93)

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **GetRadialPhysicsFieldComponentsReferences** : Returns all the components needed to calculate and apply a PhysicsField

* v͟o͟i͟d͟ **SetRadialPhysicsFieldComponentsReferences** : Set all the components needed to calculate and apply a PhysicsField
