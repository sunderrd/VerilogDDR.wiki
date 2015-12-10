Once the VGA was working, it was quite simple to get a basic layout of the DDR board.  Knowing that it paints a pixel in a column left to write in a given row and then moves to the row beneath it, we were able to keep track of what x-coordinate pixel and y-coordinate row it was currently at.  Using these two parameters for x and y, we could test to see if we were currently on an object we wanted to paint a different color than the background.  The easiest shape then to make was rectangles. We tried to base the box location on the DDR screen below:

![DDR Layout](http://camelot-hobbies.com/Image/covers/ddrmax-dance-dance-revolution/ddrmax-dance-dance-revolution-image210996.jpg)

Instead of the arrows at the top of the screen, we personally preferred the boxes at the bottom of the screen and to have the notes scroll down on the screen into those boxes.  There were some difficulties in displaying these boxes.  We wanted to create an outline of the box instead of just a filled in rectangle, but creating that took a few trial and errors before looking "professional".  I then copied that exact code to the other three boxes, and the FPGA would no longer display anything on the screen.  This issue took a decent amount of time to solve because I couldn't see anything wrong because nothing was displaying.  

Finally, we had the user interface completed with the four notes related to the four push-buttons on the FPGA in the proper position.  With this UI done, we could focus on creating levels and the interactiveness we wanted when we first set out on this project.  The finished DDR playing screen is below.  It is basic, but gets the job done.

![Finished DDR display](https://i.imgur.com/I3Id7uH.jpg)

Below is a picture I enjoyed that happened when I messed up the X, Y parameters for creating the outline of the box.  It shows the progress we were trying to make, and will hopefully bring a laugh.

![In-progress DDR UI](https://i.imgur.com/Co0FtXk.jpg)

    /* --GRAPHICS MODULE--
     * Directs graphics to screen from positions
     * Does so by setting colors for notes
     * 1024 rows
     * 1280 columns
     */
    module graphics(posX, posY, posL, posU, posD, posR, VGA_R, VGA_B, VGA_G);
    input [30:0] posX, posY; //values for position of screen being painted (cursor) provided by vga controller
    input [30:0] posL, posU, posD, posR; //vertical positions of four notes (one each column) provided by gameplay module
    output [7:0] VGA_R, VGA_B, VGA_G;

    reg [7:0] VGA_R, VGA_B, VGA_G;
    wire noteL, noteU, noteD, noteR; //"boolean" for whether cursor is on each note
    wire tarL, tarU, tarD, tarR; //"boolean" for whether cursor is on each target frame
    wire onScreen;

    parameter 	sizeX = 216,
				sizeY = 384;
    parameter	centerL = 240,
				centerU = 720,
				centerD = 1200,
				centerR = 1680;
    parameter 	frameBottom = 1080;

    //--Assign note booleans values--//
    assign noteL = (((posX > 95) && (posX < 205)) && ((posY > 845) && (posY < 855))) || 
					(((posX > 95) && (posX < 105)) && ((posY > 845) && (posY < 955))) || 
					(((posX > 195) && (posX < 205)) && ((posY > 845) && (posY < 955))) ||
					(((posX > 95) && (posX < 205)) && ((posY > 945) && (posY < 955)));
    assign noteU = (((posX > 295) && (posX < 405)) && ((posY > 845) && (posY < 855))) || 
					(((posX > 295) && (posX < 305)) && ((posY > 845) && (posY < 955))) || 
					(((posX > 395) && (posX < 405)) && ((posY > 845) && (posY < 955))) ||
					(((posX > 295) && (posX < 405)) && ((posY > 945) && (posY < 955)));
    assign noteD = (((posX > 495) && (posX < 605)) && ((posY > 845) && (posY < 855))) || 
					(((posX > 495) && (posX < 505)) && ((posY > 845) && (posY < 955))) || 
					(((posX > 595) && (posX < 605)) && ((posY > 845) && (posY < 955))) ||
					(((posX > 495) && (posX < 605)) && ((posY > 945) && (posY < 955)));				
    assign noteR = (((posX > 695) && (posX < 805)) && ((posY > 845) && (posY < 855))) || 
					(((posX > 695) && (posX < 705)) && ((posY > 845) && (posY < 955))) || 
					(((posX > 795) && (posX < 805)) && ((posY > 845) && (posY < 955))) ||
					(((posX > 695) && (posX < 805)) && ((posY > 945) && (posY < 955)));
    //assign noteD = (posX > 500) && (posX < 600) && (posY > 850) && (posY < 950);
    //assign noteR = (posX > 700) && (posX < 800) && (posY > 850) && (posY < 950);

    assign onScreen = (posX < 1280)&&(posY < 1280);
    //--End--//

    //--Color picture on notes--//
    always@(*) begin
	if (noteL && onScreen) begin
		VGA_R = 8'd255;
		VGA_G = 8'd0;
		VGA_B = 8'd0;
	end else if (noteU && onScreen) begin
		VGA_R = 8'd0;
		VGA_G = 8'd255;
		VGA_B = 8'd0;
	end else if (noteD && onScreen) begin
		VGA_R = 8'd0;
		VGA_G = 8'd0;
		VGA_B = 8'd255;
	end else if (noteR && onScreen) begin
		VGA_R = 8'd0;
		VGA_G = 8'd255;
		VGA_B = 8'd255;
	end else if (onScreen) begin
		VGA_R = 8'd255;
		VGA_G = 8'd255;
		VGA_B = 8'd240;
	end else begin
		VGA_R = 8'd0;
		VGA_G = 8'd0;
		VGA_B = 8'd0;
  	end
    end
    //--End--//

    endmodule