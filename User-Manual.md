

# Run

Form a command-line Terminal, just type:

```
./SDIF-Edit /<path-to-file>/<filename>.sdif
```

# Step 1 — Select data in the file

<img src="./images/matrix-selection.jpg" width="400pt" align="right">

In SDIF format, data is organized into matrix streams, encapsulated in frames. Each frame is determined by a type and a date, and contains one or more data matrices. A stream is a succession of frames of the same type representing the evolution of a certain number of description parameters over time. 
An SDIF file can contain several data streams. These are in principle identified by a Stream ID (it can however happen to find several streams, i.e. series of frames of different types, with the same streamID).

SDIF-Edit considers for data visualization the evolution of an SDIF matrix over time. A first step therefore consists of viewing the "map" of the SDIF file in order to select the type of matrix desired.


When the application is opened, a window proposes the different streams and matrices listed in the opened SDIF file (Note that it often happens that only one matrix stream is contained in the file.)
Choose a matrix with the up and down arrows or with the mouse, validate the selection (select or Enter button).

It is then possible to return to this menu at any time to select another matrix (see part 3 - Viewer Controls).

# Step 2 — View the data

<img src="./images/sdifedit.png" width="600pt">


***

### User Interface Controls

#### Top area:

The **File Map** button returns you to the matrix selection window (see Step 1). 

_Note: any changes made to the data will be lost if you do not save before leaving the current matrix._

The button **Save** saves the modifications carried out on the matrix during visualization.

A text label identifies the data indicating the SDIF signature and the name of the displayed matrix. 

The **ViewPoints** button opens a custom viewpoint management window (see Views).

The **Init view** button resets the camera to its initial position.

***

#### Right-hand area

##### SETTINGS Zone

The **Settings +/-** button is used to display/hide the "settings" area of the interface.

This part of the interface contains the commands for viewing/browsing in the data:
  - **Speed:** determines the speed at which the camera moves (see Movements).
  - **Moving Mode:** determines the movement mode (absolute / "free" / or centered on a point) (see Movements).
  - **_xxx_ Scale:** adjust the scales of the various parameters and time (see Scaling).
  - **Color:**: opens a color adjustment window (see part 6.2 - Colors). 
  - **Grid/Lines:** choose to observe the data in the form of a grid or a series of curves.
  - **Audio:** opens the audio options management window -- currently nor working :(

##### EDIT Zone

The **Edit +/-** button is used to display/hide the "Edit" area of the interface.

This part of the interface contains the commands for editing data. The editing parameters offer the possibility to determine an editing area around a given point, to choose an editing precision, as well as the editing modes and profiles (see Editing).

#### Bottom area (right to left)

The _field_ buttons at the right allow you to choose, among the fields of the SDIF matrix (or columns), the one you wish to observe (ordinate representation) and on which the editing operations will be carried out (see Description parameters). They also indicate the values of all fields for a given point.

The _Current point info_ zone gives the position (time and number of the element, i.e. line number in the SDIF matrix) of the selected point (see Data visualization).

The **2D View** button opens a window for viewing the data in two cross-sections (see Cross views) at the selected point in the data.

The **Sonagram** button opens a window for viewing the data as a sonogram (see Sonogram).

The "scroller" of reduction in x makes it possible to lighten the visualization by reducing the number the elements.

The "X-Parameter" button is used to select one of the data fields as the abscissa for data observation (see part 4.1 - Description parameters). By default, we observe the data with lines (elements) of the matrix in this dimension.

The "Time Selection" part allows you to select a more or less precise time zone from the data set and to move it (see part 6.3 - Time selection).


### Data visualization area

The main part of the SDIF-Edit window is dedicated to 3D data visualization. 
The navigation in this part is done using the keys of the keyboard or the mouse according to detailed modalities in the next section.

<img src="./images/ptselec.jpg" align="right">

It is important to note the possibility of selecting a point, by clicking on it with the mouse. This point is then represented by a white sphere (see Figure). It can then be moved through the data using the **CTRL key + the directional arrows**. The **up** and **down** keys move it in the SDIF frames, i.e. in time; the **left** and **right** keys move it orthogonally, i.e. through the different elements of the same frame.

The values of the various fields of the description for this point and its position are indicated on the interface. It will be the center of the data area to be edited (see section Editing), and used as a reference for cross-sectional views (see Cross-views), and moves (see Movements).


***

***
