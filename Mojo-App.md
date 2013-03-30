If you are building an app in Monkey you can begin by defining a class that extends the mojo app. 

To begin, read the monkey manual entry on mojo, if you get to this bit, you are on the right page:

> Mojo functions should not be called until your application's OnCreate method is called. This means you cannot initialize global variables with values returned by mojo functions such as MilliSecs - you must instead initialize such variables in your application's OnCreate method or later.


## OnCreate

### Do

* Call SetUpdateRate 60 so your game will refresh

### Don't

* Draw anything

## OnUpdate

### Do

* Update user input

### Don't

* Draw anything

## OnRender

### Do

* Draw to the display

### Don't

* Do evil
