<a name="handshakepy"/>
### `handshake.py` Handshake utilities
A set of utilities for synchronisation between multiple handshake interfaces
* [`hs_join` Handshake join/synchronise](#hs_join)
* [`hs_fork` Handshake fork/broadcast](#hs_fork)
* [`hs_mux` Handshake multiplexor](#hs_mux)
* [`hs_demux` Handshake demultiplexor](#hs_demux)
* [`hs_arbmux` Handshake arbiter multiplexor](#hs_arbmux)
* [`hs_arbdemux` Handshake arbiter demultiplexor](#hs_arbdemux)

---
<a name="hs_join"/>
#### `hs_join` Handshake join/synchronise

Footprint:
```python
hs_join(ls_hsi, hso)
```

Combinatorial circuit that synchronises a number of source handshake interfaces with single sink handshake interface. Typical use case would be a module that receives synchronously data from multiple data sources: data from all sources is transferred simultaneously to the receiving module only when all sources have valid data and the module is ready to receive. The number of sources is determined by the length of the list supplied as first parameter ```ls_hsi```. This list contains input handshake tuples ```(ready, valid)```. The output ```hso``` is also a handshake tuple.

Example:
```python
N = 3 # Number of input handshake interfaces
ready_in = [Signal(bool(0)) for _ in range(N)]
valid_in = [Signal(bool(0)) for _ in range(N)]
# Output handshake interface
ready_out = Signal(bool(0))
valid_out = Signal(bool(0))

inst = hs_join(ls_hsi=[(ready_in[0], valid_in[0]), 
                       (ready_in[1], valid_in[1]), 
                       (ready_in[2], valid_in[2])],
               hso=(ready_out, valid_out))
``` 
---
<a name="hs_fork"/>
#### `hs_fork` Handshake fork/broadcast

Footprint:
```python
hs_fork(hsi, ls_hso)
```

Combinatorial circuit that synchronises single source handshake interface with a number sink handshake interfaces. Typical use case would be a module that sends synchronously data to multiple sinks: data is transferred from the module to all the sinks simultaneously only when all sinks are ready to receive and the module has valid data. The number of sinks is determined by the length of the list supplied as second parameter ```ls_hso```. This list contains output handshake tuples ```(ready, valid)```. The input ```hsi``` is also a handshake tuple.

Example:
```python
# Input handshake interface
ready_in = Signal(bool(0))
valid_in = Signal(bool(0))
N = 3 # Number of output handshake interfaces
ready_out = [Signal(bool(0)) for _ in range(N)]
valid_out = [Signal(bool(0)) for _ in range(N)]

inst = hs_fork(hsi=(ready_in, valid_in),
               ls_hso=[(ready_out[0], valid_out[0]),
                       (ready_out[1], valid_out[1]),
                       (ready_out[2], valid_out[2]) ])
``` 
---
<a name="hs_mux"/>
#### `hs_mux` Handshake multiplexor

Footprint:
```python
hs_mux(sel, ls_hsi, hso)
```

Combinatorial multiplexer of handshake interfaces. The input ```sel``` provides an index that selects an element form the list ```ls_hsi``` of input handshake tuples ```(ready, valid)```. The selected tuple is connects to the output handshake interface ```hso```, which is also supplied as a handshake tuple. The input interfaces that are not selected will have their ```ready``` signal deactivated (set to 0). If no input is selected, e.g. index out of range, the ```valid``` signal of the output interface will be deactivated (set to 0). 

Example:
```python
N = 3 # Number of input handshake interfaces
select = Signal(intbv(0, min=0, max=N))
ready_in = [Signal(bool(0)) for _ in range(N)]
valid_in = [Signal(bool(0)) for _ in range(N)]
# Output handshake interface
ready_out = Signal(bool(0))
valid_out = Signal(bool(0))

inst = hs_mux(sel=select, 
              ls_hsi=[(ready_in[0], valid_in[0]), 
                      (ready_in[1], valid_in[1]), 
                      (ready_in[2], valid_in[2])], 
              hso=(ready_out, valid_out))
``` 

---
<a name="hs_demux"/>
#### `hs_demux` Handshake demultiplexor

Footprint:
```python
hs_demux(sel, hsi, ls_hso)
```

Example:
```python
# Input handshake interface
ready_in = Signal(bool(0))
valid_in = Signal(bool(0))
N = 3 # Number of output handshake interfaces
select = Signal(intbv(0, min=0, max=N))
ready_out = [Signal(bool(0)) for _ in range(N)]
valid_out = [Signal(bool(0)) for _ in range(N)]

inst = hs_demux(select, (ready_in, valid_in), [ (ready_out[0], valid_out[0]),
                                                (ready_out[1], valid_out[1]),
                                                (ready_out[2], valid_out[2]) ])
``` 
---
<a name="hs_arbmux"/>
#### `hs_arbmux` Handshake arbiter multiplexor

Footprint:
```python
hs_arbmux(rst, clk, ls_hsi, hso, sel, ARBITER_TYPE="priority")
```

Example:
```python
rst = Signal(bool(0))
clk = Signal(bool(0))
N = 3 # Number of input handshake interfaces
ready_in = [Signal(bool(0)) for _ in range(N)]
valid_in = [Signal(bool(0)) for _ in range(N)]
# Output handshake interface
ready_out = Signal(bool(0))
valid_out = Signal(bool(0))
select_out = Signal(intbv(0, min=0, max=N))

inst = hs_arbmux(rst, clk, [ (ready_in[0], valid_in[0]), 
                             (ready_in[1], valid_in[1]), 
                             (ready_in[2], valid_in[2]) ], (ready_out, valid_out), select_out, ARBITER_TYPE="priority")
``` 
---
<a name="hs_arbdemux"/>
#### `hs_arbdemux` Handshake arbiter demultiplexor

Footprint:
```python
hs_arbdemux(rst, clk, hsi, ls_hso, sel, ARBITER_TYPE="priority")
```

Example:
```python
rst = Signal(bool(0))
clk = Signal(bool(0))
# Input handshake interface
ready_in = Signal(bool(0))
valid_in = Signal(bool(0))
N = 3 # Number of output handshake interfaces
ready_out = [Signal(bool(0)) for _ in range(N)]
valid_out = [Signal(bool(0)) for _ in range(N)]
select_out = Signal(intbv(0, min=0, max=N))

inst = hs_arbdemux(rst, clk, (ready_in, valid_in), [ (ready_out[0], valid_out[0]),
                                                     (ready_out[1], valid_out[1]),
                                                     (ready_out[2], valid_out[2]) ], select_out, ARBITER_TYPE="priority")
``` 