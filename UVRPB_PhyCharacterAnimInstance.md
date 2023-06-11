Parent: [UAnimInstance](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Animation/UAnimInstance/)

***

Parent class for any AnimBlueprint used to handle animations for [AVRPB_PhysicsCharacter](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/AVRPB_PhysicsCharacter).

## Properties

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/c4545632-27f1-4f3f-8e8e-1298d51afff9)

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **MontagesBlendSettings** : MontageBlendSettings to use when getting up from ragdoll

* ![Icon_Array_Pointer](https://github.com/Klian326/UnrealDocResources/assets/48155922/f5ae5f56-8a01-4a77-bd6a-bb6bfbf0ca5d) **GetUpMontagesUp** : Getup Montages (will pick one randomly) when root animation bone is facing up

* ![Icon_Array_Pointer](https://github.com/Klian326/UnrealDocResources/assets/48155922/f5ae5f56-8a01-4a77-bd6a-bb6bfbf0ca5d) **GetUpMontagesDown** : Getup Montages (will pick one randomly) when root animation bone is facing down

### Runtime

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bGettingUpFromRagdoll** : The owning character is currently getting up from ragdoll

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **CharacterPointer** : Pointer to owning character

### AnimGraph

This AnimGraph structure will sync Snapshot Pose (default slot name: "_RagdollGetUp_"), then will fade to GetUp montage slot animation and the rest of the animation script.

Make sure to override the current PhysAnimRootBone location to 0.0f ("pelvis" by default)

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/8bc47ff5-4e98-458c-b1fd-25afd3244d8e)

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/1d3d8765-0d4e-468d-a51e-531c2a381e8a)
