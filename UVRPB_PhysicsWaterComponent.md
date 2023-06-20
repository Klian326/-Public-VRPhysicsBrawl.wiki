Parent: [UActorComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

_meta=(BlueprintSpawnableComponent)_

***

Component used to handle water logics

## Properties

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b8c003d5-8363-4f91-933f-cdd2486a01c7)

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **WaterLinearDamping** : Physics Linear Damping to add to any physics component entering this water volume (additive!)

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **WaterAngularDamping** : Physics Angular Damping to add to any physics component entering this water volume (additive!)

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **BuoyancyFadeHeight** : Fade area used to stabilize bodies. It's from the surface so the greater this value is, the more your component will be immerged inside the water volume and not on the surface. If this value is too small, the bouyancyness will be unstable and pretty chaotic

## Functions

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/910915e9-dec0-4e50-99ee-f48b8149fb98)

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetTriggerVolume** : Returns the ShapeComponent used as trigger for this water volume

* v͟o͟i͟d͟ **SetTriggerVolume** : Set any ShapeComponent as trigger for this water volume

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **GetWorldSurfaceHeight** : Returns the Z World Location of this water's surface

## Buoyancy (any component)

Use the tag "Buoyancy [value]", replace [value] with the actual buoyancy value you want to use.

Works on any [UPrimitiveComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UPrimitiveComponent/) simulating physics.

If the [UPrimitiveComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UPrimitiveComponent/) is a [USkeletalMeshComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/USkeletalMeshComponent/), the buoyant force will be applied on any physics simulation body.

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/0a1bba68-1b1b-41ce-8ffd-833d7cc0a09e)
