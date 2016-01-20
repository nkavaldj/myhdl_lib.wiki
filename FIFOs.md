* [Synchronous FIFO](#fifopy)
* [Asynchronous FIFO](#fifoasyncpy)
* [Speculative FIFO](#fifospecpy)


<a name="fifopy"/>
### `fifo.py` Synchronous FIFO

Footprint:
```python
def fifo(rst, clk, full, we, din, empty, re, dout, afull=None, aempty=None, afull_th=None, aempty_th=None, ovf=None, udf=None, count=None, count_max=None, depth=None, width=None)
```

##### Parameters:
* `depth` - fifo depth, must be >= 1; if not set or set to `None` default value 2 is used
* `width` - data width in bits, must be >= 0; if not set or set to `None` the `din` width is used

##### Fearures:
* `we` when `full` does not change the fifo state - allows fifo to be connected to a handshake interface: `ready <= not full`, `we <= valid`
* `re` when `empty` does not change the fifo state - allows fifo to be connected to a handshake interface: `re <= ready`, `valid <= not empty`
* `width` can be 0 (fifo without data storage) - allows fifo to be used as event buffer
 
##### Optional features:
* `afull` - almost full flag (empty fifo positions <= `afull_th`). If left unconnected, logic is not instantiated
* `aempty` - almost empty flag (full fifo positions <= `aempty_th`). If left unconnected, logic is not instantiated
* `afull_th` - almost full threshold. Used only when `afull` is present. Can be set to constant or connected to a signal. If not set or set to `None` the default `depth//2` is used 
* `aempty_th` - almost empty threshold. Used only when `aempty` is present. Can be set to constant or connected to a signal. If not set or set to `None` the default `depth//2` is used 
* `count` - number of position currently occupied in the fifo 
* `count_max` - maximum value of `count` since the last reset
* `ovf` - overflow flag. Set at the first write into a full fifo, cleared at reset
* `udf` - underflow flag. Set at the first read from an empty fifo, cleared at reset


<a name="fifoasyncpy"/>
### `fifo_async.py` Asynchronous FIFO

Footprint:
```python
def fifo_async(wrst, rrst, wclk, rclk, wfull, we, wdata, rempty, re, rdata, depth=None, width=None)
```
<a name="fifospecpy"/>
### `fifo_speculative.py` Speculative FIFO

Footprint:
```python
def fifo_speculative(rst, clk, full, we, din, empty, re, dout, wr_commit=None, wr_discard=None, rd_commit=None, rd_discard=None, afull=None, aempty=None, count=None, afull_th=None, aempty_th=None, ovf=None, udf=None, count_max=None,  depth=None, width=None)
```
