# The Rummagable Bin

the Rummagable Bin prefab is the [_InteractableBin_] prefab found within the project. The prefab contains two 'childen' each of which may have there own and is described from top to bottom.
 
![InteractableBinHeirarchy](https://user-images.githubusercontent.com/127725281/236412825-1a7e553a-9da2-4886-b09b-a9be3f119975.png)

* The First child is the 3D model of the bin and all of its relevent 'children'.
* The Second child is a Point Light and is used to indicated to the player whther the object has been previously interacted with or not.

## InteractableBin Object

This object has a single script which have fields that need to be filled once added too a scene in order to function, and should be filled out as shown in the image below.

![InteractableBinInspector](https://user-images.githubusercontent.com/127725281/236413294-695f7797-8f44-488a-9497-9a0bb39c8a13.png)

Fields such as UI Controller require you to drag the relevent object from the scene, in this example it would be the GameUICanvas object. if no such object exist in the scene add it from the prefabs folder.

The Layer field at the top of the Inspector under the [ThirdPersonPlayer] objects name should be set to _Interactable_ via the dropdown menus.

## ObjectInteraction Script

### Manages the functions of the interactable object

![ObjectInteractionScript](https://user-images.githubusercontent.com/127725281/236414052-fdc0b1c9-656d-4c17-ae5d-18f231fb7ee3.png)

* The _Prompt_ field is used to display the entered text to the playe via the prompt UI present on the ThirdPersonPlayer object (this field is depricated and has no function/ the default value is "Press E to Rummage")
* _UI Controller_ requires the GameUICanvas object found in the hierarchy (this field is empty by default)
* _Coin Collection_ requires the ThirdPersonPlayer object found in the hierarchy (this field is empty by default)
* the _Interactable Light_ field requires the Point Light gameobject found as a child of the InteractableBin object within the hierarchy and is used to tell the player if this 'Bin' has already been interacted with



