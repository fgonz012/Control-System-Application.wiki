Welcome to the **Zalez Controller Design Studio** wiki!

![](https://camo.githubusercontent.com/1ef68895d275e0f6ace146d77aeca8e09142100d/687474703a2f2f692e696d6775722e636f6d2f5a66414c5970752e676966)
**Zalez Controller Design Studio** is a GUI software that is able to simulate different PID controllers on a user-defined plant. Its purpose is to facilitate and expedite PID controller design for engineers. An input system allows the engineer to quickly assess and plot the plant response to various different input signals. The engineer is also able to define changing variables and analyze animations about the system response. Future releases will allow the user to choose plant response goals (maximum overshoot, settling time, etc)  and have the program design a controller based on these goals. Programming is done in Python.


          
          
#**Features**        
              
The **variable controller** feature allows the engineer to see how the response evolves with different controller variables. The figure below shows the response of a DC motor to a PID controller as the integral term changes from 0-100.
![](http://i.imgur.com/ZfALYpu.gif)
_(Open in a new tab to enlarge the figure)_
_________________________________________________________________
The **input system** allows the user to input custom signals for the plant to follow. The figure below shows an electric DC motor response to a train of unit impulses.
![](http://i.imgur.com/rAIbHXx.jpg)
_(Open in a new tab to enlarge the figure)_
_________________________________________________________________
The **controller design system** allows you to set PID constants and set minimum and maximum output values. In the figure below the voltage input to the plant is capped at 6V, the system input and outputs are plotted.
![](http://i.imgur.com/AJBQ51X.jpg)
_(Open in a new tab to enlarge the figure)_