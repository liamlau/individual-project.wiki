The `Canvas` service handles all of the drawing on the HTML Canvas on the algorithm animation page. This is implemented as a service to allow different components around the application to use dependency injection and ask it to redraw with new information whenever is needed.

The only method used by other services and components is the redraw method, with takes an argument of a `Step`. With this step, the `Canvas` service then:
- gets the dimensions of the Canvas element
- calculates the size of preferences (to make sure everything will fit on screen)
- calculates the position of all agents on the Canvas element
- calculates and draws all lines defined (draw lines first so they are underneath the agents)
- draw left hand side circles
- draw right hand side circles
- draw hospital capacity (if applicable)
- draw all preferences OR relevant preferences
- draw border around `currentlySelectedAgents`

This is the "redrawing" that happens at each step, and as Canvas handles bitmap, this is just pixels, not Objects, so it is efficient to do this redrawing. 