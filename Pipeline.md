<a name="pipelinepy"/>
### `pipeline_control.py` Pipeline control unit
* [`pipeline_control` Pipeline control unit](#pipeline_control)

---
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