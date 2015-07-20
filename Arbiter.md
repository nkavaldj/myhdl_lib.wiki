<a name="arbiterpy"/>
### `arbiter.py` Arbitration 
* [`arbiter_priority` Priority arbiter](#priority)
* [`arbiter_roundrobin` Roundrobin arbiter](#roundrobin)
* [`arbiter` Selectable arbiter type ](#arbiter)

---
<a name="priority"/>
#### `arbiter_priority` Priority arbiter

Footprint:
```python
arbiter_priority(req_vec, gnt_vec=None, gnt_idx=None, gnt_vld=None)
```

Combinatorial circuit that looks in a bit-vector `req_vec` for the least significant bit set to 1, and activates `gnt_vld` if bit is found. It outputs the position of the bit as one-hot `gnt_vec` or index `gnt_idx`. The use of `gnt_vec`, `gnt_idx`, and `gnt_vld` is optional.


Example:
```python
N = 5 # Some number of requests

requests = Signal(intbv(0))[N:]
grants = Signal(intbv(0))[N:]
grant_index = Signal(intbv(0), min=0, max=N)
grant_valid = Signal(bool(0))

inst = arbiter_priority(requests, grants, grant_index, grant_valid)
``` 
---
<a name="roundrobin"/>
#### `arbiter_roundrobin` Roundrobin arbiter

Footprint:
```python
arbiter_roundrobin(rst, clk, req_vec, gnt_vec=None, gnt_idx=None, gnt_vld=None, gnt_rdy=None)
```

Combinatorial circuit that looks in a bit-vector `req_vec` for the highest priority bit set to 1, and activates `gnt_vld` if bit is found. It outputs the position of the bit as one-hot `gnt_vec` or index `gnt_idx`. 
The priority changes dynamically. After reset req_vec[0] is with highest priority. Then priority changes in every clock cycle where a valid grant is acknowledged by `gnt_rdy`. If req_vec[i] is granted and acknowledged, it takes lowest priority and req_vec[i+1] takes highest priority (in circular fashion). The use of `gnt_vec`, `gnt_idx`, and `gnt_vld` is optional.

Example:
```python
N = 5 # Some number of requests

rst = Signal(bool(0))
clk = Signal(bool(0))
requests = Signal(intbv(0))[N:]
grants = Signal(intbv(0))[N:]
grant_index = Signal(intbv(0), min=0, max=N)
grant_valid = Signal(bool(0))
grant_ready = Signal(bool(0))

inst = arbiter_roundrobin(rst, clk, requests, grants, grant_index, grant_valid, grant_ready)
``` 

---
<a name="arbiter"/>
#### `arbiter` Selectable arbiter type 

Footprint:
```python
arbiter(rst, clk, req_vec, gnt_vec=None, gnt_idx=None, gnt_vld=None, gnt_rdy=None, ARBITER_TYPE="priority")
```

A wrapper that provides common arbiter interface whit parameter `ARBITER_TYPE` that selects the arbiter implementation. The valid selectors are: `"priority"` and `"roundrobin"`

Example:
```python
N = 5 # Some number of requests

rst = Signal(bool(0))
clk = Signal(bool(0))
requests = Signal(intbv(0))[N:]
grants = Signal(intbv(0))[N:]

inst = arbiter(rst, clk, requests, grants, ARBITER_TYPE="priority")
``` 