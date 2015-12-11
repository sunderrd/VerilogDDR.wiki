Creating the Verilog code that allowed us to connect the FPGA to the monitor using the VGA was the most substantial part of our project.  First, we researched several other projects that used the VGA, including those that were not even in Verilog.  The VGA has a standardized format of how to use it and how each signal to the VGA works.

![How the VGA signal works](http://i.stack.imgur.com/HOxky.png)

The diagram above shows how HSync and VSync especially are used.  Something I did not foresee before this project was the front/back porch that occurs off the display area of the monitor.  Using old code, we tried to replicate the results into our own Verilog file.  We spent around a week and a half before Thanksgiving break on the code, and then the first few days back from break as well.  We ran into significant problems attempting to even have the monitor turn on. Through all of our work, this was a constant problem, which made debugging nearly impossible because no error messages were given in Quartus or the monitor, and we couldn't see if there was a problem in the display since nothing showed up.  At a certain point, timing became an issue and we decided that using someone else's code to get the VGA to turn on and display a single color was necessary to complete the rest of the project on time.  The VGA project used is referenced in the "Citations" section of this wiki.  

Now that we had working code that kept the monitor on and displayed a single color over the screen, we could use it as a basis to build our project's user interface.  Debugging for working on our display became much easier because we could now pinpoint what was wrong.  If something looked wrong, we messed with trying an object's position parameters.  If nothing showed up or the monitor wouldn't turn on, the problem caused one of the VGA signals to get out of whack.  This allowed us to determine problems and formulate solutions much faster, leading to quicker results for our project.

    /* --TOP MODULE--
     * Regulates other modules
     * Contains main state controller
     */
    module VerilogDDR(clk, VGA_R,VGA_B,VGA_G,VGA_BLANK, VGA_SYNC, VGA_HS, VGA_VS, rst, VGA_CLK, HEX0, HEX1,
    Button3, Button2, Button1, Button0, restart, cue);
    input Button3, Button2, Button1, Button0;
    input restart;
    input clk, rst;
    output [7:0] VGA_R, VGA_B, VGA_G;
    output VGA_HS, VGA_VS, VGA_BLANK, VGA_CLK, VGA_SYNC;
    output [6:0] HEX0, HEX1;
    output [3:0] cue;

    //--Global wires--// 
    wire [3:0] but; //buttons
    wire [30:0] posX, posY;
    wire [30:0] posL, posU, posD, posR;
    wire done;
    wire frame;
    wire [7:0] score;
    wire [7:0] VGA_R, VGA_B, VGA_G;
    reg [2:0] lev; //indicates which level will be played
    reg play; //state to send graphics module
    assign but[3:0] = {Button3, Button2, Button1, Button0};
    assign frame = (posX == 0) && (posY == 0);
    //--End--//

    //--VGA Controller instantiation--//
    wire CLK_108;
    wire hblank, vblank, clkLine;

    clock108(!rst, clk, CLK_108, locked);
    H_SYNC(CLK_108, VGA_HS, hblank, clkLine, posX);
    V_SYNC(clkLine, VGA_VS, vblank, posY);

    assign VGA_CLK = CLK_108;
    assign VGA_BLANK = VGA_VS&VGA_HS;
    assign VGA_SYNC = 1'b0;

VGA Controller Modules

     /* --VGA CONTROLLER MODULES--
     * Controls vga output syncs and clk
     * Written by Ben Shaffer and Grant Picker
     */
    module H_SYNC(clk, hout, bout, newLine, Xcount);

    input clk;
    output hout, bout, newLine;
    output [31:0] Xcount;
	
    reg [31:0] count = 32'd0;
    reg hsync, blank, new1;

    always @(posedge clk) 
    begin
	if (count <  1688)
		count <= Xcount + 1;
	else 
      count <= 0;
    end 

     always @(*) 
     begin
	if (count == 0)
		new1 = 1;
	else
		new1 = 0;
    end 

     always @(*) 
     begin
	if (count > 1279) 
		blank = 1;
    else 
		blank = 0;
    end

    always @(*) 
    begin
	if (count < 1328)
		hsync = 1;
    else if (count > 1327 && count < 1440)
		hsync = 0;
    else    
		hsync = 1;
	end

    assign Xcount=count;
    assign hout = hsync;
    assign bout = blank;
    assign newLine = new1;
 
    endmodule


    module V_SYNC(clk, vout, bout, Ycount);

    input clk;
    output vout, bout;
    output [31:0]Ycount; 
	  
    reg [31:0] count = 32'd0;
    reg vsync, blank;

    always @(posedge clk) 
    begin
	if (count <  1066)
		count <= Ycount + 1;
    else 
            count <= 0;
    end 

    always @(*) 
    begin
	if (count < 1024) 
		blank = 1;
    else 
		blank = 0;
    end

    always @(*) 
    begin
	if (count < 1025)
		vsync = 1;
	else if (count > 1024 && count < 1028)
		vsync = 0;
	else    
		vsync = 1;
	end

    assign Ycount=count;
    assign vout = vsync;
    assign bout = blank;

    endmodule

Clock controller

    //synopsys translate_off
    `timescale 1 ps / 1 ps
    //synopsys translate_on
    module clock108 (areset, inclk0, c0, locked);

    input     areset;
    input     inclk0;
    output    c0;
    output    locked;

    `ifndef ALTERA_RESERVED_QIS
     //synopsys translate_off
    `endif

    tri0      areset;

    `ifndef ALTERA_RESERVED_QIS
     //synopsys translate_on
    `endif

    wire [0:0] sub_wire2 = 1'h0;
    wire [4:0] sub_wire3;
    wire  sub_wire5;
    wire  sub_wire0 = inclk0;
    wire [1:0] sub_wire1 = {sub_wire2, sub_wire0};
    wire [0:0] sub_wire4 = sub_wire3[0:0];
    wire  c0 = sub_wire4;
    wire  locked = sub_wire5;
	 
    altpll  altpll_component (
            .areset (areset),
            .inclk (sub_wire1),
            .clk (sub_wire3),
            .locked (sub_wire5),
            .activeclock (),
            .clkbad (),
            .clkena ({6{1'b1}}),
            .clkloss (),
            .clkswitch (1'b0),
            .configupdate (1'b0),
            .enable0 (),
            .enable1 (),
            .extclk (),
            .extclkena ({4{1'b1}}),
            .fbin (1'b1),
            .fbmimicbidir (),
            .fbout (),
            .fref (),
            .icdrclk (),
            .pfdena (1'b1),
            .phasecounterselect ({4{1'b1}}),
            .phasedone (),
            .phasestep (1'b1),
            .phaseupdown (1'b1),
            .pllena (1'b1),
            .scanaclr (1'b0),
            .scanclk (1'b0),
            .scanclkena (1'b1),
            .scandata (1'b0),
            .scandataout (),
            .scandone (),
            .scanread (1'b0),
            .scanwrite (1'b0),
            .sclkout0 (),
            .sclkout1 (),
            .vcooverrange (),
            .vcounderrange ());
    defparam
    altpll_component.bandwidth_type = "AUTO",
    altpll_component.clk0_divide_by = 25,
    altpll_component.clk0_duty_cycle = 50,
    altpll_component.clk0_multiply_by = 54,
    altpll_component.clk0_phase_shift = "0",
    altpll_component.compensate_clock = "CLK0",
    altpll_component.inclk0_input_frequency = 20000,
    altpll_component.intended_device_family = "Cyclone IV E",
    altpll_component.lpm_hint = "CBX_MODULE_PREFIX=clock108",
    altpll_component.lpm_type = "altpll",
    altpll_component.operation_mode = "NORMAL",
    altpll_component.pll_type = "AUTO",
    altpll_component.port_activeclock = "PORT_UNUSED",
    altpll_component.port_areset = "PORT_USED",
    altpll_component.port_clkbad0 = "PORT_UNUSED",
    altpll_component.port_clkbad1 = "PORT_UNUSED",
    altpll_component.port_clkloss = "PORT_UNUSED",
    altpll_component.port_clkswitch = "PORT_UNUSED",
    altpll_component.port_configupdate = "PORT_UNUSED",
    altpll_component.port_fbin = "PORT_UNUSED",
    altpll_component.port_inclk0 = "PORT_USED",
    altpll_component.port_inclk1 = "PORT_UNUSED",
    altpll_component.port_locked = "PORT_USED",
    altpll_component.port_pfdena = "PORT_UNUSED",
    altpll_component.port_phasecounterselect = "PORT_UNUSED",
    altpll_component.port_phasedone = "PORT_UNUSED",
    altpll_component.port_phasestep = "PORT_UNUSED",
    altpll_component.port_phaseupdown = "PORT_UNUSED",
    altpll_component.port_pllena = "PORT_UNUSED",
    altpll_component.port_scanaclr = "PORT_UNUSED",
    altpll_component.port_scanclk = "PORT_UNUSED",
    altpll_component.port_scanclkena = "PORT_UNUSED",
    altpll_component.port_scandata = "PORT_UNUSED",
    altpll_component.port_scandataout = "PORT_UNUSED",
    altpll_component.port_scandone = "PORT_UNUSED",
    altpll_component.port_scanread = "PORT_UNUSED",
    altpll_component.port_scanwrite = "PORT_UNUSED",
    altpll_component.port_clk0 = "PORT_USED",
    altpll_component.port_clk1 = "PORT_UNUSED",
    altpll_component.port_clk2 = "PORT_UNUSED",
    altpll_component.port_clk3 = "PORT_UNUSED",
    altpll_component.port_clk4 = "PORT_UNUSED",
    altpll_component.port_clk5 = "PORT_UNUSED",
    altpll_component.port_clkena0 = "PORT_UNUSED",
    altpll_component.port_clkena1 = "PORT_UNUSED",
    altpll_component.port_clkena2 = "PORT_UNUSED",
    altpll_component.port_clkena3 = "PORT_UNUSED",
    altpll_component.port_clkena4 = "PORT_UNUSED",
    altpll_component.port_clkena5 = "PORT_UNUSED",
    altpll_component.port_extclk0 = "PORT_UNUSED",
    altpll_component.port_extclk1 = "PORT_UNUSED",
    altpll_component.port_extclk2 = "PORT_UNUSED",
    altpll_component.port_extclk3 = "PORT_UNUSED",
    altpll_component.self_reset_on_loss_lock = "OFF",
    altpll_component.width_clock = 5;

    endmodule