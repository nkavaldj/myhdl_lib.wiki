<a name="handshakepy"/>
### `handshake.py` Handshake utilities
A set of utilities for synchronisation between multiple handshake interfaces
* [Handshake interface](#hs_interface)
* [`hs_join` Handshake join/synchronise](#hs_join)
* [`hs_fork` Handshake fork/broadcast](#hs_fork)
* [`hs_mux` Handshake multiplexor](#hs_mux)
* [`hs_demux` Handshake demultiplexor](#hs_demux)
* [`hs_arbmux` Handshake arbiter multiplexor](#hs_arbmux)
* [`hs_arbdemux` Handshake arbiter demultiplexor](#hs_arbdemux)
* [More about the handshake interface](#hs_more)

---

<a name="hs_interface"/>
#### Handshake interface

Handshake is a simple interface commonly used for synchronisation of data transfers between modules. Signals:
* ready - indicates that the destination module is ready to receive in the current clock cycle 
* valid - indicates that the source module is ready to transmit (has valid data) in the current clock cycle 
* data - data to be transmitted

[[figures/handshake.png|width=400px]]

---

<a name="hs_join"/>
#### `hs_join` Handshake join/synchronise

[[figures/hs_join.png|width=300px]]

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

[[figures/hs_fork.png|width=300px]]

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

[[figures/hs_mux.png|width=400px]]

Footprint:
```python
hs_mux(sel, ls_hsi, hso)
```

Combinatorial multiplexor of handshake interfaces. The input ```sel``` provides an index that selects an element form the list ```ls_hsi``` of input handshake tuples ```(ready, valid)```. The selected tuple is connects to the output handshake interface ```hso```, which is also supplied as a handshake tuple. The input interfaces that are not selected will have their ```ready``` signal deactivated (set to 0). If no input is selected, e.g. index out of range, the ```valid``` signal of the output interface will be deactivated (set to 0). 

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

[[figures/hs_demux.png|width=400px]]

Footprint:
```python
hs_demux(sel, hsi, ls_hso)
```

Combinatorial demultiplexor of handshake interfaces. The input ```sel``` provides and index that selects an element from the list ```ls_hso``` of output handshake tuples ```(ready, valid)```. The selected tuple is connected to the input handshake interface ```hsi```, which is also supplied as a tuple. The output interfaces that are not selected will have their ```valid``` signal deactivated. If no output is selected, e.g. index out of range, the input interface will have its ```ready``` signal deactivated. 

Example:
```python
# Input handshake interface
ready_in = Signal(bool(0))
valid_in = Signal(bool(0))
N = 3 # Number of output handshake interfaces
select = Signal(intbv(0, min=0, max=N))
ready_out = [Signal(bool(0)) for _ in range(N)]
valid_out = [Signal(bool(0)) for _ in range(N)]

inst = hs_demux(sel=select,
                hsi=(ready_in, valid_in),
                ls_hso=[(ready_out[0], valid_out[0]),
                        (ready_out[1], valid_out[1]),
                        (ready_out[2], valid_out[2])])
``` 
---
<a name="hs_arbmux"/>
#### `hs_arbmux` Handshake arbiter multiplexor

[[figures/hs_arbmux.png|width=250px]]

Footprint:
```python
hs_arbmux(rst, clk, ls_hsi, hso, sel, ARBITER_TYPE="priority")
```

Combinatorial handshake multiplexor controlled by an arbiter. The arbiter selects which input handshake interface from the list ```ls_hsi``` will be connected to the output handshake interface ```hso```. The output ```sel``` presents the index of the selected interface. The parameter ```ARBITER_TYPE``` selects the type the arbiter: "priority" or "roundrobin". The arbiter arbitrates between the input interfaces with currently active ```valid``` signal.  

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

inst = hs_arbmux(rst, clk, 
                 ls_hsi=[(ready_in[0], valid_in[0]), 
                         (ready_in[1], valid_in[1]), 
                         (ready_in[2], valid_in[2])], 
                 hso=(ready_out, valid_out), 
                 sel=select_out, 
                 ARBITER_TYPE="priority")
``` 
---
<a name="hs_arbdemux"/>
#### `hs_arbdemux` Handshake arbiter demultiplexor

[[figures/hs_arbdemux.png|width=250px]]

Footprint:
```python
hs_arbdemux(rst, clk, hsi, ls_hso, sel, ARBITER_TYPE="priority")
```

Combinatorial handshake demultiplexor controlled by an arbiter. The arbiter selects which output handshake interface from the list ```ls_hso``` will be connected to the input handshake interface ```hsi```. The output ```sel``` presents the index of the selected interface. The parameter ```ARBITER_TYPE``` selects the type the arbiter: "priority" or "roundrobin". The arbiter arbitrates between the output interfaces with currently active ```ready``` signal.  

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

inst = hs_arbdemux(rst, clk, 
                   hsi=(ready_in, valid_in),
                   ls_hso=[(ready_out[0], valid_out[0]),
                           (ready_out[1], valid_out[1]),
                           (ready_out[2], valid_out[2])],
                   sel=select_out,
                   ARBITER_TYPE="priority")
``` 

---
<a name="hs_more"/>
#### More about the handshake interface (HSI)

##### HSI can model simpler interfaces

For transferring data between modules, in practice we often use one of the following two interfaces:
* _push interface_ - the transmitting module drives an enable signal that tells the receiving module when to register the data
* _pull interface_ - the receiving module drives an enable signal that tells the transmitting module to update its output data

The HS interface can easily model these two cases, as it is shown n the figure below. 

[[figures/hs_push_pull.png|width=600px]]

###### Push interface

Push interface can be sees as a case where the receiving module is always ready to receive data and the transmitting module is the one that drives the data transfer. Such case is modelled by a HSI with constantly active `ready` signal.

###### Pull interface

Pull interface  can be sees as case where the transmitting module is always ready to produce next data and the receiving module is the one that drives the data transfer. Such case is modelled by a HSI with constantly active 'valid' signal

##### HSI can transfer multiple data or no data

In all examples so fare we have used HSI for transferring single data, but nothing stops us from using it for transferring multiple data in parallel or using it without data, as shown in the figure below. Using HSI without data could be useful when we want to communicate an even - the transmitter wants to notify the receiver that something has happened and the receiver confirms that it has received the notification. 

[[figures/hs_data.png|width=400px]]

##### HSI can be buffered in a FIFO

Handshake communication between two modules can be buffered by placing a FIFO in between. The connection between HSI and a FIFO is straightforward as shown in the figure below.

[[figures/hs_buff.png|width=400px]]

If the HSI has multiple data, these should be concatenated before going into the FIFO and sliced back after the FIFO. If the HSI has no data, the FIFO without data is used, or a normal FIFO is used, but its data ports are not used. 

##### HSI can connect to _push_ or _pull_ interface
The next figure shows how a module with a HSI can be connected to a module with _push_ or _pull_ interface. There are four cases depending on whether the module with HSI is a data source or a data sink, and depending on whether the other interface is _push_ or _pull_. 
 
[[figures/hs_push_pull_connect.png|width=700px]]

###### a) HSI source and _push_ sink
In this case the _push_ sink is always ready to accept the data produced by the HSI source. The only thing we have to do for correct operation is to terminate the `ready` signal to '1' and to let the `valid` signal drive the _push_ interface.

###### b) HSI source and _pull_ sink
In this case the _push_ source may produce data when HSI sink is not ready to accept it. This data will be lost unless we introduce a buffer to store it until the HSI gets ready. We can use a FIFO buffer in which the _push_ source writes unconditionally (irrespectively whether the FIFO is full or not). To prevent the loss of data two conditions have to by satisfied:
* The data production rate of the source must be **less that or equal** to the data consumption rate of the sink
* FIFO size must be large enough to handle the source burst and the sink "non-ready" periods.

###### c) _push_ source and HSI sink
In this case the _pull_ source is always ready to provide next data to HSI sink. The only thing we have to do for correct operation of the HSI is to terminate its `valid` signal to '1' and to let the `ready` signal drive the _pull_ interface
 
###### d) _pull_ source and HSI sink
In this case the _pull_ sink may request data when the HSI source is not ready to provide it. The sink will read invalid data unless we introduce buffer and always keep data in it. We can use a FIFO buffer from which the _pull_ sink reads unconditionally (irrespectively whether the FIFO is empty or not). To prevent the introduction of invalid data two conditions have to me satisfied:
* The data production rate of the source must be **grater that or equal** to the data consumption rate of the sink
* FIFO size must be large enough to handle the sink consumption burst and the source "non-valid" periods.

##### Events
Designs often has to process events. Events can come from different sources, e.g sensors, buttons, timers, etc. and can have different nature e.g. signal fronts, signal level, but for the purpose of this paragraph we assume that evens are preprocessed and come to us in a form of single pulse with duration of one clock cycle. Events may carry single or multiple attributes that give information about the event, e.g. which timer/button/interrupt generated it. 

How to handle events in a system that is based on handshake interfaces? We can design a simple circuit `e2hs` that registers events and communicates it to an event server via a HSI. When the event server consumes the event, the register is cleared and the circuit is ready to register next event.

[[figures/hs_event.png|width=350px]]

What happens when a new event comes before the previous one is served? We have three options:
* Ignore the new event
* Overwrite the previous event - this makes sense only when events have attributes, otherwise they are indistinguishable for the event server
* Store more that one event - this is easily achieved by buffering the HSI (adding a FIFO behind the `e2hs` circuit)

###### Serving multiple event sources
Using the handshake components we have, we can easily assemble a circuit that allows single event server to process events from multiple sources. Such a circuit is shown in the figure below. Each event source is registered by a `e2hs` component and the interfaces of all `e2hs` components are arbitrated by an arbitrated handshake multiplexer `arbmux`. The event server serves the events that arrive sequentially over a handshake interface and carry identifier `sel` of the event source. 

[[figures/hs_event_server.png|width=350px]]

If the events have attributes, then we have to add a multiplexor for the attributes. This multiplexor will be controlled by the `sel` signal. 
 
##### Request/Acknowledge

[[figures/hs_reqack.png|width=700px]]