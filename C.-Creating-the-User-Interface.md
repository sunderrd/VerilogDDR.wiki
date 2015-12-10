Once the VGA was working, it was quite simple to get a basic layout of the DDR board.  Knowing that it paints a pixel in a column left to write in a given row and then moves to the row beneath it, we were able to keep track of what x-coordinate pixel and y-coordinate row it was currently at.  Using these two parameters for x and y, we could test to see if we were currently on an object we wanted to paint a different color than the background.  The easiest shape then to make was rectangles. We tried to base the box location on the DDR screen below:

![DDR Layout](http://camelot-hobbies.com/Image/covers/ddrmax-dance-dance-revolution/ddrmax-dance-dance-revolution-image210996.jpg)

Instead of the arrows at the top of the screen, we personally preferred the boxes at the bottom of the screen and to have the notes scroll down on the screen into those boxes.  There were some difficulties in displaying these boxes.  We wanted to create an outline of the box instead of just a filled in rectangle, but creating that took a few trial and errors before looking "professional".  I then copied that exact code to the other three boxes, and the FPGA would no longer display anything on the screen.  This issue took a decent amount of time to solve because I couldn't see anything wrong because nothing was displaying.  

Finally, we had the user interface completed with the four notes related to the four push-buttons on the FPGA in the proper position.  With this UI done, we could focus on creating levels and the interactiveness we wanted when we first set out on this project.  The finished DDR playing screen is below.  It is basic, but gets the job done.

![Finished DDR display](https://i.imgur.com/I3Id7uH.jpg)

Below is a picture I enjoyed that happened when I messed up the X, Y parameters for creating the outline of the box.  It shows the progress we were trying to make, and will hopefully bring a laugh.

![In-progress DDR UI](https://i.imgur.com/Co0FtXk.jpg)