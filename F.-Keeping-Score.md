The fun of games is getting better and better and having something to show for it.  Because of this, we wanted to add a method of keeping score.  The easiest and most effective way of keeping score was to display the score using the seven-segment displays. The method we used to increase the score was to include all 14 segments and a score in the module.  The score was increased remotely by hitting a note correctly.  Using this input into the score module, we could get a digit in the tens-place and the ones-place using Verilog's convenient '/' and '%' operators.  We then were able to use both numbers to display the correct two-digit number on the FPGA.  We only worried about two-digits because no level we planned to create would have a score that would exceed 99, or anything close to that. 

Below is the finished seven-segment display for the score:

![Score on the DE2 board](https://i.imgur.com/i4aKhc3.jpg)

**Code**