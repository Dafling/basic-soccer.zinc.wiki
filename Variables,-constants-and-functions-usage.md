#### Updates

* need more `let` in wurst version, drop extra parenthesis  (wurst)
* place Common lib after Globals
* rid of GroupAddGroup() thing in Jump_Periodic_Actions()
* Uniform `h.SlowDownTime <= 0` check (not `==`)
* h.SlowDownTime check before getting ball - can include in CanUnitGetBall() ?

### Functions

* **IsFilterUnitHero**

`public function IsFilterUnitHero() returns boolean`

1. `let g = GetUnitsInRangeOfLocMatching(100, Ball.GetLoc(), Condition(function IsFilterUnitHero))` in Set_Ball_Owner()
1. `let g = GetUnitsInRectMatching(GetPlayableMapRect(), Condition(function IsFilterUnitHero))` in Players_Update_Speed()

***

* **FilterPlayerStatePlaying**

`public function FilterPlayerStatePlaying() returns boolean`

1. `let f = GetPlayersMatching(Condition(function FilterPlayerStatePlaying))` in initActions(), Main lib and Players_Update_CantHoldBall_Value(), Core lib

### Class members

* **h.SlowDownTime** (previously udg_HeroSlidingWait array)

`int SlowDownTime = 0` in class Hero; this is the time when hero's move speed is greatly reduced after C or sliding

1. `if h.SlowDownTime == 0` **(?)** in Set_Ball_Owner() - final check before running Get_Ball()
1. `if h.SlowDownTime == 0` in Players_Update_Speed(), the main check in group loop
1. `h.SlowDownTime = 10` in C_Actions()
1. `if h.IsInAir or h.SlowDownTime > 0` in V_Actions(), for ensuring that V jump can be performed
1. `h.SlowDownTime -= 1` in Players_Update_Speed(), else-branch

***

* **h.CantHoldBall** (previously udg_CantHoldBall array)

`int CantHoldBall = 0` in class Hero, this is the time when hero can't get ball after being dispossessed or after kicking the ball

1. `h.CantHoldBall = 15` in Get_Ball(), when Hero h is dispossessed
1. `h.CantHoldBall = 10` in Shot_Common_Actions(), i.e. slow down the hero that just kicked the ball for 1 second
1. `let b2 = h.CantHoldBall <= 0` in CanUnitGetBall(u), it is one of the requirements for getting ball
1. `h.CantHoldBall = max(0, h.CantHoldBall-1)` in Players_Update_CantHoldBall_Value()

***

* **Hero.Tallness** (previously udg_HeroHeight)

`static int Tallness = 100` in class Hero

1. `let b4 = (ball_h >= unit_h) and (ball_h <= unit_h + Hero.Tallness)` in CanUnitGetBall(), one of the checks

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