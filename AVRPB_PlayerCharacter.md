Parent: [AVRPB_Character](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/AVRPB_Character)

_Abstract, Blueprintable, BlueprintType_
***
## Structure

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/511a680c-21b1-4868-b340-357d7aa077e6)

![VRPBCharStruct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/50675af0-cebb-4537-a711-caf60a4d5b90)

## Properties

* ![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **LeftHandRootBone** : Left hand root bone name

* ![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) **RightHandRootBone** : Right hand root bone name

* ![Icon_Set_enum](https://github.com/Klian326/UnrealDocResources/assets/48155922/d7c15e76-1234-48c7-b606-a97a53d4ccfd) **HandsInteractionChannels** : Channels to trace when trying to interact using hands

* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **HandsInteractionOcclusion** : When tracing for grab interaction, select which channels to test for "grab occlusion". If the trace can't reach the object but it's blocked by something else, the grab action won't happen

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bEnableDebug** : Enable debug system

***

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **HandAnimReference_Left** : Left hand AnimInstance pointer

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **HandAnimReference_Right** : Right hand AnimInstance pointer

## Functions

### Components Functions

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/fcb4bce6-09d5-475e-80e7-c205490150c4)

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

### Interactions

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/2acd1f2a-b9c7-453e-bc09-56255e00ed1e)

* v͟o͟i͟d͟ **TraceGrabInteraction** : Main function to use for grab interaction. Select which hand to use
* v͟o͟i͟d͟ **EndGrabInteraction** : Main function to end any grab interaction with a specific hand
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **HandIsInteracting** : Returns true if the specified hand is currently interacting with any actor
* ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) **GetHandInteractingData** : Returns the Interaction Component currently associated with the selected hand, the one responsible for the current interaction event so its owner would be the interacting actor

### Climbing

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/a8662df0-8d01-48b1-a27f-20fcd15c3e18)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **GetCanClimb** : Returns true if this character currently has the ability to climb
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **GetCanClimb** : Returns true if the character is currently climbing something
* v͟o͟i͟d͟ **SetHandClimbing** : Set a specified hand into climbing mode, which will affect movement mode too

### PhysicsHands

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/6a1a807f-6d97-4fd0-9ec3-075997974ba2)

* v͟o͟i͟d͟ **GetHandPhysicsComponents** : Returns all the components responsable for the specified hand's physics simulation
* v͟o͟i͟d͟ **EnablePhysicsHand** : Enables PhysicsHand Simulation
* v͟o͟i͟d͟ **DisablePhysicsHand** : Disables PhysicsHand Simulation
* v͟o͟i͟d͟ **ResetPhysicsHand** : Resets PhysicsHand Simulation (disable and then enable)
* v͟o͟i͟d͟ **HandPhysicsAttachment** : Main function used to attach any PrimitiveComponent simulating physics to the specified hand if it's free

### Utility

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/0ba4dc05-31fe-4888-b75a-6816f5655018)

* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **GetMovementInputBasedOnHMD** (DisplayName = "Get Forward Vector Based On HMD") : Utility to get Movement Input (usually with thumbsticks) based on the direction the HMD is facing

### HandAnimations

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/172c1a4a-a84e-42d0-9d0f-b160a3d65a9d)

* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetHandAnimInstance** : Returns the AnimInstance of the specified hand. AnimInstance class must derive from "UVRPB_HandsAnimInstance"

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **IsValidHandAnimInstance** : Returns if AnimInstance is a valid UVRPB_HandsAnimInstance

* v͟o͟i͟d͟ **EditPoseValueByTag** : Edit pose value using tags as specifying method ([UVRPB_HandsAnimInstance](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/UVRPB_HandsAnimInstance))

* v͟o͟i͟d͟ **EditPoseValuesByTag** : Edit multiple pose values using tags as specifying method ([UVRPB_HandsAnimInstance](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/UVRPB_HandsAnimInstance))

* v͟o͟i͟d͟ **SetMirrorHandEnabled** : Set mirror hand enabled. This will prevent you from having to create the same animation for both hands ([UVRPB_HandsAnimInstance](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/UVRPB_HandsAnimInstance))

* v͟o͟i͟d͟ **ClearAllPoseValues** : Set all pose values to default ([UVRPB_HandsAnimInstance](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/UVRPB_HandsAnimInstance))

* v͟o͟i͟d͟ **SetFingersProximityTraceEnabled** : Enable or disable finger proximity collision (ControlRig)

* v͟o͟i͟d͟ **SetIndexIKEnabled** : Enable or disable IndexIK for this hand (ControlRig)

* v͟o͟i͟d͟ **UpdateIndexIKTarget** : Update IndexIK target, must specify which hand (ControlRig)

## BlueprintAssignable

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f16c0d36-5026-4025-96da-99e9972f41b6)

* **OnHandGrab** : Called when grabbing something (FOnHandGrab, ![Icon_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/718719d9-51d5-4fec-a96a-13fb5876ab6b) Hand, ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) InteractionData)
* **OnHandGrabEnd** : Called when releasing something (FOnHandGrabEnd, ![Icon_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/718719d9-51d5-4fec-a96a-13fb5876ab6b) Hand, ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) InteractionData)