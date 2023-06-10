Parent: [UActorComponent](https://docs.unrealengine.com/5.2/en-US/API/Runtime/Engine/Components/UActorComponent/)

***

Parent class for any AnimBlueprint used to handle animations for [AVRPB_PhysicsCharacter](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/AVRPB_PhysicsCharacter)'s hands.

## Properties

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/b4e5ef16-38de-42f0-a2a6-3ee1c82ec7de)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bMirror** : Mirror left hand so you don't need multiple animations

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bFingersProximityTrace** : Should trace proximity collision for fingers (ControlRig)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bIndexIK** : Should use IndexIK for this hand (ControlRig)

* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **L_IndexIKTarget** : Left IndexIK target (ControlRig)

* ![Icon_Vector](https://github.com/Klian326/UnrealDocResources/assets/48155922/33654158-b193-46c8-bccb-c6c97b127bbc) **R_IndexIKTarget** : Right IndexIK target (ControlRig)

## Functions

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/f706644f-9c94-4d1c-a109-0de9414ba373)
![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bd85e028-0d90-48e6-af45-222d8f2ab63a)


* v͟o͟i͟d͟ **EditPoseValueByTag** : Edit value using tags as specifying method. New value is float (script using blueprints)

* v͟o͟i͟d͟ **EditPoseValuesByTag** : Edit multiple values using tags as specifying method. New values are float (script using blueprints)

* v͟o͟i͟d͟ **ClearAllPoseValues** : Set all pose values to default (script using blueprints)

***

* v͟o͟i͟d͟ **SetMirrorHandEnabled** : Set mirror hand enabled. This will prevent you from having to create the same animation for both hands

* v͟o͟i͟d͟ **SetFingersProximityTraceEnabled** : Enable or disable finger proximity collision (ControlRig)

* v͟o͟i͟d͟ **SetIndexIKEnabled** : Enable or disable IndexIK for this hand (ControlRig)

* v͟o͟i͟d͟ **UpdateIndexIKTarget** : Update IndexIK target, must specify which hand (ControlRig)

## BlueprintAssignable

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/d7c1f745-7f1e-41f7-ab6e-6bb3284e7175)

* **OnEditPoseValueByTag** : Called when editing value using tags as specifying method. New value is float (FOnEditPoseValueByTag, ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) NewValue, ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) Tag)
* **OnEditPoseValuesByTag** : Called when edit multiple values using tags as specifying method. New values are float (FOnEditPoseValuesByTag, ![Icon_Struct](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/bad91a16-e7ba-48ba-a37d-26df9e7cb173) NewValues)
* **OnClearAllPoseValues** : Called when set all pose values to default (FOnClearAllPoseValues)

### Examples

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/57d4bd11-5926-4a08-be5b-03380d91ce51)

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/dfc1a74a-b2ad-40ec-9b78-b288013a1833)

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/60b05efe-bb4a-400e-a1bd-b1b92d8e4840)
