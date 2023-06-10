Parent: [UActorComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

_meta=(BlueprintSpawnableComponent)_
***

Actor Component used to handle Physics Damage using Hit data

## Properties

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) TimeBetweenTwoHits : Time between two hits can happen
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) DamageRange : Damage range to apply, it will be random if bUseImpactForceRange == false, otherwise this value will be mapped upon the "ImpactForceRange" value as min-max
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bUseImpactForceRange : Should map the DamageRange value upon the ImpactForceRange? The weapon will apply damage proportionally to the hit impulse
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) ImpactForceRange : Impact force range to map the damage on, output values are clamped
* PhysicsDamageType : Physics damage type to apply for gameplay purposes