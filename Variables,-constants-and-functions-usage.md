#### Updates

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

* **h.SlowDownTimer** (previously udg_HeroSlidingWait array)

`timer SlowDownTimer = null;` in class Hero; this is the time when hero's move speed is greatly reduced after C or sliding

1. slowDown, stopSlowDown and dispossess methods in Hero class
1. Hero.getByExpiredTimer() method
1. `h.dispossess(0)` in Z_Actions(), X_Actions()
1. `h.dispossess(1.0)` in C_Actions()
1. `h.dispossess(0)` in Get_Ball(), in case Ball.Owner is not nil
1. `if (!Per_001_Execution && h.SlowDownTimer == null)` **(?)** in Set_Ball_Owner() - final check before running Get_Ball()
1. `if (h.IsInAir || h.SlowDownTimer != null)` in V_Actions(), for ensuring that V jump can be performed

***

* **h.CantHoldBallTimer** (previously udg_CantHoldBall array)

`timer CantHoldBallTimer = null;` in class Hero, this is the time when hero can't get ball after being dispossessed or after kicking the ball

1. disableInteraction, enableInteraction methods in class Hero
1. Hero.getByExpiredTimer(), an auxiliary method to obtain Hero handle
1. `h.disableInteraction(1.4);` in Get_Ball(), when Hero h is dispossessed
1. `h.disableInteraction(CANT_HOLD_BALL_TIME);` in Z_Actions(), X_Actions() and C_Actions(), i.e. slow down the hero that just kicked the ball for 1 second
1. `boolean b2 = h.CantHoldBallTimer == null;` in CanUnitGetBall(u), this is one of the requirements for getting ball

***

* **Hero.Tallness** (previously udg_HeroHeight)

`static int Tallness = 100` in class Hero

1. `let b4 = (ball_h >= unit_h) and (ball_h <= unit_h + Hero.Tallness)` in CanUnitGetBall(), one of the checks

* **h.IsInAir**

`boolean IsInAir = false;` in class Hero

1. `boolean b1 = h.IsInAir;` in CanUnitHeadBall(unit u)
1. `if ( h.IsInAir ) {` in Jump_Periodic_Actions(), the main check
1. `h.IsInAir = false;`, stopping vertical movement of hero
1. `if (h.IsInAir) {`, V+Z branching in Z_Actions()
1. `if (h.IsInAir || !h.isOwner())` in C_Actions()
1. `if (h.IsInAir || h.SlowDownTimer != null)` in V_Actions()
1. `h.IsInAir = true;` in V_Actions()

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

### Ball-related

* **Ball.CantInteractTimer** (formerly udg_BallImmuneTimer)

`static timer CantInteractTimer = null;`

1. in `Ball.enableInteraction()`, `Ball.disableInteraction(real time)`
1. `boolean b1 = Ball.CantInteractTimer == null;` one of the checks in CanUnitGetBall(u)
1. `Ball.disableInteraction(0.7);` in Shot_Common_Actions()

* **Ball.DefaultHeight**

`static real DefaultHeight  = 10.0;`

1. `Ball.setHeight(Ball.DefaultHeight);` in `Ball.resetHeight()` method
1. `Ball.setHeight( Ball.Owner.getHeight() + Ball.DefaultHeight );` in Ball_PlaceInFrontOfOwner()
1. `boolean b2 = Ball.getHeight() <= Ball.DefaultHeight;` in Vertical_Animations() one of the checks for "Ball hits ground" event
1. `Ball.resetHeight();` in Vertical_Animations(), when ball hits ground
1. `Ball.resetHeight();` in C_Actions()

* **Ball.MinimumSpeed**

`static real MinimumSpeed   = 1.0;`

1. `SetUnitMoveSpeed(BALL, RMaxBJ(Ball.MinimumSpeed, RMinBJ(speed, 522)));` in Ball.setSpeed() method
1. `if ( v > Ball.MinimumSpeed ) {` in Flag_Move(), the check for relocating flag
1. `if ( Ball.getSpeed() <= Ball.MinimumSpeed ) {` in Horizontal_Animations(), the check for stopping the ball

* **Ball.Direction**

`static real Direction = 0.0;`

1. `Flag.setLoc( PolarProjectionBJ( Ball.getLoc(), dist, Ball.Direction) );` in Flag_Move()
1. `location loc_ball_new = PolarProjectionBJ( Ball.getLoc(), 100, Ball.Direction);` in Horizontal_Animations()
1. `Ball.Direction = Ball.Owner.getFacing();` in Z_Actions(), V+Z branch
1. `Ball.Direction = AngleBetweenPoints( Ball.getLoc(), loc_target );` in X_Actions() and C_Actions()

* **Ball.Owner**

`static Hero Owner = 0;`

1. `return GetOwningPlayer( Ball.Owner.getHandle() );` in `Ball.getOwner()` method
1. `return this == Ball.Owner;` in `isOwner()` method of Hero class
1. `Ball.Owner = 0;` in dispossess method of class Hero
1. `if ( Ball.Owner != 0 ) {` check in Get_Ball(), actions for dispossessing the former owner
1. `Ball.Owner = h;`, setting ball owner in Get_Ball()
1. `boolean b3 = !h.isOwner();`, a check in CanUnitGetBall(u)
1. `boolean b5 = IsUnitEnemy(u, Ball.getOwner());`, a check in CanUnitGetBall(u)
1. `if ( Ball.Owner == 0 ) {` the main check in Ball_Periodic_Actions()
1. `if ( !h.isOwner() )`, the check in Z_Actions(), X_Actions(), C_Actions(), V_Actions()
1. Multiple uses throughout the map, such as for calling Hero class methods

* **Ball.IsInAir**

`static boolean IsInAir = false;`

1. `if ( Ball.IsInAir )`, branching in Ball_Periodic_Actions(), before launching Vertical_Animations()
1. `Ball.IsInAir = false;` in Vertical_Animations(), to stop vertical movement of the ball
1. `Ball.IsInAir = true;` in Z_Actions(), X_Actions(), C_Actions()