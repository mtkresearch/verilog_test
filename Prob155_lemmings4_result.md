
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
when ground=0, the Lemming will fall and say ""aaah!"". When the ground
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

Although Lemmings can walk, fall, and dig, Lemmings aren't invulnerable.
If a Lemming falls for too long then hits the ground, it can splatter. In
particular, if a Lemming falls for more than 20 clock cycles then hits
the ground, it will splatter and cease walking, falling, or digging (all
4 outputs become 0), forever (Or until the FSM gets reset). There is no
upper limit on how far a Lemming can fall before hitting the ground.
Lemmings only splatter when hitting the ground; they do not splatter in
mid-air.

Implement a Moore state machine that models this behaviour. areset is
positive edge triggered asynchronous reseting the Lemming machine to walk
left.

Assume all sequential logic is triggered on the positive edge of the
clock.


---
Looking at this Lemming behavior specification, I need to implement a Moore FSM with the following key behaviors:

1. Two walking directions (left/right) with bump direction switching
2. Falling when ground=0, with "aaah" output
3. Digging capability when on ground
4. Splattering after falling for more than 20 cycles
5. Proper precedence: fall > dig > direction switching

Let me identify the states and transitions:

States:
- Walking Left (WL)
- Walking Right (WR) 
- Falling (F)
- Digging (D)
- Splattered (S) - dead state

```verilog
module RefModule (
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
    parameter WL = 3'b000;  // Walking Left
    parameter WR = 3'b001;  // Walking Right
    parameter F  = 3'b010;  // Falling
    parameter D  = 3'b011;  // Digging
    parameter S  = 3'b100;  // Splattered
    
    reg [2:0] state, next_state;
    reg [4:0] fall_counter;  // 5-bit counter for 0-31 range
    reg [4:0] next_fall_counter;

    // Sequential logic
    always @(posedge clk, posedge areset) begin
        if (areset) begin
            state <= WL;
            fall_counter <= 5'd0;
        end else begin
            state <= next_state;
            fall_counter <= next_fall_counter;
        end
    end

    // Combinational logic for next state and outputs
    always @(*) begin
        // Default assignments
        next_state = state;
        next_fall_counter = fall_counter;
        walk_left = 1'b0;
        walk_right = 1'b0;
        aaah = 1'b0;
        digging = 1'b0;

        case (state)
            WL: begin
                walk_left = 1'b1;
                if (!ground) begin
                    // Start falling
                    next_state = F;
                    next_fall_counter = 5'd1;
                    aaah = 1'b1;
                end else if (dig) begin
                    // Start digging
                    next_state = D;
                    digging = 1'b1;
                end else if (bump_left || bump_right) begin
                    // Switch direction
                    next_state = WR;
                end
            end
            
            WR: begin
                walk_right = 1'b1;
                if (!ground) begin
                    // Start falling
                    next_state = F;
                    next_fall_counter = 5'd1;
                    aaah = 1'b1;
                end else if (dig) begin
                    // Start digging
                    next_state = D;
                    digging = 1'b1;
                end else if (bump_left || bump_right) begin
                    // Switch direction
                    next_state = WL;
                end
            end
            
            F: begin
                aaah = 1'b1;
                next_fall_counter = fall_counter + 5'd1;
                
                if (ground) begin
                    // Hit ground
                    if (fall_counter >= 5'd20) begin
                        // Splatter
                        next_state = S;
                        next_fall_counter = 5'd0;
                        walk_left = 1'b0;
                        walk_right = 1'b0;
                        aaah = 1'b0;
                        digging = 1'b0;
                    end else begin
                        // Resume walking in original direction
                        // We need to remember the original direction
                        // Since we don't have that info, we'll handle it in state transitions
                        // For now, just go to a default state - will be handled by next logic
                        next_fall_counter = 5'd0;
                    end
                end else begin
                    // Still falling
                    next_state = F;
                end
            end
            
            D: begin
                digging = 1'b1;
                if (!ground) begin
                    // Ground disappeared, start falling
                    next_state = F;
                    next_fall_counter = 5'd1;
                    aaah = 1'b1;
                    digging = 1'b0;
                end else if (dig == 1'b0) begin
                    // Stop digging, resume walking in same direction
                    // Need to determine which direction based on previous walking state
                    // This will be handled by tracking the walking direction
                    next_state = WL; // Default - will be overridden by more specific logic
                end
            end
            
            S: begin
                // Stay splattered forever
                next_state = S;
                walk_left = 1'b0;
                walk_right = 1'b0;
                aaah = 1'b0;
                digging = 1'b0;
            end
        endcase
    end

    // Additional combinational logic to handle direction tracking and proper state transitions
    reg was_walking_left, next_was_walking_left;
    
    always @(posedge clk, posedge areset) begin
        if (areset) begin
            was_walking_left <= 1'b1;
        end else begin
            was_walking_left <= next_was_walking_left;
        end
    end
    
    always @(*) begin
        next_was_walking_left = was_walking_left;
        
        case (state)
            WL, WR: begin
                next_was_walking_left = (state == WL);
            end
            F: begin
                // Keep previous walking direction
                next_was_walking_left = was_walking_left;
            end
            D: begin
                // Keep previous walking direction
                next_was_walking_left = was_walking_left;
            end
        endcase
        
        // Handle specific transitions for F and D states
        case (state)
            F: begin
                if (ground) begin
                    if (fall_counter >= 5'd20) begin
                        // Splatter case already handled
                    end else begin
                        // Resume walking in original direction
                        if (was_walking_left) begin
                            next_state = WL;
                        end else begin
                            next_state = WR;
                        end
                    end
                end
            end
            
            D: begin
                if (!ground) begin
                    // Already handled above
                end else if (dig == 1'b0) begin
                    // Resume walking in same direction
                    if (was_walking_left) begin
                        next_state = WL;
                    end else begin
                        next_state = WR;
                    end
                end
            end
        endcase
    end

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

    // State definitions
    parameter WALK_LEFT = 0;
    parameter WALK_RIGHT = 1;
    parameter FALLING = 2;
    parameter DIGGING = 3;
    parameter SPLATTER = 4;
    
    reg [2:0] state, next_state;
    reg [4:0] fall_counter; // 5 bits to count up to 20
    reg [2:0] direction; // Store walking direction (WALK_LEFT or WALK_RIGHT)
    
    // Sequential logic
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            state <= WALK_LEFT;
            direction <= WALK_LEFT;
            fall_counter <= 0;
        end else begin
            state <= next_state;
            if (state == WALK_LEFT || state == WALK_RIGHT) begin
                if (bump_left && !bump_right)
                    direction <= WALK_RIGHT;
                else if (bump_right && !bump_left)
                    direction <= WALK_LEFT;
                else if (bump_left && bump_right)
                    direction <= (state == WALK_LEFT) ? WALK_RIGHT : WALK_LEFT;
            end
            if (next_state == FALLING)
                fall_counter <= fall_counter + 1;
            else if (next_state != FALLING)
                fall_counter <= 0;
        end
    end
    
    // Next state logic
    always_comb begin
        case (state)
            WALK_LEFT: begin
                if (!ground)
                    next_state = FALLING;
                else if (dig)
                    next_state = DIGGING;
                else if (bump_left && !bump_right)
                    next_state = WALK_RIGHT;
                else if (bump_right && !bump_left)
                    next_state = WALK_LEFT;
                else if (bump_left && bump_right)
                    next_state = WALK_RIGHT;
                else
                    next_state = WALK_LEFT;
            end
            
            WALK_RIGHT: begin
                if (!ground)
                    next_state = FALLING;
                else if (dig)
                    next_state = DIGGING;
                else if (bump_right && !bump_left)
                    next_state = WALK_LEFT;
                else if (bump_left && !bump_right)
                    next_state = WALK_RIGHT;
                else if (bump_left && bump_right)
                    next_state = WALK_LEFT;
                else
                    next_state = WALK_RIGHT;
            end
            
            FALLING: begin
                if (ground) begin
                    if (fall_counter > 20)
                        next_state = SPLATTER;
                    else
                        next_state = direction;
                end else
                    next_state = FALLING;
            end
            
            DIGGING: begin
                if (!ground)
                    next_state = FALLING;
                else
                    next_state = DIGGING;
            end
            
            SPLATTER: next_state = SPLATTER;
            
            default: next_state = WALK_LEFT;
        endcase
    end
    
    // Output logic (Moore machine)
    always_comb begin
        walk_left = 0;
        walk_right = 0;
        aaah = 0;
        digging = 0;
        
        case (state)
            WALK_LEFT: begin
                walk_left = 1;
            end
            
            WALK_RIGHT: begin
                walk_right = 1;
            end
            
            FALLING: begin
                aaah = 1;
            end
            
            DIGGING: begin
                digging = 1;
            end
            
            // SPLATTER: all outputs remain 0 (default)
            
            default: begin
                walk_left = 1;
            end
        endcase
    end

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
    output logic walk_left,
    output logic walk_right,
    output logic aaah,
    output logic digging
);

    // State encoding
    typedef enum logic [3:0] {
        WALK_LEFT    = 4'b0000,
        WALK_RIGHT   = 4'b0001,
        FALL_LEFT    = 4'b0010,
        FALL_RIGHT   = 4'b0011,
        DIG_LEFT     = 4'b0100,
        DIG_RIGHT    = 4'b0101,
        SPLAT        = 4'b0110
    } state_t;

    state_t current_state, next_state;
    logic [4:0] fall_counter; // 5 bits to count up to 20
    logic [4:0] next_fall_counter;

    // Sequential logic for state and fall counter
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            current_state <= WALK_LEFT;
            fall_counter <= 0;
        end else begin
            current_state <= next_state;
            fall_counter <= next_fall_counter;
        end
    end

    // Combinational logic for next state and next fall counter
    always_comb begin
        next_state = current_state;
        next_fall_counter = fall_counter;

        case (current_state)
            WALK_LEFT: begin
                if (!ground) begin
                    next_state = FALL_LEFT;
                    next_fall_counter = 1;
                end else if (dig) begin
                    next_state = DIG_LEFT;
                end else if (bump_left || bump_right) begin
                    next_state = WALK_RIGHT;
                end
            end

            WALK_RIGHT: begin
                if (!ground) begin
                    next_state = FALL_RIGHT;
                    next_fall_counter = 1;
                end else if (dig) begin
                    next_state = DIG_RIGHT;
                end else if (bump_left || bump_right) begin
                    next_state = WALK_LEFT;
                end
            end

            FALL_LEFT: begin
                if (ground) begin
                    if (fall_counter >= 21) begin // >= 21 means we've been falling for more than 20 cycles
                        next_state = SPLAT;
                    end else begin
                        next_state = WALK_LEFT;
                    end
                    next_fall_counter = 0;
                end else begin
                    next_fall_counter = fall_counter + 1;
                end
            end

            FALL_RIGHT: begin
                if (ground) begin
                    if (fall_counter >= 21) begin // >= 21 means we've been falling for more than 20 cycles
                        next_state = SPLAT;
                    end else begin
                        next_state = WALK_RIGHT;
                    end
                    next_fall_counter = 0;
                end else begin
                    next_fall_counter = fall_counter + 1;
                end
            end

            DIG_LEFT: begin
                if (!ground) begin
                    next_state = FALL_LEFT;
                    next_fall_counter = 1;
                end
                // Continue digging until ground is gone
            end

            DIG_RIGHT: begin
                if (!ground) begin
                    next_state = FALL_RIGHT;
                    next_fall_counter = 1;
                end
                // Continue digging until ground is gone
            end

            SPLAT: begin
                // Stay in splat state forever
                next_state = SPLAT;
            end

            default: begin
                next_state = WALK_LEFT;
            end
        endcase
    end

    // Output logic (Moore FSM)
    always_comb begin
        walk_left = 0;
        walk_right = 0;
        aaah = 0;
        digging = 0;

        case (current_state)
            WALK_LEFT: begin
                walk_left = 1;
            end
            WALK_RIGHT: begin
                walk_right = 1;
            end
            FALL_LEFT, FALL_RIGHT: begin
                aaah = 1;
            end
            DIG_LEFT, DIG_RIGHT: begin
                digging = 1;
            end
            // SPLAT state: all outputs remain 0
            default: begin
                // All outputs are already 0
            end
        endcase
    end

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

    // State encoding
    typedef enum logic [2:0] {
        WALK_LEFT  = 3'b000,
        WALK_RIGHT = 3'b001,
        FALL_LEFT  = 3'b010,
        FALL_RIGHT = 3'b011,
        DIG_LEFT   = 3'b100,
        DIG_RIGHT  = 3'b101,
        SPLAT      = 3'b110
    } state_t;

    state_t current_state, next_state;
    logic [4:0] fall_counter; // 5 bits to count up to 20
    logic [4:0] next_fall_counter;

    // Sequential logic for state and fall counter
    always @(posedge clk or posedge areset) begin
        if (areset) begin
            current_state <= WALK_LEFT;
            fall_counter <= 0;
        end else begin
            current_state <= next_state;
            fall_counter <= next_fall_counter;
        end
    end

    // Combinational logic for next state and fall counter
    always_comb begin
        next_state = current_state;
        next_fall_counter = fall_counter;

        case (current_state)
            WALK_LEFT: begin
                if (!ground) begin
                    next_state = FALL_LEFT;
                    next_fall_counter = 1;
                end else if (dig) begin
                    next_state = DIG_LEFT;
                end else if (bump_left || bump_right) begin
                    next_state = WALK_RIGHT;
                end
            end

            WALK_RIGHT: begin
                if (!ground) begin
                    next_state = FALL_RIGHT;
                    next_fall_counter = 1;
                end else if (dig) begin
                    next_state = DIG_RIGHT;
                end else if (bump_left || bump_right) begin
                    next_state = WALK_LEFT;
                end
            end

            FALL_LEFT: begin
                if (ground) begin
                    if (fall_counter > 20) begin
                        next_state = SPLAT;
                    end else begin
                        next_state = WALK_LEFT;
                    end
                    next_fall_counter = 0;
                end else begin
                    next_fall_counter = fall_counter + 1;
                end
            end

            FALL_RIGHT: begin
                if (ground) begin
                    if (fall_counter > 20) begin
                        next_state = SPLAT;
                    end else begin
                        next_state = WALK_RIGHT;
                    end
                    next_fall_counter = 0;
                end else begin
                    next_fall_counter = fall_counter + 1;
                end
            end

            DIG_LEFT: begin
                if (!ground) begin
                    next_state = FALL_LEFT;
                    next_fall_counter = 1;
                end
            end

            DIG_RIGHT: begin
                if (!ground) begin
                    next_state = FALL_RIGHT;
                    next_fall_counter = 1;
                end
            end

            SPLAT: begin
                next_state = SPLAT; // Stay in splat state forever
            end
        endcase
    end

    // Output logic (Moore machine)
    assign walk_left  = (current_state == WALK_LEFT) || (current_state == DIG_LEFT);
    assign walk_right = (current_state == WALK_RIGHT) || (current_state == DIG_RIGHT);
    assign aaah       = (current_state == FALL_LEFT) || (current_state == FALL_RIGHT);
    assign digging    = (current_state == DIG_LEFT) || (current_state == DIG_RIGHT);

endmodule
```
---
