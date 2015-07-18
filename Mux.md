<a name="muxpy"/>
### `mux.py` Multiplexing

* [`mux` Generic multiplexer](Mux/#mux)
* [`demux` Generic demultiplexer](#demux)
* [`ls_mux` Generic list/struct multiplexer](#ls_mux)
* [`ls_demux` Generic list/struct demultiplexer](#ls_demux)
* [`bitslice_select` Generic bit-slice selector](#bitslice_select)
* [`byteslice_select` Generic byte-slice selector](#byteslice_select)


---
<a name="mux"/>
#### `mux` Generic multiplexer

Example:
```python
N = 3            # Some number
T = intbv(0)[8:] # Some type, e.g. bool, intbv, modbv

din = [Signal(T) for _ in range(N)]
dout = Signal(T)
select = Signal(intbv(0, min=0, max=N))

inst = mux(select, din, dout)
```
---
<a name="demux"/>
#### `demux` Generic demultiplexer

Example:
```python
N = 3            # Some number
T = intbv(0)[8:] # Some type, e.g. bool, intbv, modbv

din = Signal(T)
dout = [Signal(T) for _ in range(N)]
select = Signal(intbv(0, min=0, max=N))

inst = demux(select, din, dout)
```
---
<a name="ls_mux"/>
#### `ls_mux` Generic list/struct multiplexer
If data structure is represented by a list of signals, then `ls_mux` multiplexes data structures.

Example:
```python
N = 3   # Some number
T = [bool(0), intbv(0)[8:], modbv(0)[5:]] # List of types, used as struct prototype

din = [[Signal(t) for t in T] for _ in range(N)]
dout = [Signal(t) for t in T]
select = Signal(intbv(0, min=0, max=N))

inst = ls_mux(select, din, dout)
```
---
<a name="ls_demux"/>
#### `ls_demux` Generic list/struct demultiplexer
If data structure is represented by a list of signals, then `ls_demux` demultiplexes data structures.

Example:
```python
N = 3     # Some number
T = [bool(0), intbv(0)[8:], modbv(0)[5:]]    # List of types, used as struct prototype

din = [Signal(t) for t in T]
dout = [[Signal(t) for t in T] for _ in range(N)]
select = Signal(intbv(0, min=0, max=N))

inst = ls_mux(select, din, dout)
```
---
<a name="bitslice_select"/>
#### `bitslice_select` Generic bit-slice selector

Example:
```python
INPUT_BITS = 20
SLICE_BITS = 3   # Must be <= INPUT_BITS
MAX_OFFSET = INPUT_BITS - SLICE_BITS

din = Signal(intbv(0)[INPUT_BITS:])
slice = Signal(intbv(0)[SLICE_BITS:])
bit_offset = Signal(intbv(0, min=0, max=MAX_OFFSET+1)

inst =  byteslice_select(bit_offset, din, slice)
```
---
<a name="byteslice_select"/>
#### `byteslice_select` Generic byte-slice selector

Example:
```python
INPUT_BYTES = 8
SLICE_BYTES = 3   # Must be <= INPUT_BYTES
MAX_OFFSET = INPUT_BYTES - SLICE_BYTES

din = Signal(intbv(0)[INPUT_BYTES*8:])
slice = Signal(intbv(0)[SLICE_BYTES*8:])
byte_offset = Signal(intbv(0, min=0, max=MAX_OFFSET+1)

inst = byteslice_select(byte_offset, din, slice)
```