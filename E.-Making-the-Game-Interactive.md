Now that the notes were cued at certain intervals, we worked on making the notes appear and then travel down the screen.  This was done simply by a boolean value saying whether or not it was on the screen.  Once a note was on the screen, it appeared in it's respective column and moved towards the targets at a decent speed.  When the note reached the bottom, it would disappear and the boolean value would be changed to false, waiting for a new cue.  This led to a problem that we were interested in fixing with more time on this project.  Because we had a cue for a note in each column, each column could only display one note at a time.  This is not like the original DDR game, that could have several notes per direction/button on the screen at a time.  For the purposes of a simple DDR game, this is not important and only one note per column on the screen is acceptable.

With the notes moving, we had to register hit detection for when the notes were near the targets.  Each note had a variable that kept track of it's Y-position.  We had a set parameter of about 50 pixels in which a point would be registered if the correct button was pressed while the Y-position of the note was within 50 pixels of the target.  With each successful hit, a value of 1 was sent to the score to let it know that the score should be increased by one on the seven segment display.

Some complex problems were encountered with the hit detection that we did not foresee.  If the button was pressed and held down, the score would increase at a phenomenal and unrealistic rate.  This is a huge problem because each note should only increase the score by a max of one IF the note was hit correctly.  We were able to solve this by creating a state machine for each button. There were 3 states: a state where the button is pressed, when the system is waiting to be unpressed, when the button is ready to be pressed.  

We thought that this section could be finished quickly, and the first part initially seemed simple.  We ended up spending quite a bit of time on the implementation of a state machine for the buttons, but were finally able to solve most of the problems related to it.

Below is the code for the Column module that measures hit detection

    /* --COLUMN MODULE--
     * controls each column's note position & scoring
     * outputs pulse when user scores
     */
    module column(clk, rst, frame, cue, done, button, pos, point);
    input clk, rst;
    input cue; //goes high when note should appear in column
    input frame; //pulse when frame changes
    input done;
    input button;
    output [30:0] pos; //position of note in the column
    output point; //pulse when point is earned for this column
    reg [30:0] pos; //current position of note
    reg point;
    reg going;
    wire [31:0] count;
    reg [31:0] timer_max;
    reg [1:0] s, ns; //button states

    parameter   SCREEN_SIZE = 1024, //HERE
            NOTE_SIZE = 80, //HERE
				TARGET = SCREEN_SIZE - NOTE_SIZE - 300,
				MOVE_TIME_LENGTH = 3000;
    parameter	ST = 0,
				GO = 1,
				WAIT = 2;

    //--Button Exectution--//
    always@(posedge clk or negedge rst) begin
	if (rst == 0)
		s <= ST;
	else
		s <= ns;
    end

    always@(*) begin
	case(s)
		ST: begin
			if (!button)
				ns = GO;
			else
				ns = ST;
		end
		GO: ns = WAIT;
		WAIT: begin
			if (button)
				ns = ST;
			else
				ns = WAIT;
		end
	endcase
    end

    always@(posedge clk or negedge rst) begin
	if (rst == 0)
		point <= 0;
	else begin
		if ((s == GO) && (pos > 900) && (pos < 950))
			point <= 1;
		else
			point <= 0;
	end
    end
    //--End--//

    always@(posedge frame or negedge rst) begin
	if (rst == 0)
		pos <= 0;
	else begin
		if (cue)
			pos <= NOTE_SIZE;
		else begin
			if (pos < SCREEN_SIZE && pos > 0)
				pos <= pos + 1;
			else
				pos <= 0;//SCREEN_SIZE + NOTE_SIZE;
		end
	end
    end

    endmodule