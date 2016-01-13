<a name="pipelinepy"/>
### `pipeline_control.py` Pipeline control unit

Generic synchronisation unit for data processing pipelines. Synchronises the operation of the pipeline stages.  

* [Data processing pipeline](#pipeline_simple) 
* [`pipeline_control` Pipeline control unit](#pipeline_control)

---
<a name="pipeline_simple"/>
#### Data processing pipeline
Data processing pipeline is unit that operates on a stream of data. It takes data from an input stream, applies some application dependent processing on the data and sends the result on an output stream. The processing is split in number of sequential steps, each step executed by a separate pipeline stage. We will assume that the input stream and output stream are controlled by a simple handshake interface.

When building a data processing pipeline we usually have two concerns: 
* what data processing to be done in each pipeline stage
* how to synchronise the operation of the pipeline stages

While the data processing is an application dependent concern, the pipeline stages synchronisation usually is not application dependent and allows one and the same generic solution to be used for different applications. We can encapsulate this solution in a generic reusable module called `pipeline_control`.

The figure below shows a simple generalised data processing pipeline. The data processing path is shown shaded and the synchronisation logic is encapsulated in the `pipeline_control` unit. The data processing path consists of sequence of pipeline stages, as the output of one stage is input for the next stage. Stage _i_ takes the result produced by stage _i-1_, applies a combinatorial function `comb_i` on it, and registers the output in `reg_i` from where the next stage _i+1_ will take it. Thus a stage consist of a combinatorial function and a register for the result. The combinatorial function is optional, it can be skipped as in the case of stage 0, but the register is mandatory.

The `pipeline_control` unit synchronises the data movement in the pipeline. Input data `rx_data` is consumed only when the stream has valid data (`rx_valid` is 1) and when the pipeline is ready to accept it (`rx_ready` is 1). Output data `tx_data` is produced only when the pipeline has valid data (`tx_valid` is 1) and when the stream is ready to accept it (`tx_ready` is 1). Inside the pipeline data movement is controlled by the `en[i]` signals which enable the registration of the result of stage _i_.

[[figures/pipe_simple.png|width=600px]]

[[figures/pipe_ctrl_simple.png|width=600px]]

[[figures/pipe_ctrl_cell_simple.png|width=250px]]

[[figures/pipe_ctrl_cell_stop_rx.png|width=350px]]

[[figures/pipe_ctrl_cell_stop_tx.png|width=350px]]

[[figures/pipe_ctrl_cell_full.png|width=450px]]

[[figures/pipe_ctrl_chain_full.png|width=700px]]

[[figures/pipe_full.png|width=600px]]

---
<a name="pipeline_control"/>
#### `pipeline_control`

Footprint:
```python
pipeline_control(rst, clk, rx_rdy, rx_vld, tx_rdy, tx_vld, stage_enable, stop_rx=None, stop_tx=None)
```