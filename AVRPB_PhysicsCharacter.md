Parent: [ACharacter](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

_Abstract, Blueprintable_

***

Important resources:

[Animation Pose Snapshot](https://www.youtube.com/live/nkj6PAbGYtM?feature=share&t=1184)

[Applying a Physical Animation Profile](https://docs.unrealengine.com/5.2/en-US/applying-a-physical-animation-profile-in-unreal-engine/)

[New Character Physics in UE5](https://www.youtube.com/watch?v=FK7FBBdY5fY)

## Properties

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/349ac73b-beef-47e6-b769-2c39324b2037)

* ![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **PhysicsRootBoneName** : Root bone for Physical Animation Component, usually "pelvis", it's the bone right after the root. Sometimes it's the root bone like in the case of mixamo's skeleton, which is not compatible right out of the box because it's missing the root bone

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **PhysicalAnimationData** : PhysicalAnimation Data or Profile to use when it's not in ragdoll mode

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **RagdollPhysicalAnimationData** : PhysicalAnimation Data or Profile to use during ragdoll mode

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bRagdollIsEnabled** : Ragdoll is currently enabled?

## Functions

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/00bb3540-a6eb-48cf-8a61-1f8cdd367d90)

* ![Icon_Transform](https://github.com/Klian326/UnrealDocResources/assets/48155922/913d43cb-a500-4f31-8ff2-e166930b038b) **GetInitialSkeletalRelativeTransform** : Returns initial relative trasform of the skeletal mesh component. Used when getting up to reset correct relative transform of the skeletal mesh when ending ragdoll mode

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetPhysicalAnimationComponent** : Returns PhysicalAnimationComponent

* v͟o͟i͟d͟ **SetPhysicalAnimationEnabled** : Enable/Disable PhysicalAnimation

* v͟o͟i͟d͟ **SetRagdollEnabled** : Set ragdoll mode enabled or disabled

## BlueprintAssignable

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/67510c31-b5c6-4d1f-a69f-5f3893a21b3b)

* **OnGetUpMontageFinish** : Delegate called when the "GetUp" AnimMontage is over (will specify if it's been interrupted or not) (FOnGetUpMontageFinish, ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) bInterrupted)