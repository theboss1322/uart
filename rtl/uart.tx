module uart_tx #(parameter int WIDTH = 8
) (
  input logic clk,
  input logic reset,
  input logic s_tick,
  input logic [WIDTH-1:0] tx_in,
  input logic start,
  
  output logic tx_out,
  output logic tx_done_tick );
  
  logic [3:0] tick_counter;
  logic [3:0] bit_counter;
  logic [WIDTH-1:0] data_registers;
  logic [3:0] parity_counter;
  
  typedef enum logic {IDLE, START, DATA, PARITY, STOP} state;
  
  always_ff @(posedge clk, posedge reset) begin
    if (reset) begin
      s_tick <= 1'b0
      tx_in <= '0;
      tx_done_tick <= 1'b0;
    end else begin
      tx_done_tick <= 1'b0;
    end
    
    case (state)
      IDLE: begin
        tx_out <= 1'b1;
        s_tick <= 1'b0;
        if (tx_start) begin
          state <= START;
        end
      end
      
      START: begin
        tx_out <= 1'b0;
        if (s_tick) begin
          if (tick_counter == 4'd15) begin
            s_tick <= 1'b0;
            //shift bit to 0
          end else begin
            tick_counter <= tick_counter + 1'b1;
          end
        end
      end
      
      DATA: begin
        tx_out <= 1'b0;
        if (s_tick) begin
          if (tick_counter == 4'd15) begin
            s_tick <= 1'b0;
            bit_counter <= bit_counter + 1'b1;
            data_registers[] <= tx_in; //finish logic for shifting & storing bits in data_registers
            state <= STOP;
          end else begin
            tick_counter <= tick_counter + 1'b1;
          end
        end
      end
      
      PARITY: begin
        tx_out <= (parity_counter % 2);
        tick_counter <= 4'd15;
      end
      
      STOP: begin
        tx_out <= 1'b1;
        if (s_tick) begin
          if (tick_counter <= 4'd15) begin
            tx_done_tick <= 1'b1;
            state <= IDLE;
          end else begin
            tick_counter <= tick_counter + 1'b1;
          end
        end
      end
    endcase
  end
endmodule
