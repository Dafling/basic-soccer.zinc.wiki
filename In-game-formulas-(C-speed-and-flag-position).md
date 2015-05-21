#### Flag position formula

The problem here is to calculate the distance to the new flag location. The direction is the same as that of ball.

With distance available, the flag position is determined as follows:

`let pos = Ball.getPos().polarOffset( Ball.Direction, dist )`

##### In-game formula 
`let dist = 0.1*v*(Vz+SquareRoot(Vz*Vz+2*G*h))/G`

##### Input
* Current ball height `let h = Ball.getHeight()`
* Current ball speed (x axis) `let v = Ball.getSpeed()`
* Current ball speed (z axis) `let Vz = Ball.Vz`

##### Calculation
![Flag position calculation](http://i61.tinypic.com/2cagps.gif)

##### Commentary
The distance required to find is equal to ball horizontal speed multiplied by the time it spends in air `Vx*t`.
To find this time, we need to look at z axis and write down the formula for height `h(t)`.

At the end, multiplication by 0.1 takes place because Vx (horizontal speed) is per 1 second while all other values (Vz, G) are per 0.1 seconds. `0.1*v` is Vx (horizontal speed) per 0.1 seconds.

***

#### C speed formula
C speed (i.e. Ball horizontal speed `Vx`) is calculated based on the position clicked on by player.

##### In-game formula 
`let speed = 10 * G * dist * 0.5 / Ball.Vz`

##### Input
* Distance to travel `let dist = DistanceBetweenPoints( Ball.GetLoc(), loc_target )`
* Current ball speed (z axis) `Ball.Vz`

##### Calculation
![C speed calculation](http://i60.tinypic.com/4lkdwp.gif)

##### Commentary
The speed required to find is equal to distance covered in flight divided by the time of flight `Vx = dist/t`. To find this time, we need to look at z axis and write down the formula for height `h(t)`.

The root `t=0` refers to the starting moment of ball flight, and is irrelevant here.

At the end multiplication by 10 takes place to correct for the fact that the actual calculated horizontal speed is per 0.1 seconds.