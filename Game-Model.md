![](https://raw.githubusercontent.com/bjucps209/spring2021-team1/main/Game%20Model%20(1).png)

## Enums
### State
- jump
- left
- right
- speedup
- moving

### PowerUp
- immunity
- blowup
- superjump
- coins

### Traffic
- cars
- people
- truck
- potholes

### Lane
- A
- B
- C

## Player
### Variable
- Player: State of the player starts off by moving
- x: integer of the player
- y: integer of the player

### Method
- Player(): constructor of the class that takes State of the player, and also x and y
- SpeedUp(): speeds up the player
- leftLane(): changes to the left lane if available
- rightLane(): changes to the right lane if available
- getCurrentState(): gets which Lane they are at

## Coordinate
### Variable
- x: integer of the player
- y: integer of the player

### Methods
- Coordinate(): constructor that has parameter of x and y
- setX() & setY(): parameter of intx
- getX() & getY(): return intx and inty

## Road
### Variable
- gameOver: checking if its over with bool
- cheatOn: if the cheatmode is on
- player: creating instance of player
- time: integer of the time
- distance: integer of the distance

### Method
- Road(): constructor of the road
- addObjectA(): putting object on lane A with parameter of RoadBlock
- addObjectB(): putting object on lane B with parameter of RoadBlock
- addObjectC(): putting object on lane C with parameter of RoadBlock
- calculateTime(): integer of distance and rate and returns integer of time to calculate the time
- createRoad(): creates a whole road
- save(): save the game
- loading(): loading the game
- getObject(): gets the object that is at the certain x

Jacky reviewed it and she asked about creating the Road, but I explained what it was for. There was no recommendation. 
