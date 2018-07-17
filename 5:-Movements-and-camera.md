

### Movements

"Moving" in the data is essentially done using the keyboard. There are two modes of movement, which can be considered _absolute_ and _relative_ to the selected point. 
You can switch between these modes with the **Moving Mode** button, or by using the **SHIFT** key on the keyboard. 
In both cases, the **page up** and **page down** keys are used to move up and down.

* In the first case — **FREE** — the movement is done with the directional arrows, always according to the reference axes, i.e. according to time with the **up** and **down** keys, and according to the matrix elements with the **left** and **right** keys.

* In **POINT-BASED** mode (centered on the selected point), the **up** and **down** keys move to or away from the point, and the **left** and **right** keys rotate it around. 

_These movements can also be performed in FREE mode if the SHIFT key is pressed and held while moving._

One last feature of the POINT-BASED mode is that the camera follows the movements of the point if it is moved (with CTRL + directional arrows). 

The speed can be set with the **Speed** control of the interface.

At any time, the **Init View** button returns to the initial position.

The direction of the camera can be changed by using the mouse on the viewing area (be careful, this can also be used to select the points...) 
The orientation can be followed thanks to a 2D-referential permanently indicating the temporal direction and those of the abscissa.


### Points of view

Particular points of view can be saved. The "View Points" window opens from the button of the same name.
 
Figure 8. Viewpoints management window.

The View Points window (see Figure 8) presents a list of recorded viewpoints for the matrix being manipulated.
At any time, the Save current view point button is used to record the current view point of the viewer (visualized field, position, scales, orientation). The recording will be effective if a name is given and validated by the OK or Enter button (cancel with Cancel).
A list of points of view is compiled. Select a point of view with the mouse, and use the Go! button or the Enter key to get there. The Remove button, or backspace key, is used to remove the selected viewpoint from the list. 

Viewpoints are saved at the same time as the rest of the data (Save button in the main window), in a separate file with the name of the SDIF file to which they are linked, and the.vpt extension. 
When an SDIF file is moved or exchanged, it will thus be necessary, if it exists, to maintain this.vpt file at its sides so that can be read the points of view which are recorded. 
