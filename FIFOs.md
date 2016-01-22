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
The asynchronous FIFO design uses Gray codes and is based on the design described in:
> Clifford E. Cummings, "Simulation and Synthesis Techniques for Asynchronous FIFO Design," SNUG 2002 (Synopsys Users Group Conference, San Jose, CA, 2002) User Papers, March 2002, Section TB2, 2nd paper. Also available at www.sunburst-design.com/papers 


Footprint:
```python
def fifo_async(wrst, rrst, wclk, rclk, wfull, we, wdata, rempty, re, rdata, depth=None, width=None)
```

##### Parameters:
* `depth` - fifo depth, must be power of 2 and >=4; if not set or set to `None` default value 4 is used
* `width` - data width in bits, must be >= 0; if not set or set to `None` the `wdata` width is used

##### Fearures:
* `we` when `wfull` does not change the fifo state - allows fifo to be connected to a handshake interface: `ready <= not wfull`, `we <= valid`
* `re` when `rempty` does not change the fifo state - allows fifo to be connected to a handshake interface: `re <= ready`, `valid <= not rempty`
* `width` can be 0 (fifo without data storage) - allows fifo to be used as event buffer


<a name="fifospecpy"/>
### `fifo_speculative.py` Speculative FIFO

Footprint:
```python
def fifo_speculative(rst, clk, full, we, din, empty, re, dout, wr_commit=None, wr_discard=None, rd_commit=None, rd_discard=None, afull=None, aempty=None, count=None, afull_th=None, aempty_th=None, ovf=None, udf=None, count_max=None,  depth=None, width=None)
```

Speculative FIFO is a FIFO that supports _speculative write_ and _speculative read_ operations.

[[figures/fifo_spec.png|width=700px]]

#### Speculative write
Speculative write operation can be used for writing in the FIFO data for which we are not sure yet whether they should go in the FIFO or should be dropped. For example, when receiving a network packet we want to store it somewhere, but until we receive the checksum at the end of the packet we do not know whether the packet is correct and should be processed or it is corrupted and should be dropped. The speculative FIFO gives the opportunity to write the data into the FIFO and postpone the decision whether these data should appear at the FIFO's output for reading or should be dropped. 

In respect of the speculative write, the FIFO can be seen as consisting of two areas: _speculative write area_ and _FIFO area_. All data written into the FIFO go in the speculative write area, where it is stored temporarily. While there, the data is not visible from the read side of the FIFO, which means that the reader can see an empty FIFO even when there is data in the speculative write area. From the speculative write area the data is either moved to the FIFO area, from where it can be read, or it is dropped, in which case data is lost. The choice can be made at any moment and it concerns all the data in the speculative write area.

As with ordinary FIFO, to write data in the FIFO we use the write enable signal `we`. This is the only way to write data in the speculative FIFO, as all written data go in the speculative write area of the FIFO. The speculative FIFO adds two new signals to the write interface of ordinary FIFO: `wr_commit`, `wr_discard`. Activating `wr_commit` signal for one clock cycle moves all data from the speculative write area to the FIFO area. Activating `wr_discard` signal for one clock cycle drops all the data from the speculative write area. Thus, after activating the `wr_commit` or `wr_discard` signal, the speculative write area will be empty. It should be noted that the execution of the two commands takes one clock cycle and does not involve physical movement of data, but only pointer updates. If both signals `wr_commit` and `wr_discard` are activate at the same time, `wr_discard` wins and the data is dropped. If `wr_commit` or/and `wr_discard` are activated while `we`, the data currently being written is affected and is either written directly in the FIFO area or is dropped.

#### Speculative read
Speculative read operation can be used for reading from the FIFO data for which we are not sure yet whether they should be removed from the FIFO or they should be returned back in the FIFO. For example, when sending a network packet we need to read its content, but until the packet reception is confirmed we do not know whether the content should be dropped or it should be read again for retransmission. The speculative FIFO gives the opportunity to read data from the FIFO and postpone the decision whether these data should be removed from the FIFO or should reappear in the FIFO for another reading. 

In respect to the speculative read, the speculative FIFO can be seen as consisting of two areas: _FIFO area_ and _speculative read area_. Only the data that is in the FIFO area can be read. When data is read, it is moved from the FIFO area to the speculative read area, where it is stored temporary. While there, the data is not visible from the read side of the FIFO. The reader will see an empty FIFO when the FIFO area is empty. From the speculative read area the data is either dropped, in which case it is lost, or it is returned in the FIFO area for another read. The choice can be made at any moment and it concerns all the data in the speculative read area.

As with ordinary FIFO, to read data from the FIFO we use the read enable signal `re`. This is the only way to read data from the speculative FIFO, as all read data go in the speculative read area of the FIFO. The speculative FIFO adds two more signals to the read interface of ordinary FIFO: `rd_commit` and `rd_discard`. Activating the `rd_commit` signal for one clock cycle drops all data from the speculative read area. Activating the `rd_discard` signal moves all data from the speculative read area to the FIFO area and makes them again available for reading. These data will be the next data to be read. After activating the `rd_commit` or `rd_discard` signal, the speculative read area will be empty. It should be noted that the execution of the two commands takes one clock cycle and does not involve physical movement of data, but only pointer updates. If both signals `rd_commit` and `rd_discard` are activated at the same time, `rd_discard` wins and the data is returned in the FIFO area for another read. If `rd_commit` or/and `rd_discard` are activated while `re`, the data being read is affected and is either dropped or left in the FIFO area.

##### Parameters:
* `depth` - fifo depth, must be >= 2; if not set or set to `None` default value 2 is used
* `width` - data width in bits, must be >= 1; if not set or set to `None` the `din` width is used

##### Fearures:
* `we` when `full` does not change the fifo state - allows fifo to be connected to a handshake interface: `ready <= not full`, `we <= valid`
* `re` when `empty` does not change the fifo state - allows fifo to be connected to a handshake interface: `re <= ready`, `valid <= not empty`
* `width` can be 0 (fifo without data storage) - allows fifo to be used as event buffer
 
##### Optional features:
* `afull` - almost full flag (the number of data that can be written <= `afull_th`). If left unconnected, logic is not instantiated
* `aempty` - almost empty flag (the number of data that can be read <= `aempty_th`). If left unconnected, logic is not instantiated
* `afull_th` - almost full threshold. Used only when `afull` is present. Can be set to constant or connected to a signal. If not set or set to `None` the default `depth//2` is used 
* `aempty_th` - almost empty threshold. Used only when `aempty` is present. Can be set to constant or connected to a signal. If not set or set to `None` the default `depth//2` is used 
* `count` - number of position currently occupied in the fifo 
* `count_max` - maximum value of `count` since the last reset
* `ovf` - overflow flag. Set at the first write into a full fifo, cleared at reset
* `udf` - underflow flag. Set at the first read from an empty fifo, cleared at reset

##### Notes:
* The FIFO depth is shared between the three FIFO area: speculative write area, FIFO area, and speculative read area
* The FIFO becomes full when the number of data in the three areas, speculative write area, FIFO area, and speculative read area, adds to the FIFO depth 
* The FIFO becomes empty when the FIFO area becomes empty
* The speculative FIFO can be full and empty at the same time - when the FIFO area is empty, but the data in the speculative write area and the speculative read area adds to the FIFO depth.
 
