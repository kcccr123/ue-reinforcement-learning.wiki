# Overview
The bridge.py file provides two classes, `AdminTHD` and `envTHD` to initiate handshake with the UE side and set up `env_fns` _(a list of functions that return environments to vectorized)._

***
## AdminTHD
The `AdminTHD` class manages TCP socket communication with an Unreal Engine simulation through an AdminManager instance. It establishes the initial handshake, retrieves environment metadata, and listens for incoming UE commands _(non-blocking)_ in a separate daemon thread.
### Initialization and Configuration
The class takes in the following on initialization:
```Python
ip:    str                  # IP address for Unreal connection.
port:  int                # Port number for Unreal connection.
out_q: queue.Queue       # Queue to output metadata upon successful handshake.
```
Note that the metadata output will also contain `self.admin` which holds the connected `AdminManager` instance.
### Usage
```Python
import queue as q

# Instantiate AdminTHD with the desired IP and port.
meta_q = q.Queue()
admin_thread = AdminTHD(ip="127.0.0.1", port=2000, out_q=meta_q)

# Spawn the darmon Admin thread
admin_thread.start()

# Main thread blocks and waits for the Admin thread to connect to UE and return a dict with the metadata. 
meta = meta_q.get()

# Once done with training, close the control socket using the instance in meta, daemon thread will exit automatically with main program.
meta["admin"].close()

```
