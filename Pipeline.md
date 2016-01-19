<a name="pipelinepy"/>
### `pipeline_control.py` Pipeline control unit

Generic control unit for data processing pipelines. Synchronises the operation of the pipeline stages.  

* [Data processing pipeline](#pipeline_simple) 
  * [Simple generalised pipeline](#simple_generalised_pipeline)
  * [Simple `pipeline_control` unit](#simple_pipeline_control_unit)
  * [Limitations of the simple pipeline](#limitations_of_the_simple_pipeline)
  * [Pipeline control cell](#pipeline_control_cell)
  * [Cell with consumption control](#cell_with_consumption_control)
  * [Cell with production control](#cell_with_production_control)
  * [Modified control cell](#modified_control_cell)
  * [Modified pipeline control unit](#modified_pipeline_control_unit)
  * [Modified generalised pipeline](#modified_generalised_pipeline)
* [`pipeline_control` Pipeline control unit](#pipeline_control)

---
<a name="pipeline_simple"/>
#### Data processing pipeline
Data processing pipeline is processing unit that operates on a stream of data. It takes data from an input stream, processes the data and sends the result on an output stream. The data processing is divided in number of sequential steps, each step executed by separate logic called pipeline stage. We will assume that the input stream and output stream are controlled by a simple handshake interface.

When building a data processing pipeline we usually have two concerns: 
* what data processing to be done in each pipeline stage
* how to synchronise the operation of the pipeline stages

While the data processing is an application dependent, the pipeline stages synchronisation usually is not application dependent and allows one and the same generic solution to be used for different applications. We can encapsulate this solution in a generic reusable module and call it `pipeline_control`.

<a name="simple_generalised_pipeline"/>
##### Simple generalised pipeline 

[[figures/pipe_simple.png|width=600px]]

The figure above shows a simple generalised data processing pipeline. The data processing path is shown shaded and the synchronisation logic is encapsulated in a unit called `pipeline_control`. The data processing path consists of sequence of pipeline stages, as the output of one stage is input for the next stage. Stage _i_ takes the result produced by stage _i-1_, applies a combinatorial function `comb_i` on it, and registers the output in `reg_i` from where the next stage _i+1_ will take it. Thus a stage consist of a combinatorial function and a register for the result. The combinatorial function is optional, it can be skipped as in the case of stage 0, but the register is mandatory.

The `pipeline_control` unit synchronises the data movement in the pipeline. It does this by enabling the registers `reg_i` through the enable signals `en[i]`. Input data `rx_data` is consumed only when the input stream has valid data (`rx_valid` is 1) and when the pipeline is ready to accept it (`rx_ready` is 1). Output data `tx_data` is produced only when the pipeline has valid data (`tx_valid` is 1) and when the output stream is ready to accept it (`tx_ready` is 1).

<a name="simple_pipeline_control_unit"/>
##### Simple `pipeline_control` unit

[[figures/pipe_ctrl_simple.png|width=600px]]

The figure above presents an implementation of a pipeline control unit. This implementation contains one flipflop and one AND gate per stage. The flipflop registers whether the stage contains valid data and the gate enables the pipeline stage to register its next data. The OR gate at the end of the pipeline enables the pipeline to prepare its next result even if the output stream is not ready to accept data. When the input stream does not have valid data, the pipeline continues to operate. In this case the pipeline dose not consume input data, but the data that is already in the pipeline will continue to move towards the output allowing all results to be drained. 

If it can be assume that the output stream will always be ready to accept data, then the `pipelin_control` unit does not need to support back pressure, the `tx_ready` signal can be set constantly to 1, the gates can be optimised away and the `pipeline_control` unit reduces to a shift register, an implementation often used in practice.

<a name="limitations_of_the_simple_pipeline"/>
##### Limitations of the simple pipeline

For many applications the simple data processing pipeline presented above gives us what we need, but there are applications where that is not enough. The main limitations of the simple pipeline comes for the following assumptions it makes about the application:
* Data processing in a stage takes exactly one clock cycle - we cannot have a stage where processing takes more than one clock cycle or take variable number of cycles
* For each consumed data a stage produces immediately exactly one data (single rate) - we cannot have a stage that consumes one data and produces more that one data or a stage that needs to consume more than one data in order to produce a single data (multi rate)

We will modify the pipeline design such that these two limitations are avoided.

<a name="pipeline_control_cell"/>
##### Pipeline control cell

The `pipeline_control` unit can be seen as a regular structure of sequentially connected cells. One such a cell is shown in the next figure. 

[[figures/pipe_ctrl_cell_simple.png|width=250px]]

A cell connects to the previous cell and to the next cell via input and output handshake interface. Cell _i_ connects to cell _i+1_ via its output handshake interface (`ready[i]`, `valid[i]`), where `valid[i]` informs the next cell whether stage _i_ has valid data, and  `ready[i]` informs cell _i_ whether the next stage is ready to accept new data. Cell _i_ connect to cell _i-1_ via its input handshake interface (`ready[i-1]`, `valid[i-1]`), where `valid[i-1]` informs cell _i_ whether the previous stage has valid data, and the `ready[i-1]` informs the previous cell that stage _i_ is ready to accept new data.

How can we modify this cell such that to avoid the limitations of the simple pipeline? 

<a name="cell_with_consumption_control"/>
##### Cell with consumption control

The next figure presents a modification of the simple cell that gives control over the stage data consumption. A new signal `stop_rx[i]` is introduced. If this signal is 0, the cell operates as before. If the signal is 1, the cell is decoupled for the previous cell and can run independently of it. The meaning of the signal `stop_rx[i]` can be defined as "I will not be consuming data". The processing stage can use this signal to tell its control cell that it does not require input data in the next clock cycle so the stage can be enabled irrespectively of the state of the previous stage. The previous stage will see the stage as not ready, and will keep its data waiting to be consumed. 

[[figures/pipe_ctrl_cell_stop_rx.png|width=350px]]

Using this feature we can implement, for example, a stage which consumes single data from the previous stage and produces multiple data by activating its `stop_rx[i]` signal.

<a name="cell_with_production_control"/>
##### Cell with production control

The next figure presents a modification of the simple cell that gives control over the stage data production. A new signal `stop_tx[i]` is introduced. If this signal is 0, the cell operates as before. If the signal is 1, the cell is decoupled from the next cell and can run independently of it. The meaning of the `stop_tx[i]` signal can be defined as "I will not be producing data". The processing stage can use this signal to tell its control cell that it will not produce valid output in the next clock cycle so the stage can be enabled irrespectively of the state of the next stage. The next stage will see the stage as not valid and will wait it to produce valid data. 

The dashed connection between the output of the flipflop and the OR gate is optional. If present, it will enable the stage operation when the stage is empty. Usually this is referred to as _bubble compression_.

[[figures/pipe_ctrl_cell_stop_tx.png|width=350px]]

Using this feature we can implement, for example, a stage which consumes multiple data without producing anything and then produces a single data.

<a name="modified_control_cell"/>
##### Modified control cell

When we combine the two modifications of the simple control cell presented above, the modification that allows for consumption control and the modification that allows for production control, we get the modified control cell presented in the figure below. This cell interfaces its processing stage via three signals: the `en[i]` signal which enables the processing stage in the next clock cycle, and the `stop_rx[i]` and `stop_tx[i]` signals which allow the processing stage to control its data consumption and production in the next clock cycle.  

[[figures/pipe_ctrl_cell_full.png|width=450px]]

<a name="modified_pipeline_control_unit"/>
##### Modified pipeline control unit

If we chain the modified cells we get the following regular structure that is used to build the modified `pipeline_control` unit.

[[figures/pipe_ctrl_chain_full.png|width=700px]]

The handshake signals at the beginning and at the end of the chain are directly connected to the `pipeline_control` unit input and output handshake interfaces (`rx_ready`, `rx_valid`) and (`tx_ready`, `tx_valid`).

<a name="modified_generalised_pipeline"/>
##### Modified generalised pipeline

[[figures/pipe_full.png|width=600px]]

The figure above shows how we can use our modified `pipeline_control` unit for building a generalised pipeline. Every stage in this pipeline can be a finite state machine (FSM) that advances through its states only when enabled by `en[i]`. The FSM can control its data consumption and production rate on a clock by clock basis via the `stop_rx[i]` and `stop_tx[i]` signals. It is important to note that the `stop_rx[i]` and `stop_tx[i]` signals **must be registered** with the FSM output in order to avoid the creation of combinatorial loops.

In some stages where control over the production or consumption rate is not needed, the `stop_rx[i]` or/and `stop_tx[i]` can be set to 0 and not used. If all `stop_rx[i]` and `stop_tx[i]` signals are set to 0, the pipeline control reduces to the simple `pipeline_control` unit.

---
<a name="pipeline_control"/>
#### `pipeline_control`

Footprint:
```python
pipeline_control(rst, clk, rx_rdy, rx_vld, tx_rdy, tx_vld, stage_enable, stop_rx=None, stop_tx=None)
```

Example 1:

Simple pipeline. The full example can be found in `examples/pipline_control_simple.py`

Two's complement conversion of a binary number
```python
    DATA_WIDTH = len(rx_dat)
    NUM_STAGES = 3

    stage_en = Signal(intbv(0)[NUM_STAGES:])

    pipe_ctrl = pipeline_control( rst = rst,
                                  clk = clk,
                                  rx_vld = rx_vld,
                                  rx_rdy = rx_rdy,
                                  tx_vld = tx_vld,
                                  tx_rdy = tx_rdy,
                                  stage_enable = stage_en)

    s0_dat = Signal(intbv(0)[DATA_WIDTH:])

    @always_seq(clk.posedge, reset=rst)
    def stage_0():
        ''' Register input data'''
        if (stage_en[0]):
            s0_dat.next = rx_dat

    s1_dat = Signal(intbv(0)[DATA_WIDTH:])

    @always_seq(clk.posedge, reset=rst)
    def stage_1():
        ''' Invert data'''
        if (stage_en[1]):
            s1_dat.next = ~s0_dat

    s2_dat = Signal(intbv(0)[DATA_WIDTH:])

    @always_seq(clk.posedge, reset=rst)
    def stage_2():
        ''' Add one to data'''
        if (stage_en[2]):
            s2_dat.next = s1_dat + 1

    @always_comb
    def comb():
        tx_dat.next = s2_dat.signed()
```

Example 2:

An example how to use the pipeline_control signal `stop_rx` for creating a pipeline that produces more data than it consumes. The full example can be found in `examples/pipline_control_stop_rx.py`

For every received input data A, generate a sequence of 4 output data 2*A, 2*(A+1), 2*(A+2), 2*(A+3)
```python
    DATA_WIDTH = len(rx_dat)
    NUM_STAGES = 3

    stage_en = Signal(intbv(0)[NUM_STAGES:])
    stop_rx = Signal(intbv(0)[NUM_STAGES:])

    pipe_ctrl = pipeline_control( rst = rst,
                                  clk = clk,
                                  rx_vld = rx_vld,
                                  rx_rdy = rx_rdy,
                                  tx_vld = tx_vld,
                                  tx_rdy = tx_rdy,
                                  stage_enable = stage_en,
                                  stop_rx = stop_rx)

    s0_dat = Signal(intbv(0)[DATA_WIDTH:])

    @always_seq(clk.posedge, reset=rst)
    def stage_0():
        ''' Register input data'''
        if (stage_en[0]):
            s0_dat.next = rx_dat

    s1_sum = Signal(intbv(0)[DATA_WIDTH+1:])
    s1_cnt = Signal(intbv(0, min=0, max=4))

    @always(clk.posedge)
    def stage_1():
        ''' Increment data'''
        if (rst):
            s1_cnt.next = 0
            stop_rx.next[1] = 0
        elif (stage_en[1]):
            # Count output data
            s1_cnt.next = (s1_cnt + 1) % 4

            if (s1_cnt == 0):
                s1_sum.next = s0_dat
            else:
                s1_sum.next = s1_sum.next + 1

            # Consume input data only after output data 0, 1, 2, and 3 have been produced
            if (s1_cnt == 3):
                stop_rx.next[1] = 0
            else:
                stop_rx.next[1] = 1
            ''' stop_rx[1] concerns the next data to be consumed by stage 1 - it determines whether 
                a data will be taken from the previous pipeline stage (stop_rx==0) or no data will be taken (stop_rx==1 ).
                The signals stop_rx and stop_tx must be registered '''

    s2_dat = Signal(intbv(0)[DATA_WIDTH+2:])

    @always_seq(clk.posedge, reset=rst)
    def stage_2():
        ''' Multiply by 2'''
        if (stage_en[2]):
            s2_dat.next = s1_sum * 2

    @always_comb
    def comb():
        tx_dat.next = s2_dat
```

Example 3:

An example how to use the pipeline_control signal `stop_tx` for creating a pipeline that consumes more data than it produces. The full example can be found in `examples/pipline_control_stop_tx.py`

Calculates the arithmetic mean of every 4 consecutive input numbers
```python
    DATA_WIDTH = len(rx_dat)
    NUM_STAGES = 3

    stage_en = Signal(intbv(0)[NUM_STAGES:])
    stop_tx = Signal(intbv(0)[NUM_STAGES:])

    pipe_ctrl = pipeline_control( rst = rst,
                                  clk = clk,
                                  rx_vld = rx_vld,
                                  rx_rdy = rx_rdy,
                                  tx_vld = tx_vld,
                                  tx_rdy = tx_rdy,
                                  stage_enable = stage_en,
                                  stop_tx = stop_tx)

    s0_dat = Signal(intbv(0)[DATA_WIDTH:])

    @always_seq(clk.posedge, reset=rst)
    def stage_0():
        ''' Register input data'''
        if (stage_en[0]):
            s0_dat.next = rx_dat

    s1_sum = Signal(intbv(0)[DATA_WIDTH+2:])
    s1_cnt = Signal(intbv(0, min=0, max=4))

    @always(clk.posedge)
    def stage_1():
        ''' Sum each 4 consecutive data'''
        if (rst):
            s1_cnt.next = 0
            stop_tx.next[1] = 1
        elif (stage_en[1]):
            # Count input data
            s1_cnt.next = (s1_cnt + 1) % 4

            if (s1_cnt == 0):
                s1_sum.next = s0_dat
            else:
                s1_sum.next = s1_sum.next + s0_dat

            # Produce result only after data 0, 1, 2, and 3 have been summed
            if (s1_cnt == 3):
                stop_tx.next[1] = 0
            else:
                stop_tx.next[1] = 1
            ''' stop_tx[1] concerns the data currently registered in stage 1 - it determines whether 
                the data will be sent to the next pipeline stage (stop_tx==0) or will be dropped (stop_tx==1 ).
                The signals stop_rx and stop_tx must be registered '''

    s2_dat = Signal(intbv(0)[DATA_WIDTH:])

    @always_seq(clk.posedge, reset=rst)
    def stage_2():
        ''' Divide by 4'''
        if (stage_en[2]):
            s2_dat.next = s1_sum // 4

    @always_comb
    def comb():
        tx_dat.next = s2_dat
```