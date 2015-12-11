The fun of games is getting better and better and having something to show for it.  Because of this, we wanted to add a method of keeping score.  The easiest and most effective way of keeping score was to display the score using the seven-segment displays. The method we used to increase the score was to include all 14 segments and a score in the module.  The score was increased remotely by hitting a note correctly.  Using this input into the score module, we could get a digit in the tens-place and the ones-place using Verilog's convenient '/' and '%' operators.  We then were able to use both numbers to display the correct two-digit number on the FPGA.  We only worried about two-digits because no level we planned to create would have a score that would exceed 99, or anything close to that. 

Below is the finished seven-segment display for the score:

![Score on the DE2 board](https://i.imgur.com/i4aKhc3.jpg)

The code for the Seven Segment display of the score is below

    /* --SCORE DISPLAY MODULE--
     * takes current score and outputs to seven segment disPLAY
     * displays throughout whole game
     */
    module score_display(score, HEX0, HEX1);
    input [7:0] score;
    output [6:0] HEX0, HEX1;
    reg [6:0] HEX0, HEX1;
    wire [3:0] i, j;

    assign {i[0], i[1], i[2], i[3]} = score % 10;
    assign {j[0], j[1], j[2], j[3]} = score / 10;

    always@(*)begin
	HEX0[0] = !((i[0] && !i[1] && !i[2]) || (i[0] && !i[3]) || (i[1] && i[2]) || (!i[0] && i[2]) || (!i[0] && !i[1] && !i[3]) || (!i[0] && i[1] && i[3]));
	HEX0[1] = !((!i[0] && !i[1]) || (!i[1] && !i[3]) || (i[0] && !i[2] && i[3]) || (!i[0] && !i[2] && !i[3]) || (!i[0] && i[2] && i[3]));
	HEX0[2] = !((!i[0] && i[3]) || (!i[0] && !i[2]) || (!i[2] && i[3]) || (i[0] && !i[1]) || (i[1] && !i[0]));
	HEX0[3] = !((i[0] && !i[2]) || (i[1] && !i[2] && i[3]) || (!i[0] && !i[1] && !i[3]) || (i[1] && i[2] && !i[3]) ||     (!i[1] && i[2] && i[3]));
	HEX0[4] = !((!i[1] && !i[3]) || (i[0] && i[1]) || (i[0] && i[2]) || (i[2] && !i[3]));
	HEX0[5] = !((!i[2] && !i[3]) || (!i[0] && i[1] && !i[2]) || (i[1] && !i[3]) || (i[0] && !i[1]) || (i[0] && i[2]));
	HEX0[6] = !((!i[0] && i[1] && !i[2]) || (i[0] && i[3]) || (i[0] && !i[1]) || (i[2] && !i[3]) || (!i[1] && i[2]));
    end

    always@(*)begin
	HEX1[0] = !((j[0] && !j[1] && !j[2]) || (j[0] && !j[3]) || (j[1] && j[2]) || (!j[0] && j[2]) || (!j[0] && !j[1] && !j[3]) || (!j[0] && j[1] && j[3]));
	HEX1[1] = !((!j[0] && !j[1]) || (!j[1] && !j[3]) || (j[0] && !j[2] && j[3]) || (!j[0] && !j[2] && !j[3]) || (!j[0]     && j[2] && j[3]));
	HEX1[2] = !((!j[0] && j[3]) || (!j[0] && !j[2]) || (!j[2] && j[3]) || (j[0] && !j[1]) || (j[1] && !j[0]));
	HEX1[3] = !((j[0] && !j[2]) || (j[1] && !j[2] && j[3]) || (!j[0] && !j[1] && !j[3]) || (j[1] && j[2] && !j[3 (!j[1] && j[2] && j[3]));
	HEX1[4] = !((!j[1] && !j[3]) || (j[0] && j[1]) || (j[0] && j[2]) || (j[2] && !j[3]));
	HEX1[5] = !((!j[2] && !j[3]) || (!j[0] && j[1] && !j[2]) || (j[1] && !j[3]) || (j[0] && !j[1]) || (j[0] && j[2]));
	HEX1[6] = !((!j[0] && j[1] && !j[2]) || (j[0] && j[3]) || (j[0] && !j[1]) || (j[2] && !j[3]) || (!j[1] && j[2]));
    end

    endmodule