If you are building an app in Monkey you can begin by defining a class that extends the mojo app. 

To begin, read the monkey manual entry on mojo, if you get to this bit, you are on the right page:

> Mojo functions should not be called until your application's OnCreate method is called. This means you cannot initialize global variables with values returned by mojo functions such as MilliSecs - you must instead initialize such variables in your application's OnCreate method or later.


### OnCreate

### OnUpdate

### OnRender

	Import mojo
	
	'run this app several times to see application state being updated.
	
	Class MyApp Extends App
	
		Field state$
		
		Method OnCreate()
		
			'comment out the following line to reset state
			state=LoadState()
	
	
			If state
				Print "state found - updating state!"
				state=Int( state )+1
			Else
				Print "state not found - creating initial state!"
				state="1"
			Endif
			
			SaveState state
		End
		
		Method OnRender()
			Cls 
			DrawText "state="+state,0,0
		End
		
	End
	
	Function Main()
		New MyApp
	End