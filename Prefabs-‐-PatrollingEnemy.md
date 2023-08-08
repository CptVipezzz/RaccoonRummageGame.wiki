# The Patrolling Enemy 

the Patrolling Enemy prefab is the [_PatrollingEnemy_] prefab found within the project and contains (by default) five 'children' and is described from top to bottom below.

![PatrollingEnemyHierarchy](https://github.com/CptVipezzz/RaccoonRummageGame/assets/127725281/ed9800ca-7a24-4126-accb-fa0df28c68fd)

* The first child is the PatrollingEnemyObj this is a stand in for the character model 
* The next four children are all PatrolPoints, each of these points forms the patrol route and can be duplicated moved and then added to the Patrol script found on the previous child.

## PatrollingEnemyObj

This game object has a single script associated which have fields that can be altered to fullfill your particular needs. when changeing the model for the patrolling enemy the script will need to be readded along with the collider.

![PatrollingEnemyInspector](https://github.com/CptVipezzz/RaccoonRummageGame/assets/127725281/09c56b1c-18e3-420e-af1d-00218c27fc67)

Each of the PatrolPoint objects need to be dragged, in the order that you wish the enemy to patrol in, into the PatrolSpots field int he inspector. 

## Patrol Script

### Moves the the enemy game object between each of the assigned patrol points in sequence

![PatrollingEnemyScript](https://github.com/CptVipezzz/RaccoonRummageGame/assets/127725281/e913764e-4955-45e3-8ffd-bfe312c69a1b)

* the _MoveSpeed_ field dictates the speed at which the enemy moves between each of the patrol points (this field is 10 by default)
* _StartWaitTime_ field dictates how long the enemy waits at each patrol point before contiuing to the next in the sequence (this field is 3 by default)
* _RotSpeed_ field is for tuning the speed at which the object rotates to face the next patrolpoint (this field is 2 by default)
= _PatrolSpots_ is an array of all the relevent patrol points, the number of points can be added too or subtracted from via the drop down (this field has four PatrolPoints by default)