# Software Version List

* Maya version 'Whatever is current'
* Unity version 2021.3.11f1
* Photoshop 'whatever is current'

# Export Settings

## 3D Models

* Export Maya file as **.FBX** when ready for implementation into unity scene
* Scale in Maya is in Centimeters whereas in Unity is in Meters, keep that in mind when scaling your models (1 - 100 scale).

## 3D Animations

* To properly import the animations to FBX for use in Unity the animation needs to be baked into the skeleton, to do this we select all of the joints and select bake simulation in the Key menu.
* Once the animation is baked the controllers are no longer needed and can be deleted.
* To Export the animation, select all of the bone and mesh and in the export selection sub-menu turn on both the "Animation" and "Bake Animation" options while also filling out the correct start and end frames.
* Export as .FBX
* Once placed in unity adjust the scale factor to match that of the model and enable the "loop Time" option if needed.

## 2D Art

* 

## UI 

* To be filled out

## Textures/ Materials

* Materials included in the Maya .fbx files.