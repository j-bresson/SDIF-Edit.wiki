
<img src="./images/matrix-selection.jpg" width="400pt" align="right" alt="Presentation of the \"file map\" for matrix selection">

In SDIF format, data is organized into matrix streams, encapsulated in frames. Each frame is determined by a type and a date, and contains one or more data matrices. A stream is a succession of frames of the same type representing the evolution of a certain number of description parameters over time. 
An SDIF file can contain several data streams. These are in principle identified by a Stream ID (it can however happen to find several streams, i.e. series of frames of different types, with the same streamID).

SDIF-Edit considers for data visualization the evolution of an SDIF matrix over time. A first step therefore consists of viewing the "map" of the SDIF file in order to select the type of matrix desired.


When the application is opened, a window proposes the different streams and matrices listed in the opened SDIF file (Note that it often happens that only one matrix stream is contained in the file.)
Choose a matrix with the **up** and **down** arrows or with the mouse, validate the selection (select or **Enter** button).

It is then possible to return to this menu at any time to select another matrix (see [Viewer Controls](https://github.com/j-bresson/SDIF-Edit/wiki/3:-Step-2-%E2%80%93-View-the-data#top-area)).

