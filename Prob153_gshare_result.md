
I would like you to implement a module named TopModule with the following
interface. All input and output ports are one bit unless otherwise
specified.

 - input  clk
 - input  areset

 - input  predict_valid,
 - input  predict_pc (7 bits)
 - output predict_taken
 - output predict_history (7 bits)

 - input  train_valid
 - input  train_taken
 - input  train_mispredicted
 - input  train_history (7 bits)
 - input  train_pc (7 bits)

The module should implement a gshare branch predictor with 7-bit pc and
7-bit global history, hashed (using xor) into a 7-bit index. This index
accesses a 128-entry table of two-bit saturating counters. The branch
predictor should contain a 7-bit global branch history register. The
branch predictor has two sets of interfaces: One for doing predictions
and one for doing training. The prediction interface is used in the
processor's Fetch stage to ask the branch predictor for branch direction
predictions for the instructions being fetched. Once these branches
proceed down the pipeline and are executed, the true outcomes of the
branches become known. The branch predictor is then trained using the
actual branch direction outcomes.

When a branch prediction is requested (predict_valid = 1) for a given pc,
the branch predictor produces the predicted branch direction and state of
the branch history register used to make the prediction. The branch
history register is then updated (at the next positive clock edge) for
the predicted branch.

When training for a branch is requested (train_valid = 1), the branch
predictor is told the pc and branch history register value for the branch
that is being trained, as well as the actual branch outcome and whether
the branch was a misprediction (needing a pipeline flush). Update the
pattern history table (PHT) to train the branch predictor to predict this
branch more accurately next time. In addition, if the branch being
trained is mispredicted, also recover the branch history register to the
state immediately after the mispredicting branch completes execution.

If training for a misprediction and a prediction (for a different,
younger instruction) occurs in the same cycle, both operations will want
to modify the branch history register. When this happens, training takes
precedence, because the branch being predicted will be discarded anyway.
If training and prediction of the same PHT entry happen at the same time,
the prediction sees the PHT state before training because training only
modifies the PHT at the next positive clock edge. The following timing
diagram shows the timing when training and predicting PHT entry 0 at the
same time. The training request at cycle 4 changes the PHT entry state in
cycle 5, but the prediction request in cycle 4 outputs the PHT state at
cycle 4, without considering the effect of the training request in cycle
4. Reset is asynchronous active-high.

Assume all sequential logic is triggered on the positive edge of the
clock.


---
```verilog
module TopModule (
    input clk,
    input areset,
    
    // Prediction interface
    input predict_valid,
    input [6:0] predict_pc,
    output reg predict_taken,
    output reg [6:0] predict_history,
    
    // Training interface
    input train_valid,
    input train_taken,
    input train_mispredicted,
    input [6:0] train_history,
    input [6:0] train_pc
);

    // 128-entry PHT table of 2-bit saturating counters
    reg [1:0] pht [0:127];
    
    // 7-bit global branch history register
    reg [6:0] global_history;
    
    // Index for PHT access (PC XOR global history)
    wire [6:0] predict_index;
    wire [6:0] train_index;
    
    assign predict_index = predict_pc ^ global_history;
    assign train_index = train_pc ^ train_history;
    
    // Predict taken based on PHT entry (MSB of 2-bit counter)
    wire predict_counter_msb;
    assign predict_counter_msb = pht[predict_index][1];
    
    // Saturating counter update logic
    function [1:0] next_counter_value;
        input [1:0] current;
        input taken;
        begin
            if (taken) begin
                if (current == 2'b11)
                    next_counter_value = 2'b11;
                else
                    next_counter_value = current + 1;
            end else begin
                if (current == 2'b00)
                    next_counter_value = 2'b00;
                else
                    next_counter_value = current - 1;
            end
        end
    endfunction
    
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            // Reset PHT entries to weakly not taken (2'b01)
            integer i;
            for (i = 0; i < 128; i = i + 1) begin
                pht[i] <= 2'b01;
            end
            global_history <= 7'b0000000;
            predict_taken <= 1'b0;
            predict_history <= 7'b0000000;
        end else begin
            // Handle training first (higher priority)
            if (train_valid) begin
                // Update PHT entry
                pht[train_index] <= next_counter_value(pht[train_index], train_taken);
                
                // If mispredicted, recover global history
                if (train_mispredicted) begin
                    global_history <= train_history;
                end else begin
                    // Update global history with actual outcome
                    global_history <= {train_history[5:0], train_taken};
                end
            end else begin
                // Handle prediction
                if (predict_valid) begin
                    // Output prediction and history
                    predict_taken <= predict_counter_msb;
                    predict_history <= global_history;
                    
                    // Update global history register
                    global_history <= {global_history[5:0], predict_counter_msb};
                end
            end
        end
    end
    
endmodule
```
---
```verilog
module TopModule (
    input        clk,
    input        areset,

    input        predict_valid,
    input  [6:0] predict_pc,
    output reg   predict_taken,
    output reg [6:0] predict_history,

    input        train_valid,
    input        train_taken,
    input        train_mispredicted,
    input  [6:0] train_history,
    input  [6:0] train_pc
);

    reg [1:0] pht [0:127];
    reg [6:0] global_history;

    wire [6:0] predict_index = predict_pc ^ global_history;
    wire [6:0] train_index = train_pc ^ train_history;

    // Predict taken based on MSB of the counter (2-bit saturating counter)
    assign predict_taken = pht[predict_index][1];

    always @(posedge clk or posedge areset) begin
        if (areset) begin
            integer i;
            for (i = 0; i < 128; i = i + 1) begin
                pht[i] <= 2'b01; // weak not-taken
            end
            global_history <= 7'b0;
            predict_history <= 7'b0;
        end else begin
            // Update prediction history register
            if (predict_valid) begin
                predict_history <= global_history;
                // Update global history with the prediction
                global_history <= {global_history[5:0], predict_taken};
            end

            // Training has precedence over prediction update
            if (train_valid) begin
                // Update PHT
                case (pht[train_index])
                    2'b00: pht[train_index] <= train_taken ? 2'b01 : 2'b00;
                    2'b01: pht[train_index] <= train_taken ? 2'b11 : 2'b00;
                    2'b10: pht[train_index] <= train_taken ? 2'b11 : 2'b00;
                    2'b11: pht[train_index] <= train_taken ? 2'b11 : 2'b10;
                endcase

                // If it's a misprediction, recover the global history
                if (train_mispredicted) begin
                    global_history <= {train_history[5:0], train_taken};
                end
            end
        end
    end

endmodule
```
---
```verilog
module TopModule (
    input         clk,
    input         areset,
    
    // Prediction interface
    input         predict_valid,
    input  [6:0]  predict_pc,
    output        predict_taken,
    output [6:0]  predict_history,
    
    // Training interface
    input         train_valid,
    input         train_taken,
    input         train_mispredicted,
    input  [6:0]  train_history,
    input  [6:0]  train_pc
);

    // Parameters
    localparam PHT_SIZE = 128;
    localparam PHT_BITS = 7;
    localparam COUNTER_BITS = 2;
    
    // Types for saturating counter
    typedef enum logic [1:0] {
        WEAKLY_NOT_TAKEN = 2'b00,
        STRONGLY_NOT_TAKEN = 2'b01,
        WEAKLY_TAKEN = 2'b10,
        STRONGLY_TAKEN = 2'b11
    } counter_state_t;
    
    // Registers
    logic [6:0] global_history_reg;
    logic [1:0] pht [0:PHT_SIZE-1];
    
    // Internal signals
    logic [6:0] predict_index;
    logic [6:0] train_index;
    logic predict_taken_internal;
    
    // Compute indices using XOR hash
    assign predict_index = predict_pc ^ global_history_reg;
    assign train_index = train_pc ^ train_history;
    
    // Output assignments
    assign predict_taken = predict_taken_internal;
    assign predict_history = global_history_reg;
    
    // Prediction logic (combinational)
    always_comb begin
        predict_taken_internal = 1'b0;
        if (predict_valid) begin
            // Predict taken if counter is weakly or strongly taken
            predict_taken_internal = (pht[predict_index] >= WEAKLY_TAKEN);
        end
    end
    
    // Sequential logic
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            // Reset global history register
            global_history_reg <= 7'b0;
            
            // Reset all PHT entries to weakly taken
            for (int i = 0; i < PHT_SIZE; i++) begin
                pht[i] <= WEAKLY_TAKEN;
            end
        end else begin
            // Handle training first (higher priority)
            if (train_valid) begin
                // Update PHT entry based on training
                case (pht[train_index])
                    STRONGLY_NOT_TAKEN: begin
                        if (train_taken) pht[train_index] <= WEAKLY_NOT_TAKEN;
                    end
                    WEAKLY_NOT_TAKEN: begin
                        if (train_taken) pht[train_index] <= WEAKLY_TAKEN;
                        else pht[train_index] <= STRONGLY_NOT_TAKEN;
                    end
                    WEAKLY_TAKEN: begin
                        if (train_taken) pht[train_index] <= STRONGLY_TAKEN;
                        else pht[train_index] <= WEAKLY_NOT_TAKEN;
                    end
                    STRONGLY_TAKEN: begin
                        if (!train_taken) pht[train_index] <= WEAKLY_TAKEN;
                    end
                endcase
                
                // If mispredicted, recover global history register
                if (train_mispredicted) begin
                    global_history_reg <= train_history;
                end
            end
            
            // Handle prediction (only if no misprediction training)
            if (predict_valid && !(train_valid && train_mispredicted)) begin
                // Update global history register with prediction
                global_history_reg <= {global_history_reg[5:0], predict_taken_internal};
            end
        end
    end

endmodule
```
---
```verilog
module TopModule (
    input         clk,
    input         areset,

    input         predict_valid,
    input  [6:0]  predict_pc,
    output        predict_taken,
    output [6:0]  predict_history,

    input         train_valid,
    input         train_taken,
    input         train_mispredicted,
    input  [6:0]  train_history,
    input  [6:0]  train_pc
);

    // PHT: 128 entries of 2-bit saturating counters
    reg [1:0] pht [0:127];

    // Global history register
    reg [6:0] global_history;

    // Index calculation: XOR of PC[6:0] and global_history[6:0]
    wire [6:0] predict_index = predict_pc ^ global_history;
    wire [6:0] train_index = train_pc ^ train_history;

    // Prediction output
    assign predict_taken = pht[predict_index][1];  // MSB determines prediction
    assign predict_history = global_history;

    // Saturating counter logic
    function [1:0] next_counter;
        input [1:0] current;
        input       taken;
        begin
            if (taken) begin
                if (current == 2'b11)
                    next_counter = 2'b11;
                else
                    next_counter = current + 1;
            end else begin
                if (current == 2'b00)
                    next_counter = 2'b00;
                else
                    next_counter = current - 1;
            end
        end
    endfunction

    // Sequential logic
    always @(posedge clk or posedge areset) begin
        integer i;
        if (areset) begin
            // Reset PHT to weakly not taken (2'b01)
            for (i = 0; i < 128; i = i + 1)
                pht[i] <= 2'b01;
            global_history <= 7'b0;
        end else begin
            // Training takes precedence
            if (train_valid) begin
                pht[train_index] <= next_counter(pht[train_index], train_taken);
                if (train_mispredicted) begin
                    global_history <= {train_history, train_taken};
                end else if (predict_valid) begin
                    global_history <= {global_history, predict_taken};
                end
            end else if (predict_valid) begin
                global_history <= {global_history, predict_taken};
            end
        end
    end

endmodule
```
---
