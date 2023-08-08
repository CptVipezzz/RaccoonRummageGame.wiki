# The Game UI

the game UI prefab is [_GameUICanvas_] prefab found in the project. it contains four 'child' game objects each of which may have its own set of children and is described from top to bottom.

![GameUICanvasHierarchy](https://user-images.githubusercontent.com/127725281/236406403-7fc9d32d-04d5-4436-83f1-c95be7fc90c6.png)

* The first 'child' is the in game user interface that is displayed while the game is playing.
* the second is the PauseMenu and is by default hidden, this game object is dispalyed when the player presses the [Escape] button.
* Thirdly is the LossScreen and is by default hidden, this object is displayed when the player loses the game.
* Lastly is the WinScreen and is by default hidden, this object is displayed when the player wins the game. 

 
## Canvas Object
This object has one script with fields that need to be filled once added too a scene in order to function, and should be filled out as shown in the image below.

![CanvasInspector](https://user-images.githubusercontent.com/127725281/236401768-539a5792-82ae-4878-8792-efcd2af3a407.png)

Fields such as Score Text require you to drag the relevent object from the scene, in this example it would be the ScoreText object. if no such object exist in the scene add it or its parent object from the prefabs folder.

## UI Controller script

![UIControllerScript](https://github.com/CptVipezzz/RaccoonRummageGame/assets/127725281/cab38d60-6b03-4888-98d9-c618191e9a4b)

* The _Score Text_ field needs the ScoreText object located in the hierarchy as a child of the GameUI which is a child of GameUICanvas (this will be filled out by default)
* The _Timer Text_ field is DEFUNCT (this will be filled out by default)
* The _Stealth Meter_ field needs the StealthMeter object located in the hierarchy as a child of the GameUI which is a child of GameUICanvas (this will be filled out by default)
* The _Final Score Text_ field needs the FinalScoreText object located in the hierarchy as a child of the Panel UI element which is a child of WinScreen which is a child of GameUICanvas (this will be filled out by default)
* The _Final Time Text_ field needs the FinalTimeText object located in the hierarchy as a child of the Panel UI element which is a child of WinScreen which is a child of GameUICanvas (this will be filled out by default)
* _Pop up text_ need the PopUpTxt game object located in the hierarchy as a child of PickUpPop which is a child of PopUps (this will be filled out by default)
* _Pause Menu UI_ needs the PauseMenu UI element found as a child of GameUI which is a child of GameUICanvas (this will be filled out by default)
* _Win Screen UI_ needs the WinScreen UI element found as a child of GameUI which is a child of GameUICanvas (this will be filled out by default)
* _Loss Screen UI_ needs the LossScreen UI element found as a child of GameUI which is a child of GameUICanvas (this will be filled out by default)
* _ClockFace_ needs the ClockImg UI element found as a child of ClockFace which itself is a child of GameUI (this will be filled out by default)
* _Detected_ needs the DetectedImg UI element found as a child of StealthMeter which is itself a child of GameUI (this will be filled out by default)
* _Hidden_ needs the HiddenImg UI element found as a child of StealthMeter which is itself a child of GameUI (this will be filled out by default)
* _Alarm_ needs the AlarmImg UI element found as a child of DetectedPop which itself is a child of PopUps (this will be filled out by default)
* _GameUI_ needs the GameUI object found as a child of the GameUICanvas (this will be filled out by default)
* _PickUpPopUp_ needs the PickUpPopImg UI element which is found as a child of PickUpPop which itself is a child of PopUps (this will be filled out by default)
* _MinimumFoodPopUp_ needs the CanLeavePopImg which is a child of CanLeavePop which itself is a child of PopUps (this will be filled out by default) 
* _Slider_ needs the UIStealthBar which is found as a child of the Stealth meter group which itself is child of GameUI (this will be filled out by default)
* _MaxTime_ is the time the player has to complete the level and is entered in seconds (this is 300 or 5 minuets by default)
* _TimerOn_ is used for debugging and displays if the timer is currently active
* _IsHidden_ is used for debugging and displays if the player character is being "detected"
* _PickUpValue_ is used for debugging and displays the value of the most recent pickup 

