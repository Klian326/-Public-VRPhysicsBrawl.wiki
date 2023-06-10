Parent: AVRPB_Character

_Abstract, Blueprintable, BlueprintType_
***
## Structure

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/511a680c-21b1-4868-b340-357d7aa077e6)

![VRPBCharStruct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/50675af0-cebb-4537-a711-caf60a4d5b90)

## Properties

* ![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **LeftHandRootBone** : Left hand root bone name

* ![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **RightHandRootBone** : Right hand root bone name

* ![Icon_Set_enum](https://github.com/Klian326/UnrealDocResources/assets/48155922/d7c15e76-1234-48c7-b606-a97a53d4ccfd) **HandsInteractionChannels** : Channels to trace when trying to interact using hands

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **HandsInteractionOcclusion** : When tracing for grab interaction, select which channels to test for gram occlusion. If the trace can't reach the object but it's blocked by something else, the grab action won't happen

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bEnableDebug** : Enable debug system

***

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **HandAnimReference_Left** : Left hand AnimInstance pointer

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **HandAnimReference_Right** : Right hand AnimInstance pointer

## Functions

### Components Functions

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetVRRoot** : Returns VRRoot component

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetVROffset** : Returns VROffset. This component is use as offset when syncing the capsule with the HMD

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetCamera** : Returns VRCamera

***

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetMotionController** : Returns Motion Controller associated with the selected hand

* ![Icon_Transform](https://github.com/Klian326/UnrealDocResources/assets/48155922/913d43cb-a500-4f31-8ff2-e166930b038b) **GetTransformMotionController** : Returns the transform of the Motion Controller associated with the selected hand

* ![Icon_Transform](https://github.com/Klian326/UnrealDocResources/assets/48155922/913d43cb-a500-4f31-8ff2-e166930b038b) **GetRelativeTransformMotionController** : Returns the relative transform of the Motion Controller associated with the selected hand

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetPhysRoot** : Returns the PhysRoot Component associated with the selected hand. This component is used as root component for hands physics simulation and will be set as constrained component

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetPhysConstraint** : Returns the PhysicsConstraint associated with the selected hand. This is the main constraint responsable for the associated hand physics simulation

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetHand** : Returns the Skeletal Mesh Component associated with the selected hand

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetGripConstraint** : Returns the GripConstraint associated with the selected hand. Usually, this constraint is locked for all axis, both linearly and angularly but it can be customized

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetGrabArea** : Returns the GrabArea associated with the selected hand. This component is used as visual reference to rappresent which area will be traced for grab interactions

*** 

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetVRPBCharacterMovementComponent** : Returns the custom (VRPB) CharacterMovementComponent

