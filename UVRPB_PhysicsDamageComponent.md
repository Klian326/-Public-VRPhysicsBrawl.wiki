Parent: [UActorComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

_meta=(BlueprintSpawnableComponent)_
***

Actor Component used to handle Physics Damage using Hit data

## Properties

### Damage
* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **TimeBetweenTwoHits** : Time between two hits can happen
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **DamageRange** : Damage range to apply, it will be random if bUseImpactForceRange == false, otherwise this value will be mapped upon the "ImpactForceRange" value as min-max
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bUseImpactForceRange** : Should map the DamageRange value upon the ImpactForceRange? The weapon will apply damage proportionally to the hit impulse
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **ImpactForceRange** : Impact force range to map the damage on, output values are clamped
* ![Icon_Class](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/3e55b4b3-1df8-4ecf-b107-a11277ccd3fb) **PhysicsDamageType** : Physics damage type to apply for gameplay purposes
* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **EffectsDataTable** : Data table to use for gathering damage visual effects, based on Physical Materials

### Filters
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **ImpactForceRangeFilter** : DamageFilter - The impact impulse must be between these values to be accepted as valid damage (Min-Max). Set this value to FVector2D(0.0f, 0.0f) to avoid this filter (any impulse scale)
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **LinearVelocityRangeFilter** : DamageFilter - The linear velocity must be between these values to be accepted as valid damage (Min-Max). Set this value to FVector2D(0.0f, 0.0f) to avoid this filter (any linear velocity).
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **AngularVelocityRangeFilter** : DamageFilter - The angular velocity must be between these values to be accepted as valid damage (Min-Max). Set this value to FVector2D(0.0f, 0.0f) to avoid this filter (any angular velocity).

### Debug
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bDebugEnabled** : Show debug
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bContactDebugEnabled** : Show small debug crosses on collisions. Orange = not in damage volume / Green = in damage volume
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bDamageDebugTextEnabled** : Show text debug on screen containing physics damage infos
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bFieldDebugEnabled** : Trace a cyano sphere to show the extent of the Chaos destruction force field applied to the scene
