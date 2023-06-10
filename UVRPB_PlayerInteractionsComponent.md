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