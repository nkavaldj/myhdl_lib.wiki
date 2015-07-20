<a name="muxpy"/>
### `mux.py` Generic multiplexing

* [`mux` Multiplexer](#mux)
* [`demux` Demultiplexer](#demux)
* [`ls_mux` List/struct multiplexer](#ls_mux)
* [`ls_demux` List/struct demultiplexer](#ls_demux)
* [`bitslice_select` Bit-slice selector](#bitslice_select)
* [`byteslice_select` Byte-slice selector](#byteslice_select)


---
<a name="mux"/>
#### `mux` Multiplexer

Combinatorial multiplexer that can take any number of inputs of any signal type (e.g. bool, intbv, modbv)

Example:
```python
N = 3            # Some number of inputs
T = intbv(0)[8:] # Some type, e.g. bool, intbv, modbv

din = [Signal(T) for _ in range(N)]
dout = Signal(T)
select = Signal(intbv(0, min=0, max=N))

inst = mux(select, din, dout)
```
---
<a name="demux"/>
#### `demux` Demultiplexer

Combinatorial demultiplexer that can take any number of outputs of any signal type (e.g. bool, intbv, modbv)

Example:
```python
N = 3            # Some number of outputs
T = intbv(0)[8:] # Some type, e.g. bool, intbv, modbv

din = Signal(T)
dout = [Signal(T) for _ in range(N)]
select = Signal(intbv(0, min=0, max=N))

inst = demux(select, din, dout)
```
---
<a name="ls_mux"/>
#### `ls_mux` List/struct multiplexer

If data structure is represented by a list of signals, then `ls_mux` multiplexes data structures. 
All list must have the same size.
For each signal in the list `ls_mux` instantiates a combinatorial multiplexer, as all of them are controlled by common selector.

Example:
```python
N = 3   # Some number if inputs
T = [bool(0), intbv(0)[8:], modbv(0)[5:]] # List of types, used as struct prototype

din = [[Signal(t) for t in T] for _ in range(N)]
dout = [Signal(t) for t in T]
select = Signal(intbv(0, min=0, max=N))

inst = ls_mux(select, din, dout)
```
---
<a name="ls_demux"/>
#### `ls_demux` List/struct demultiplexer

If data structure is represented by a list of signals, then `ls_demux` demultiplexes data structures.
All list must have the same size.
For each signal in the list `ls_demux` instantiates a combinatorial demultiplexer, as all of them are controlled by common selector.

Example:
```python
N = 3     # Some number of outputs
T = [bool(0), intbv(0)[8:], modbv(0)[5:]]    # List of types, used as struct prototype

din = [Signal(t) for t in T]
dout = [[Signal(t) for t in T] for _ in range(N)]
select = Signal(intbv(0, min=0, max=N))

inst = ls_mux(select, din, dout)
```
---
<a name="bitslice_select"/>
#### `bitslice_select` Bit-slice selector

Combinatorial bit-slice selector. Takes as input and output bit-vectors of any size with the restriction that input size >= output size. The `bitslice_select` assigns the output with a bit-slice taken from the input at bit position selected by the input bit_offset.

Example:
```python
INPUT_BITS = 20
SLICE_BITS = 3   # Must be <= INPUT_BITS
MAX_OFFSET = INPUT_BITS - SLICE_BITS

din = Signal(intbv(0)[INPUT_BITS:])
dout = Signal(intbv(0)[SLICE_BITS:])
bit_offset = Signal(intbv(0, min=0, max=MAX_OFFSET+1)

inst =  bitslice_select(bit_offset, din, dout)
```
---
<a name="byteslice_select"/>
#### `byteslice_select` Byte-slice selector

Combinatorial byte-slice selector. Input and output are bit-vectors of any size with the restriction that both must contain complete number of bytes and input size >= output size. The `byteslice_select` assigns the output with a slice taken from the input at the byte offset selected by the input byte_offset.

Example:
```python
INPUT_BYTES = 8
SLICE_BYTES = 3   # Must be <= INPUT_BYTES
MAX_OFFSET = INPUT_BYTES - SLICE_BYTES

din = Signal(intbv(0)[INPUT_BYTES*8:])
dout = Signal(intbv(0)[SLICE_BYTES*8:])
byte_offset = Signal(intbv(0, min=0, max=MAX_OFFSET+1)

inst = byteslice_select(byte_offset, din, dout)
```