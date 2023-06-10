Parent: [UActorComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

_meta=(BlueprintSpawnableComponent)_
***

Actor Component used to handle firearms logics

## Properties

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) FireDelay : Minimum time between two shots
* ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) Burst : Amount of bullets fired consecutively when pulling the trigger (the burst can't be stopped, unless there are not enough bullets in the mag)
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bIsAuto : Auto or semi-auto?
* ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc)MagazineCapacity : Maximum magazine capacity
* ![Icon_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/718719d9-51d5-4fec-a96a-13fb5876ab6b) RecoilAxis : Axis used to apply recoil the recoil, usually matches the weapon's forward axis
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) RecoilLinearForce : Linear force range to apply when fire a bullet
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) RecoilAngularForce : Angular force range to apply when fire a bullet
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) DefaultEffects : Visual effects assigned to this firearm

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/a1cf6a29-0330-4a9d-96d3-f298111b1bf5)

## Functions

* ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **GetMagazineCapacity** : Returns magazine maximum capacity ("MagazineCapacity" property)
* ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **GetMagazineCount** : Returns how many bullets the mag is currently filled with
* ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) **GetMagazineInverseCount** : Returns how many bullets have been shoot already and missing from the mag
* v͟o͟i͟d͟ **AddMagazineCount** : Add a precise amount of bullets to the mag, will return any amount exceeding the "MagazineCapacity"
* v͟o͟i͟d͟ **ReloadMagazine** : Fully reload the magazine, will return the total amount reloaded
* v͟o͟i͟d͟ **EmptyMagazine** : Completely empty the magazine, will return the total amount removed
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **PullTrigger** : Main action when pulling the trigger, will call the FireAction function, which will then call the OnFire delegate etc..
* v͟o͟i͟d͟ **ReleaseTrigger** : Main action when releasing the trigger
* v͟o͟i͟d͟ **SpawnMuzzleVisualEffect** : Spawn the muzzle visual effects, gathered from property "DefaultEffects"
* v͟o͟i͟d͟ **PlayFirearmSoundEffect** : Spawn the selected sound effect, gathered from property "DefaultEffects"


![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/4280ae39-ee0b-4dfe-85ca-f5653757636f)

## BlueprintAssignable

* Called when firing a shot (FOnFire);
* Called when the firearm is trying to fire but it's out of ammo (FOnOutOfAmmo);
* Called when reloading the firearm (FOnReloaded, ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) AmountReloaded, ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) Excess);
* Called when emptying the magazine (FOnEmpty, ![Icon_Int32](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/48ccc5d3-6c60-497e-b918-bb7d90c59fcc) AmountRemoved);

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/0e7cb5ea-86df-47e5-a351-317577363d93)
