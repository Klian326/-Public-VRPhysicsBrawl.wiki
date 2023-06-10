Parent: [UCharacterMovementComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/GameFramework/UCharacterMovementComponent/)

***

Custom movement component used for VR syncing between capsule and HMD.

## Properties

* ![Icon_Array_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/12c6efea-7a87-4a20-8299-ad8b08fe170a) **HeadTraceChannels**: Set of channels to trace when changing the character's height, if any collision is detected, it will prevent the head to clip into any obstacle placed upon it
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bCanClimb**: This is a general switch to enable or disable the climbing mechaninc
* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **ClimbingInterpSpeed**: Speed which the system will interpolate the character's current location to the target location provided by any climbing hand
* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **InWaterHeightPercentage**: How much of the capsule (in height) should stay inside water when swimming on the surface

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/fbafbd35-fb7e-4f07-9eca-052b07a789d7)

## Functions

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **GetCanClimb** : Return if the character can Climb, climbing system can be enabled or disabled by using "SetClimbingEnabled"
* v͟o͟i͟d͟ **SetClimbingEnabled** : Enables or disables the ability to climb. If this is turned off while the character is climbing, all hands will be detached and the character will fall
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **IsClimbing** : Return if the character IS CURRENTLY climbing
* ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) **GetClimbingComponent** : Return the SceneComponent which the selected climbing hand is attached to
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **IsCustomMovementMode** : Return true if the current movement mode is set to "CustomMode" and its custom value matches the given input ( 0 = Climbing)
* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **SetClimbingHand** : Set Climbing hand, this function will put the character into CustomMovement mode and it will select Climbing as custom value. You'll need to specify which component the character is climbing and which bone it's using.
* v͟o͟i͟d͟ **EndClimbingHand** : Ends the climbing action for any given hand

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/611e4208-35c3-426f-afc6-5960d7327adb)
