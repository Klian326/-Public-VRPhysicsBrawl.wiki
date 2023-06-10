Parent: [AActor](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/GameFramework/AActor/)

_Abstract, Blueprintable_
***

Base class for traced projectiles.

## Properties

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b4081f12-95d2-44d7-9574-094f7c95dd73)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bAutoDestroy** : Auto destroy actor when all the bullet instances are no longer active

* ![Icon_Array_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/12c6efea-7a87-4a20-8299-ad8b08fe170a) **TraceChannels** : Channels traced by this projectile when travelling

* ![Icon_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/718719d9-51d5-4fec-a96a-13fb5876ab6b) **Instances** : Number of instances to generate (ie. shotgun)

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **Radius** : Projectile radius

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **Variance** : Trajectory variance, the bullet instance(s) will have a random direction offset, based on this data

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **Speed** : Speed this projectile must travel

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **Drop** : Drop amount over time, this is linear

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **DropPower** : Drop power over time, this is exponential

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **Trail** : Trail visual effect using Niagara

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **EffectsDataTable** : Hit effects data table (using Physical Materials)

* ![Icon_Class](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/3e55b4b3-1df8-4ecf-b107-a11277ccd3fb) **DecalActorClass** : DecalActor to spawn on hit. You can also use new Niagara's decal component

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **DecalMaterial** : Decal material to apply

* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **DecalScale** : Decal scale

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bApplyField** : Should apply Physics Field on hit?

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **PhysicsFieldData** : Physics Field hit data to apply

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bDebugEnabled** : Enable debug

## BlueprintAssignable

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/398fc54a-6af1-4e3d-991b-4a79a49b6ffc)

* **OnProjectileHit** : Called when any projectile instance hit something (FOnProjectileHit, ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) ProjectileHit)