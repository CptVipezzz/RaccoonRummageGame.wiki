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
 
