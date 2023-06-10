Parent: [UWidgetComponent](https://docs.unrealengine.com/4.27/en-US/API/Runtime/UMG/Components/UWidgetComponent/)

_meta=(BlueprintSpawnableComponent)_
***

ProgressBar component, used to easily create any world space progress bar widget and modify it easily.

## Properties

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/449f6546-5355-43e7-b373-f07fe3b494bc)

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bFollowPlayer** : Progress bar should constantly facing the player?

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bUsePitch** : Should use pitch when facing the player?

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bUseLag** : Use lag to smooth rotation

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **LagSpeed** : Lag speed value

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bHideInactive** : Should hide this progress bar component if it's inactive?

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bStartHidden** : This progress bar should start hidden?

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **InactiveTime** : Inactive time before hiding the progress bar

* ![Icon_Bool](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/e01833b4-e61e-46cc-925f-050b7dc798e7) **bUseFadeVisibility** : Should fade its visibility instead of just toggle it?

* ![Icon_Float](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/594a34a8-a22c-41ee-b735-008ad1d199f9) **FadeTime** : Fade time

## Functions

![image](https://github.com/Klian326/-Public-VRPhysicsBrawl/assets/48155922/92b65fdc-66bf-4798-8831-b4ec2f320882)

* v͟o͟i͟d͟ **SetProgressBarVisibility** : Set progress bar visibility, this will trigger the "inactive" timer if enabled.

* v͟o͟i͟d͟ **EditProgressBarFloat** : Will communicate throught interface [VRPB_WidgetProgressBarInterface](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/UVRPB_WidgetProgressBarInterface) a new progress bar value to the widget class. Can be further customized using GameplayTags (for example if you're using multiple progress bars)

* v͟o͟i͟d͟ **EditProgressBarText** : Will communicate throught blueprint interface [VRPB_WidgetProgressBarInterface](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/UVRPB_WidgetProgressBarInterface) a new text value to the widget class. Can be further customized using GameplayTags (for example if you're using multiple progress bars)

* v͟o͟i͟d͟ **EditProgressBarColor** : Will communicate throught blueprint interface [VRPB_WidgetProgressBarInterface](https://github.com/Klian326/-Public-VRPhysicsBrawl/wiki/UVRPB_WidgetProgressBarInterface) a new color to the widget class. Can be further customized using GameplayTags (for example if you're using multiple progress bars)