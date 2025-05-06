# GymWrapperRLBase

`GymWrapperRLBase` is a convenience **gymnasium.Env** designed for quick reinforcement‑learning experiments against an Unreal simulation. It builds on `GymWrapperBase`, adding ready‑made **observation / action spaces** and a minimal text protocol parser. Specifically designed to be used with `RLBaseBridge` on the Unreal side.

---

## Overview

The wrapper assumes a **single environment** connection and a very simple message format:
```
<o0>,<o1>,…,<oN>;<reward>;<done>\n
```
where `<done>` is `0` or `1`. It:
- Sends `RESET` to obtain the first state.
- Serialises NumPy action vectors as comma‑separated strings with two‑decimal precision.
- Parses the bridge’s response into Gym‑compatible values.

No handshake or socket creation is performed here; pass in an **already connected** `socket.socket`.

---

## Usage

```python
sock = socket.create_connection(("127.0.0.1", 2000))
env  = GymWrapperRLBase(sock, obs_shape=64, act_shape=6)

obs, _ = env.reset()
terminated = False
while not terminated:
    action = policy(obs)
    obs, reward, terminated, _, _ = env.step(action)

env.close()
```

---

## Initialization and Configuration

### __init__(sock, obs_shape=0, act_shape=0)
| Parameter   | Type             | Description                                   |
|-------------|------------------|-----------------------------------------------|
| `sock`      | `socket.socket`  | Connected TCP socket to the Unreal bridge.     |
| `obs_shape` | `int`            | Number of observation dimensions.              |
| `act_shape` | `int`            | Number of action dimensions.                   |

The constructor defines:
- `self.observation_space = spaces.Box(-np.inf, np.inf, (obs_shape,), np.float32)`
- `self.action_space      = spaces.Box(-1.0, 1.0, (act_shape,), np.float32)`

---

## Gymnasium API

### reset(seed=None, options=None) -> (obs, info)
Sends `RESET`, waits for the first state message, and returns the initial observation with an empty `info` dict.

### step(action) -> (obs, reward, terminated, truncated, info)
1. Formats the NumPy `action` as a comma‑separated string and sends it.
2. Waits on `receive_data()` for the next state.
3. Uses `_parse_state()` to extract observation, reward, and termination flag.
4. Returns `(obs, reward, terminated, False, info)`.

### close()
Inherited from `GymWrapperBase`. Invokes `disconnect()` to close the socket.

---

## Internal Helper

### _parse_state(data) -> (obs, reward, done)
Parses the pattern
```
<o0>,<o1>,…,<oN>;<reward>;<done>
```
into a NumPy observation vector, scalar reward, and Boolean `done`. On parse errors it falls back to zeros, reward `0.0`, and `done = True`.

---

## TCP Communication Helpers

### void send_data(msg)
Appends `\n`, encodes as UTF‑8, and transmits with `socket.sendall()`.

### str receive_data()
Reads from the socket until `\n` is encountered and returns the full message **without** the delimiter.

### void disconnect()
Closes the socket and sets `self.sock = None`.

All messages **must** terminate with `\n` so that `receive_data` can detect message boundaries.

---
