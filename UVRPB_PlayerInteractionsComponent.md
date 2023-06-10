Parent: [UActorComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

_meta=(BlueprintSpawnableComponent)_
***

Actor Component used for interaction communications with the player.

## Properties

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bLeftHandInteracting** : Left hand is currently interacting with something?

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bRightHandInteracting** : Right hand is currently interacting with something?

## Functions

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/95e8dc5d-8189-455f-9141-f1e92cc7a4a6)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **GetIsInteractingWithPlayer** : Returns true if the owning actor is held by the player

* v͟o͟i͟d͟ **SetIsInteractingWithHand** : Used notify interaction between player and this Interaction Component

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **GetIsInteractingWithHand** : Returns true if the owning actor is held by the player, with a specific hand

* ![Icon_Array_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/12c6efea-7a87-4a20-8299-ad8b08fe170a) **GetInteractingHands** : Returns all the current player's interacting hands (as enum)

## BlueprintAssignable

Default interaction delegate, called when GrabInteraction happen (FOnGrabInteract, ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) PlayerCharacter, ![Icon_Enum](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/718719d9-51d5-4fec-a96a-13fb5876ab6b) Hand, ![Icon_Pointer](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b0fe1b1f-058f-4395-8100-18552b44ba64) Component, ![Icon_Name](https://github.com/Klian326/UnrealDocResources/assets/48155922/c593a170-f382-41f7-a32d-b4d02c08bcb8) BoneName)

Default interaction delegate, called when this actor is baing released

Default interaction delegate, called when TriggerAction (bool) input happen

Default interaction delegate, called when TriggerAxis (float) input happen


Custom interaction delegate using GameplayTags*/

Custom interaction delegate using GameplayTags and a bool variable

Custom interaction delegate using GameplayTags and an int32 variable

Custom interaction delegate using GameplayTags and a float variable

Custom interaction delegate using GameplayTags and a Vector2D variable

Custom interaction delegate using GameplayTags and a Vector variable

Custom interaction delegate using GameplayTags and a Name variable

Custom interaction delegate using GameplayTags and a string variable

Custom interaction delegate using GameplayTags and a class variable
