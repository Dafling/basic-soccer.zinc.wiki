Welcome to the basic-soccer.zinc wiki!

#### Know your soccer inside-out
* Abilities, Ball, hero stats
* Physics - C, flag formulas
* group/force enum cases
* Flag show/hide cases
* inv: V_Anim, Set_Ball_Owner, Ball_Timer_Actions, Timer_Interval_01_Actions
* Gameplay constants

#### Stats
* Setting Ball values in abilities: VZ, IsInAir, Direction, Speed, CantInteractTime, Height (for C)
* hero - IsInAir, VZ, SlowDownTime, CantHoldBall

#### Gameplay research
* `Ball.DefaultHeight` inv - 10 or 12
* `Flag.hide()` in Set_Ball_Owner() - premature hiding
* `Flag_Move()` in Vertical_Animations() - why isn't flag stationary once set?

### Globals usage

* **Flag** (outside host library)

1. `Flag_Move()` function definition in Core lib
1. `Flag_Move()` **(?)** at the end of Vertical_Animations(), to predict ball landing location
1. `Flag.hide()` **(?)** in Set_Ball_Owner() when a hero is about to get a ball
1. `Flag.hide()` in Vertical_Animations(), when ball stops bouncing and rests on ground
1. `Flag.show()` in X_Actions(), C_Actions()

***

* **TeamHeroes**

`public group array TeamHeroes`

1. `TeamHeroes[1].addUnit(u)` in Hero construct
1. `GroupAddGroup(TeamHeroes[1], g)` in Jump_Periodic_Actions(), to loop through group g

***

* **Heroes**

`public Hero array Heroes`

1. `Heroes[pid] = this` in Hero construct
1. `return GetFilterUnit() == Heroes[pid].getHandle()` in IsFilterUnitHero()
1. `return Heroes[pid]` in unit.getHero() and player.getHero()

### Constants

* **G**

`public constant real G = 2.3`

1. `if Ball.Vz.abs() < G*5.0` In Vertical_Animations(), Ball.Vz check (continue bouncing or settle on ground)
1. `Ball.Vz -= G` In Vertical_Animations(), Ball.Vz update
1. `h.Vz -= G` In Jump_Periodic_Actions(), h.Vz update
1. `let speed = 10 * G * dist * 0.5 / Ball.Vz` In C_Actions(), C speed calculation
1. `let dist = 0.1*v*(Vz+SquareRoot(Vz*Vz+2*G*h))/G` In Flag_Move(), Flag position calculation

***

* **GROUND_HIT_FACTOR**

`constant real GROUND_HIT_FACTOR = 50`

1. `Ball.ReduceSpeedBy(GROUND_HIT_FACTOR)` in Vertical_Animations()

***

* **GROUND_FRICTION_FACTOR**

`constant real GROUND_FRICTION_FACTOR = 10`

1. `Ball.ReduceSpeedBy(GROUND_FRICTION_FACTOR)` in Ball_Periodic_Actions()

#### Abilities comparison

* Speed: Z, V+Z - 522; X - 362; C - 0-522
* Vertical speed: Z, V+Z - 0; X - 200; C - 300
* Ball.IsInAir = true for V+Z, X, C
* V sets vertical speed of hero to 150 or 200, h.IsInAir = true
* Ball.Direction: V+Z - hero facing; X, C - Ball to spell target
* Ball.CantInteractTime - 0.7 seconds for V+Z, X, C
* Hero.CantHoldBall time - 1.0 seconds for all _kicking_ abilities
* Additionally C resets Ball height to 10
* C will not work in air; V will not work in air or if SlowDownTime has not passed

#### Coding
* Players_Update_Speed() - inv funcless implementation
* Ball_ReduceSpeedBy() inv
* sliding, heading implementation
* naming & order of funcs & vars
* canUnitGetHeadBall(Hero h) instead of unit
* zinc arrays TeamHeroes and Heroes (zinc)
* IsFilterUnitHero null check (zinc)
* StdLib (zinc)
* static'ization of Ball and Flag libs (zinc)
* switch code in AbilityCast() (wurst)
* loc -> pos, real -> angle in ability handlers (wurst)

#### Flag position, C speed formulae

#### Gameplay Constants

**Note**: many of the values in game are _per 0.1 seconds_, such as gravity and vertical speed. Here they have been extrapolated to _per 1.0 second_.

* `Gravity = 230` - That is, 230 units of length per second squared. The in-game value of "G" is 2.3 per 0.1 seconds
* `Player speed w/o ball = 290`
* `Player speed with ball = 200`
* `Ball horizontal speed decrease upon hitting ground = 50`
* `Ground friction deceleration = 100` - Is applied when ball is moving on-ground
* `Can't hold ball time after losing ball = 1.5 sec`
* `Can't hold ball time after shooting ball = 1.0 sec`
* `Ball immune timer = 0.7 sec` - This is the time when ball does not respond to interaction after having been hit (for all players)
* `Get ball, heading, sliding range = 100`
* `Ball vertical speed decrease when hitting ground (percentage) = 40 %`
* `Distance between ball owner and ball = 50`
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