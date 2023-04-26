# The Player character

The player charecter prefab is [_ThirdPersonPlayer_] prefab found in the project. it contains four 'child' game objects and is describe from top to bottom.
 
![PlayerCharacterHierarchy](https://user-images.githubusercontent.com/127725281/234524806-92a8b4f5-9e55-470a-872b-5845df054718.png)

* The first 'child' is the 3D model and all of its relevent 'children'. 
* The second is the interaction point this is highlighted in the editor via a red sphere infront of the player. It is used to define the area an interactable object needs to be within in order to be interacted with.
* Thirdly is the canvas, this is seperate from the UI canvas as it displays the interact prompt.
* Lastly is the ThirdPersonCamera object, this is the object onto which all the camera settings are applyed and affected and is **not** a camera unto itself.

### the ThirdPersonPlayer Object
this object has three scripts which have fields that need to be filled once added too a scene in order to function and should be filled out as show in the image below.
     
![PlayerCharacterInspector](https://user-images.githubusercontent.com/127725281/234527040-95e20fe3-e707-4586-ab20-a0753af90d78.png)

Fields such as _UI Controller_ require you to drag the relevent object from the scene, in this example it would be the GameUICanvas object.
if no such object exist in the scene add it from the prefabs folder.

## Third Person Control Script

This is the script resonsable for controling the player and the cameras movment.

Below is the ThirdPersonControl script in the inspector with its relevent fields filled in. many of the fields will be prefilled when adding it to the scene from the prefabs folder 
 
![ThirdPersonControlScript](https://user-images.githubusercontent.com/127725281/234529545-3e11389d-d21b-4cd8-9e53-aeb1a0ac0a13.png)

* The _Controller_ field needs the _Character Controller_ component located in the inspector of the ThirdPersonPlayer object (This field should be filled by default).
* The _Cam_ field needs to have a camera from the scene to be added to it, the Main Camera object thats default in all scenes will be fine in this case (this field will be empty by default).
* The _Speed_ field dicates the speed at which the player moves (default for this is six).
* _Turn Speed_ dictates the speed at which the player rotates towards a new direction (default for this is 0.1).  
