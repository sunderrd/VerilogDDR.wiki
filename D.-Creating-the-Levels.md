This section took a little bit less intuition to complete and a lot more brute force. The way we were able to set up levels was basically keeping track of time and sending different notes at arbitrarily picked intervals.  We used a count variable to keep track of the milliseconds passed in a given level.  We made the max time limit of each level only 30 seconds, or 30,000 ms  and picked various values in between 0-30,000 in which either a noteL, noteU, noteD, or noteR was cued, and the note would then be painted onto the screen.

Once the note was cued at it's proper time, we had the note travel down the screen towards its target, after which it would vanish completely.  This movement will be talked about mostly in the 'Making the game interactive' section.  The actual completion of the levels in which notes would show up was relatively easy and did not take too much time.  We created four different levels, each with unique note variations spread out over a time of 30 seconds.

Below is the code for Level 1, and it shows how and when each note is cued.

    /* --LEVEL 1--
     * sends a single pulse when target should appear
     */
    module level1(clk, rst, left, right, up, down, start, done);
    input clk, rst;
    input start;
    output left, right, up, down;
    output done;
    reg left, right, up, down;
    reg done;
    wire [31:0] count;

    //--Timer Instantiation--//
    reg [31:0] timer_max;
    parameter MAX = 60000; //--> only care about 30 seconds of time before resetting

    always@(*) begin
	if (start == 1)
		timer_max = MAX;
	else
		timer_max = 0;
    end

    frame_timer t1(clk, rst, timer_max, count);
    //--End--//

    always@(posedge clk) begin
    if (rst == 1'b0) begin
        left <= 0;
        right <= 0;
        up <= 0;
        down <= 0;
    end
    else begin
        case (count)
        6000: begin
            left <= 1;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  16000: begin
            left <= 1;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  24000: begin
            left <= 1;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  31000: begin
            left <= 1;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  40000: begin
            left <= 1;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  52000: begin
            left <= 1;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 0;
        end
        8000: begin
            left <= 0;
            right <= 0;
            up <= 1;
            down <= 0;
            done <= 0;
        end
		  16000: begin
            left <= 0;
            right <= 0;
            up <= 1;
            down <= 0;
            done <= 0;
        end
		  26000: begin
            left <= 0;
            right <= 0;
            up <= 1;
            down <= 0;
            done <= 0;
        end
		  36000: begin
            left <= 0;
            right <= 0;
            up <= 1;
            down <= 0;
            done <= 0;
        end
		  48000: begin
            left <= 0;
            right <= 0;
            up <= 1;
            down <= 0;
            done <= 0;
        end
        14000: begin
            left <= 0;
            right <= 0;
            up <= 0;
            down <= 1;
            done <= 0;
        end
		  21000: begin
            left <= 0;
            right <= 0;
            up <= 0;
            down <= 1;
            done <= 0;
        end
		  30000: begin
            left <= 0;
            right <= 0;
            up <= 0;
            down <= 1;
            done <= 0;
        end
		  38000: begin
            left <= 0;
            right <= 0;
            up <= 0;
            down <= 1;
            done <= 0;
        end
		  48000: begin
            left <= 0;
            right <= 0;
            up <= 0;
            down <= 1;
            done <= 0;
        end
		  12000: begin
            left <= 0;
            right <= 1;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  20000: begin
            left <= 0;
            right <= 1;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  28000: begin
            left <= 0;
            right <= 1;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  35000: begin
            left <= 0;
            right <= 1;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  43000: begin
            left <= 0;
            right <= 1;
            up <= 0;
            down <= 0;
            done <= 0;
        end
		  50000: begin
            left <= 0;
            right <= 1;
            up <= 0;
            down <= 0;
            done <= 0;
        end
        MAX-1: begin
            left <= 0;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 1;
			end
        default: begin
            left <= 0;
            right <= 0;
            up <= 0;
            down <= 0;
            done <= 0;
        end
        endcase
    end
    end

    endmodule