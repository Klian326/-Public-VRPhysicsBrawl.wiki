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