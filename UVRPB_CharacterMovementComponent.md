Parent: [UCharacterMovementComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/GameFramework/UCharacterMovementComponent/)

***

Custom movement component used for VR syncing between capsule and HMD.

## PROPERTIES

* **HeadTraceChannels**: Set of channels to trace when changing the character's height, if any collision is detected, it will prevent the head to clip into any obstacle placed upon it
* **bCanClimb**: This is a general switch to enable or disable the climbing mechaninc
* **ClimbingInterpSpeed**: Speed which the system will interpolate the character's current location to the target location provided by any climbing hand
* **InWaterHeightPercentage**: How much of the capsule (in height) should stay inside water when swimming on the surface

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/fbafbd35-fb7e-4f07-9eca-052b07a789d7)

## FUNCTIONS

*
![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/611e4208-35c3-426f-afc6-5960d7327adb)
