Welcome to the basic-soccer.zinc wiki!

#### Coding
* incorporate h.init() into h.create()
* Players_Update_Speed() - inv funcless implementation
* Ball_ReduceSpeedBy() inv
* sliding, heading implementation
* naming & order of funcs & vars
* not yet explored vJass, Zinc features

#### Know your soccer inside-out
* Abilities, Ball, hero stats
* Physics - C, flag formulas
* group/force enum cases
* Flag show/hide cases
* inv: V_Anim, Set_Ball_Owner, Ball_Timer_Actions, Timer_Interval_01_Actions
* Ball_DefaultHeight inv
* Gameplay constants

#### Stats
Setting Ball values in abilities: VZ, IsInAir, Direction, Speed, ImmuneTimer, Height (for C)

hero - IsInAir, VZ, SlowDownTime, CantHoldBall

#### Flag position formula



#### Gameplay Constants

**Note**: many of the values in game are _per 0.1 seconds_, such as gravity and vertical speed. Here they have been extrapolated to _per 1.0 second_.

* `Gravity = 230` - That is, 230 units of length per second squared. The in-game value of "G" is 2.3 per 0.1 seconds
* `Player speed w/o ball = 290`
* `Player speed with ball = 200`
* Ball horizontal speed decrease upon hitting ground = 50
* `Ground friction deceleration = 100` - Is applied when ball is moving on-ground
* Can't hold ball time after losing ball = 1.5 sec
* Can't hold ball time after shooting ball = 1.0 sec
* `Ball immune timer = 0.7 sec` - This is the time when ball does not respond to interaction after having been hit (for all players)
* Get ball, heading, sliding range = 100
* Ball vertical speed decrease when hitting ground (percentage) = 40 %
* Distance between ball owner and ball = 50
* `Hero height = 100` - Hero height comes into play when you interact with ball while jumping

**Note**: all speed values below are 'initial speeds'. In-game, they will be reduced quickly due to gravity and ground friction.

* `V+Z speed = 522`
* `Z speed = 522` (note: Z is rapidly slowed due to ground friction)
* `X speed = 362`
* `X vertical speed = 200`
* `C vertical speed = 300`
* `Player speed immediately after C = 145`
* `Slowdown time after C = 1.0 sec`
* `Jump vertical speed with ball = 150`
* `Jump vertical speed w/o ball = 200`