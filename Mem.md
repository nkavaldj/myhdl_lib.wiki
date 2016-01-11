<a name="mempy"/>
### `mem.py` Memory models

Models of different types of memories that follow the Xilinx memory design guidelines and naming conventions. 

* [`rom` ROM](#rom)
* [`ram_sp_rf` RAM, Single-Port, Read-First](#ram_sp_rf)
* [`ram_sp_wf` RAM, Single-Port, Write-First](#ram_sp_wf)
* [`ram_sp_ar` RAM, Single-Port, Asynchronous Read](#ram_sp_ar)
* [`ram_sdp_rf` RAM, Simple-Dual-Port, Read-First](#ram_sdp_rf)
* [`ram_sdp_wf` RAM, Simple-Dual-Port, Write-First](#ram_sdp_wf)
* [`ram_sdp_ar` RAM, Simple-Dual-Port, Asynchronous Read](#ram_sdp_ar)
* [`ram_dp_rf` RAM, Dual-Port, Read-First](#ram_dp_rf)
* [`ram_dp_wf` RAM, Dual-Port, Write-First](#ram_dp_wf)
* [`ram_dp_ar` RAM, Dual-Port, Asynchronous Read](#ram_dp_ar)

---
<a name="rom"/>
#### `rom` ROM

Footprint:
```python
rom(addr, dout, CONTENT)
```
---
<a name="ram_sp_rf"/>
#### `ram_sp_rf` RAM, Single-Port, Read-First

Footprint:
```python
ram_sp_rf(clk, we, addr, di, do)
```
---
<a name="ram_sp_wf"/>
#### `ram_sp_wf` RAM, Single-Port, Write-First

Footprint:
```python
ram_sp_wf(clk, we, addr, di, do)
```
---
<a name="ram_sp_ar"/>
#### `ram_sp_ar` RAM, Single-Port, Asynchronous Read

Footprint:
```python
ram_sp_ar(clk, we, addr, di, do)
```
---
<a name="ram_sdp_rf"/>
#### `ram_sdp_rf` RAM, Simple-Dual-Port, Read-First

Footprint:
```python
ram_sdp_rf(clk, we, addrw, addrr, di, do)
```
---
<a name="ram_sdp_wf"/>
#### `ram_sdp_wf` RAM, Simple-Dual-Port, Write-First

Footprint:
```python
ram_sdp_wf(clk, we, addrw, addrr, di, do)
```
---
<a name="ram_sdp_ar"/>
#### `ram_sdp_ar` RAM, Simple-Dual-Port, Asynchronous Read

Footprint:
```python
ram_sdp_ar(clk, we, addrw, addrr, di, do)
```
---
<a name="ram_dp_rf"/>
#### `ram_dp_rf` RAM, Dual-Port, Read-First

Footprint:
```python
ram_dp_rf(clka, clkb, wea, web, addra, addrb, dia, dib, doa, dob)
```
---
<a name="ram_dp_wf"/>
#### `ram_dp_wf` RAM, Dual-Port, Write-First

Footprint:
```python
ram_dp_wf(clka, clkb, wea, web, addra, addrb, dia, dib, doa, dob)
```
---
<a name="ram_dp_ar"/>
#### `ram_dp_ar` RAM, Dual-Port, Asynchronous Read

Footprint:
```python
ram_dp_ar(clka, clkb, wea, web, addra, addrb, dia, dib, doa, dob)
```