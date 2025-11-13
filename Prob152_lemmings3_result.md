
I would like you to implement a module named TopModule with the following
interface. All input and output ports are one bit unless otherwise
specified.

 - input  clk
 - input  areset
 - input  bump_left
 - input  bump_right
 - input  ground
 - input  dig
 - output walk_left
 - output walk_right
 - output aaah
 - output digging

The game Lemmings involves critters with fairly simple brains. So simple
that we are going to model it using a finite state machine. In the
Lemmings' 2D world, Lemmings can be in one of two states: walking left
(walk_left is 1) or walking right (walk_right is 1). It will switch
directions if it hits an obstacle. In particular, if a Lemming is bumped
on the left (by receiving a 1 on bump_left), it will walk right. If it's
bumped on the right (by receiving a 1 on bump_right), it will walk left.
If it's bumped on both sides at the same time, it will still switch
directions.

In addition to walking left and right and changing direction when bumped,
when ground=0, the Lemming will fall and say "aaah!". When the ground
reappears (ground=1), the Lemming will resume walking in the same
direction as before the fall. Being bumped while falling does not affect
the walking direction, and being bumped in the same cycle as ground
disappears (but not yet falling), or when the ground reappears while
still falling, also does not affect the walking direction.

In addition to walking and falling, Lemmings can sometimes be told to do
useful things, like dig (it starts digging when dig=1). A Lemming can dig
if it is currently walking on ground (ground=1 and not falling), and will
continue digging until it reaches the other side (ground=0). At that
point, since there is no ground, it will fall (aaah!), then continue
walking in its original direction once it hits ground again. As with
falling, being bumped while digging has no effect, and being told to dig
when falling or when there is no ground is ignored. (In other words, a
walking Lemming can fall, dig, or switch directions. If more than one of
these conditions are satisfied, fall has higher precedence than dig,
which has higher precedence than switching directions.)

Implement a Moore state machine that models this behaviour. areset is
positive edge triggered asynchronous reseting the Lemming machine to walk
left. Assume all sequential logic is triggered on the positive edge of
the clock.



---
```verilog
module TopModule (
    input clk,
    input areset,
    input bump_left,
    input bump_right,
    input ground,
    input dig,
    output walk_left,
    output walk_right,
    output aaah,
    output digging
);

    // State definitions
    parameter WALK_LEFT  = 3'b000;
    parameter WALK_RIGHT = 3'b001;
    parameter FALL_LEFT  = 3'b010;
    parameter FALL_RIGHT = 3'b011;
    parameter DIG_LEFT   = 3'b100;
    parameter DIG_RIGHT  = 3'b101;
    
    reg [2:0] state, next_state;
    reg [2:0] current_direction; // Store the walking direction before fall or dig
    
    // Sequential logic
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            state <= WALK_LEFT;
            current_direction <= WALK_LEFT;
        end else begin
            state <= next_state;
            current_direction <= current_direction;
        end
    end
    
    // Combinational logic for next state
    always @(*) begin
        case (state)
            WALK_LEFT: begin
                if (!ground)
                    next_state = FALL_LEFT;
                else if (dig)
                    next_state = DIG_LEFT;
                else if (bump_left || bump_right)
                    next_state = WALK_RIGHT;
                else
                    next_state = WALK_LEFT;
            end
            
            WALK_RIGHT: begin
                if (!ground)
                    next_state = FALL_RIGHT;
                else if (dig)
                    next_state = DIG_RIGHT;
                else if (bump_left || bump_right)
                    next_state = WALK_LEFT;
                else
                    next_state = WALK_RIGHT;
            end
            
            FALL_LEFT: begin
                if (ground) begin
                    next_state = WALK_LEFT;
                end else begin
                    next_state = FALL_LEFT;
                end
            end
            
            FALL_RIGHT: begin
                if (ground) begin
                    next_state = WALK_RIGHT;
                end else begin
                    next_state = FALL_RIGHT;
                end
            end
            
            DIG_LEFT: begin
                if (!ground)
                    next_state = FALL_LEFT;
                else
                    next_state = DIG_LEFT;
            end
            
            DIG_RIGHT: begin
                if (!ground)
                    next_state = FALL_RIGHT;
                else
                    next_state = DIG_RIGHT;
            end
            
            default: next_state = WALK_LEFT;
        endcase
        
        // Update current direction when entering walk states
        if (state == WALK_LEFT || state == WALK_RIGHT) begin
            if (next_state == WALK_LEFT || next_state == FALL_LEFT || next_state == DIG_LEFT)
                current_direction = WALK_LEFT;
            else if (next_state == WALK_RIGHT || next_state == FALL_RIGHT || next_state == DIG_RIGHT)
                current_direction = WALK_RIGHT;
        end
    end
    
    // Output logic (Moore machine)
    assign walk_left  = (state == WALK_LEFT) || (state == DIG_LEFT);
    assign walk_right = (state == WALK_RIGHT) || (state == DIG_RIGHT);
    assign aaah       = (state == FALL_LEFT) || (state == FALL_RIGHT);
    assign digging    = (state == DIG_LEFT) || (state == DIG_RIGHT);

endmodule
```
---
```verilog
module TopModule (
    input clk,
    input areset,
    input bump_left,
    input bump_right,
    input ground,
    input dig,
    output walk_left,
    output walk_right,
    output aaah,
    output digging
);

    // State definitions
    parameter WALK_LEFT = 0;
    parameter WALK_RIGHT = 1;
    parameter FALLING = 2;
    parameter DIGGING_LEFT = 3;
    parameter DIGGING_RIGHT = 4;
    
    reg [2:0] state, next_state;
    reg [2:0] stored_direction;
    
    // Sequential logic
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            state <= WALK_LEFT;
            stored_direction <= WALK_LEFT;
        end else begin
            state <= next_state;
            if (state == WALK_LEFT || state == WALK_RIGHT) begin
                stored_direction <= state;
            end
        end
    end
    
    // Next state logic
    always_comb begin
        case (state)
            WALK_LEFT: begin
                if (!ground)
                    next_state = FALLING;
                else if (dig)
                    next_state = DIGGING_LEFT;
                else if (bump_left || bump_right)
                    next_state = WALK_RIGHT;
                else
                    next_state = WALK_LEFT;
            end
            
            WALK_RIGHT: begin
                if (!ground)
                    next_state = FALLING;
                else if (dig)
                    next_state = DIGGING_RIGHT;
                else if (bump_left || bump_right)
                    next_state = WALK_LEFT;
                else
                    next_state = WALK_RIGHT;
            end
            
            FALLING: begin
                if (ground)
                    next_state = stored_direction;
                else
                    next_state = FALLING;
            end
            
            DIGGING_LEFT: begin
                if (!ground)
                    next_state = FALLING;
                else
                    next_state = DIGGING_LEFT;
            end
            
            DIGGING_RIGHT: begin
                if (!ground)
                    next_state = FALLING;
                else
                    next_state = DIGGING_RIGHT;
            end
            
            default: next_state = WALK_LEFT;
        endcase
    end
    
    // Output logic
    assign walk_left = (state == WALK_LEFT);
    assign walk_right = (state == WALK_RIGHT);
    assign aaah = (state == FALLING);
    assign digging = (state == DIGGING_LEFT || state == DIGGING_RIGHT);

endmodule
```
---
```verilog
module TopModule (
    input  clk,
    input  areset,
    input  bump_left,
    input  bump_right,
    input  ground,
    input  dig,
    output walk_left,
    output walk_right,
    output aaah,
    output digging
);

    // State encoding
    typedef enum logic [2:0] {
        WALK_LEFT  = 3'b000,
        WALK_RIGHT = 3'b001,
        FALL_LEFT  = 3'b010,
        FALL_RIGHT = 3'b011,
        DIG_LEFT   = 3'b100,
        DIG_RIGHT  = 3'b101
    } state_t;

    state_t current_state, next_state;
    logic walk_left_reg, walk_right_reg, aaah_reg, digging_reg;

    // Sequential logic for state register
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            current_state <= WALK_LEFT;
        end else begin
            current_state <= next_state;
        end
    end

    // Combinational logic for next state and outputs
    always_comb begin
        // Default assignments
        next_state = current_state;
        walk_left_reg = 1'b0;
        walk_right_reg = 1'b0;
        aaah_reg = 1'b0;
        digging_reg = 1'b0;

        case (current_state)
            WALK_LEFT: begin
                walk_left_reg = 1'b1;
                if (!ground) begin
                    next_state = FALL_LEFT;
                end else if (dig) begin
                    next_state = DIG_LEFT;
                end else if (bump_left || bump_right) begin
                    next_state = WALK_RIGHT;
                end
            end

            WALK_RIGHT: begin
                walk_right_reg = 1'b1;
                if (!ground) begin
                    next_state = FALL_RIGHT;
                end else if (dig) begin
                    next_state = DIG_RIGHT;
                end else if (bump_left || bump_right) begin
                    next_state = WALK_LEFT;
                end
            end

            FALL_LEFT: begin
                aaah_reg = 1'b1;
                if (ground) begin
                    next_state = WALK_LEFT;
                end
            end

            FALL_RIGHT: begin
                aaah_reg = 1'b1;
                if (ground) begin
                    next_state = WALK_RIGHT;
                end
            end

            DIG_LEFT: begin
                digging_reg = 1'b1;
                if (!ground) begin
                    next_state = FALL_LEFT;
                end else if (!dig) begin
                    next_state = WALK_LEFT;
                end
            end

            DIG_RIGHT: begin
                digging_reg = 1'b1;
                if (!ground) begin
                    next_state = FALL_RIGHT;
                end else if (!dig) begin
                    next_state = WALK_RIGHT;
                end
            end

            default: begin
                next_state = WALK_LEFT;
            end
        endcase
    end

    // Output assignments
    assign walk_left = walk_left_reg;
    assign walk_right = walk_right_reg;
    assign aaah = aaah_reg;
    assign digging = digging_reg;

endmodule
```
---
```verilog
module TopModule (
    input clk,
    input areset,
    input bump_left,
    input bump_right,
    input ground,
    input dig,
    output reg walk_left,
    output reg walk_right,
    output reg aaah,
    output reg digging
);

    // State encoding
    typedef enum reg [2:0] {
        WALK_LEFT  = 3'b000,
        WALK_RIGHT = 3'b001,
        FALL_LEFT  = 3'b010,
        FALL_RIGHT = 3'b011,
        DIG_LEFT   = 3'b100,
        DIG_RIGHT  = 3'b101
    } state_t;

    state_t current_state, next_state;

    // Sequential logic
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            current_state <= WALK_LEFT;
        end else begin
            current_state <= next_state;
        end
    end

    // Combinational logic for next state and outputs
    always_comb begin
        // Default outputs
        walk_left = 0;
        walk_right = 0;
        aaah = 0;
        digging = 0;

        // Output logic (Moore)
        case (current_state)
            WALK_LEFT:  walk_left = 1;
            WALK_RIGHT: walk_right = 1;
            FALL_LEFT:  begin
                walk_left = 1;
                aaah = 1;
            end
            FALL_RIGHT: begin
                walk_right = 1;
                aaah = 1;
            end
            DIG_LEFT:   begin
                walk_left = 1;
                digging = 1;
            end
            DIG_RIGHT:  begin
                walk_right = 1;
                digging = 1;
            end
        endcase

        // Next state logic
        case (current_state)
            WALK_LEFT: begin
                if (!ground)
                    next_state = FALL_LEFT;
                else if (dig)
                    next_state = DIG_LEFT;
                else if (bump_left || bump_right)
                    next_state = WALK_RIGHT;
                else
                    next_state = WALK_LEFT;
            end

            WALK_RIGHT: begin
                if (!ground)
                    next_state = FALL_RIGHT;
                else if (dig)
                    next_state = DIG_RIGHT;
                else if (bump_left || bump_right)
                    next_state = WALK_LEFT;
                else
                    next_state = WALK_RIGHT;
            end

            FALL_LEFT: begin
                if (ground)
                    next_state = WALK_LEFT;
                else
                    next_state = FALL_LEFT;
            end

            FALL_RIGHT: begin
                if (ground)
                    next_state = WALK_RIGHT;
                else
                    next_state = FALL_RIGHT;
            end

            DIG_LEFT: begin
                if (!ground)
                    next_state = FALL_LEFT;
                else if (!dig)
                    next_state = WALK_LEFT;
                else
                    next_state = DIG_LEFT;
            end

            DIG_RIGHT: begin
                if (!ground)
                    next_state = FALL_RIGHT;
                else if (!dig)
                    next_state = WALK_RIGHT;
                else
                    next_state = DIG_RIGHT;
            end

            default: next_state = WALK_LEFT;
        endcase
    end

endmodule
```
---
