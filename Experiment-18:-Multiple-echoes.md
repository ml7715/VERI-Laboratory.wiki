In this experiment we designed a circuit to produce multiple echoes. In order to do that the design of Experiment 17 was slightly modified. The signal flow graph is shown below:

![Flow graph](https://github.com/ml7715/VERI-Laboratory/blob/master/VERI/Extra/part4/ex18/flow_graph.PNG)

In this the input signal is delayed by the FIFO block, attenuated and subtracted from the following input signal. By doing so multiple echoes are produced in the output signal. We do not add the delayed signal to the input signal as in this case we would have distortion; in order to obtain an acceptable output signal we subtract: subtracting two signals corresponds to adding the first signal with the second signal delayed by pi radiants.

The final design of the processor module in verilog is the following:
```verilog
module processor (sysclk, tick, data_in, data_out);

	input				sysclk, tick;		// system clock
	input [9:0]		data_in;		// 10-bit input data
	output [9:0] 	data_out;	// 10-bit output data

	wire				sysclk;
	wire [9:0]		data_in;
	reg [9:0] 		data_out;
	wire [9:0]		x,y;
	wire [9:0]		tmp_data, echoed_data;
	wire is_full, and_if, from_dff;

	parameter 		ADC_OFFSET = 10'h181;
	parameter 		DAC_OFFSET = 10'h200;

	assign x = data_in[9:0] - ADC_OFFSET;		// x is input in 2's complement
	
	FIFO fifo(sysclk, y, and_if, tick, is_full, tmp_data);
	
	d_ff d(tick, is_full, from_dff);
	
	assign and_if = tick & from_dff;
	
	div_by_2(tmp_data, echoed_data);
		
	assign y = x - echoed_data;
	
	//  Now clock y output with system clock
	always @(posedge sysclk)
		data_out <=  y + DAC_OFFSET;
		
endmodule
```

The design was then compiled and sent to the FPGA. As a result the circuit introduced multiple echoes in the output signal.