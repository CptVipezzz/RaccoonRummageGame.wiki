# The Player Character

The player charecter prefab is [_ThirdPersonPlayer_] prefab found in the project. it contains four 'child' game objects and is describe from top to bottom.
 
![PlayerCharacterHierarchy](https://user-images.githubusercontent.com/127725281/234524806-92a8b4f5-9e55-470a-872b-5845df054718.png)

* The first 'child' is the 3D model and all of its relevent 'children'. 
* The second is the interaction point this is highlighted in the editor via a red sphere infront of the player. It is used to define the area an interactable object needs to be within in order to be interacted with.
* Thirdly is the canvas, this is seperate from the UI canvas as it displays the interact prompt.
* Lastly is the ThirdPersonCamera object, this is the object onto which all the camera settings are applyed and affected and is **not** a camera unto itself.

## ThirdPersonPlayer Object
This object has three scripts which have fields that need to be filled once added too a scene in order to function, and should be filled out as shown in the image below.
     
![PlayerCharacterInspector](https://user-images.githubusercontent.com/127725281/234527040-95e20fe3-e707-4586-ab20-a0753af90d78.png)

Fields such as _UI Controller_ require you to drag the relevent object from the scene, in this example it would be the GameUICanvas object.
if no such object exist in the scene add it from the prefabs folder.

### ThirdPersonPlayerScripts 

### the script that controls the player and camera movment

![ThirdPersonControlScript](https://user-images.githubusercontent.com/127725281/234529545-3e11389d-d21b-4cd8-9e53-aeb1a0ac0a13.png)

* The _Controller_ field needs the _Character Controller_ component located in the inspector of the ThirdPersonPlayer object (This field should be filled by default).
* The _Cam_ field needs to have a camera from the scene to be added to it, the Main Camera object thats default in all scenes will be fine in this case (this field will be empty by default).
* The _Speed_ field dicates the speed at which the player moves (default for this is six).
* _Turn Speed_ dictates the speed at which the player rotates towards a new direction (default for this is 0.1).

### the script used for interacting with interactable objects.

![InteractorScript](https://user-images.githubusercontent.com/127725281/234534311-029a0d74-8b43-4c9f-9f16-2772d500c480.png)

* The _Interaction Point_ field requires the InteractionPoint object found in the hierarchy and works as discribed above, this object dictates the center of the Interaction Point Radius. Changing the position of the InteractionPoint object changes this position (should be filled by default).
* _Interaction Point Radius_ is the radius within which in interactable object can be interacted with this radius is show in the scene as a red wire sphere eminating from the point specified by the _InteractionPoint_ object (default for this is 0.75).
* _Interactable Mask_ is a drop down menu which lsts all of the layer masks and is used to diferencate an interactable object with any other (this filed should read Interactable by default).
* The _Num Found_ field is used for debugging and will display the number a interactable objects currently within the Interaction Point Radius (will be 0 unless an interactable object is within the radius).
* The _Interaction Prompt_UI_ requires the Canvas object found as a child of the ThirdPersonPlayer prefab within the hierarchy, it is used to display the interacction prompt UI (this should be filled by default).

### the script for picking up the items in game.

![CoinCollectionScript](https://user-images.githubusercontent.com/127725281/234540935-34c96fda-aad5-4a77-b381-e85f83494956.png)

* The _UI Controller_ field needs the GameUICanvas from the game scene, the GameUICanvas is a seperate prefab and needs to be added to the scene before adding to the scrpit field (this will be **EMPTY** by default).
* The _Level Max_ field is for the required number of Pickups requred to win [this is temp and subject to change] (is 1 by default).

## Canvas Object
This object has one script with fields that need to be filled once added too a scene in order to function, and should be filled out as shown in the image below.

![CanvasInspector](https://user-images.githubusercontent.com/127725281/234548509-5081559c-73bd-4cec-aaf7-816ed0d9fc6d.png)

### Canvas Scripts

### The script for controling the interaction prompt UI

![InteractionPropt_UIScript](https://user-images.githubusercontent.com/127725281/234549892-29348a3b-84c6-49a7-b54b-651e4f878ae2.png)

* The _Ui Panel_ field requires the Image object found as a child of canvas in the hierarchy (this should be filled by default).
* The _Prompt Text_ field requires the Text(TMP) object that is a child of the previously metioned Image object within the hierarchy (this should be filled by default).
* The _Is Displayed_ box is for debugging only and indicates if the Prompt UI is displaying or not (will fill if the prompt is displayed).

 

