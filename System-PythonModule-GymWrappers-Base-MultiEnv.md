# GymWrapperMultiEnv

`GymWrapperMultiEnv` is a concrete **gymnasium.Env** implementation that wraps **one sub‑environment** inside an Unreal simulation managed by the *Multi‑Environment Bridge* protocol.  Like `GymWrapperSingleEnv`, it inherits all networking utilities from `GymWrapperBase`, but it additionally tracks an `env_id` so that multiple wrapper instances can share the same TCP connection while addressing different sub‑environments.

---

## Overview

`GymWrapperMultiEnv` communicates with Unreal through a connected TCP socket that is **already established** by the caller and typically shared by several wrapper instances.  During an episode it:
- Sends an `ACT=RESET` command (implicitly for its `env_id`) to obtain the initial state for that sub‑environment.
- Serialises NumPy action vectors into comma‑separated strings (two‑decimal precision) and transmits them as `ACT=<a0>,<a1>,…`.
- Blocks on a response of the form:
  `OBS=<o0>,<o1>,…;REW=<reward>;DONE=<0|1>`
  corresponding to its own `env_id`.
- Converts the received data back into Gym‑compatible observations and returns the standard tuple `(obs, reward, terminated, truncated, info)`.

---

## Usage

```python
sock = socket.create_connection(("127.0.0.1", 2000))

# Suppose the Unreal bridge was started with ENV_COUNT=4.
envs = [GymWrapperMultiEnv(sock, obs_shape=24, act_shape=3, env_id=i) for i in range(4)]

obs, _ = envs[0].reset()
terminated = False
while not terminated:
    action = agent.act(obs)
    obs, reward, terminated, _, _ = envs[0].step(action)

envs[0].close()   # closes the shared socket for all wrappers
```

---

## Initialization and Configuration

### __init__(sock, obs_shape=0, act_shape=0, env_id=0)
| Parameter   | Type             | Description                                                            |
|-------------|------------------|------------------------------------------------------------------------|
| `sock`      | `socket.socket`  | Connected TCP socket to the Multi‑environment bridge.                  |
| `obs_shape` | `int`            | Length of the flat observation vector **per environment**.             |
| `act_shape` | `int`            | Length of the flat action vector **per environment**.                  |
| `env_id`    | `int`            | Index of this sub‑environment (`0 ≤ env_id < ENV_COUNT`).              |

The constructor also sets:
- `self.observation_space = spaces.Box(-np.inf, np.inf, (obs_shape,), np.float32)`
- `self.action_space      = spaces.Box(-1.0, 1.0, (act_shape,), np.float32)`

---

## Gymnasium API

### reset(seed=None, options=None) -> (obs, info)
Sends `ACT=RESET`, waits for the first state message for this `env_id`, parses it, and returns the initial observation along with an (empty) `info` dict.

### step(action) -> (obs, reward, terminated, truncated, info)
1. Formats the NumPy `action` as a comma‑separated string.
2. Calls `send_data()` with the `ACT=<...>` payload.
3. Waits on `receive_data()` for the next state belonging to this `env_id`.
4. Uses `_parse_state()` to extract observation, reward, and termination flag.
5. Returns the Gym‑standard tuple with `truncated=False`.

### close()
Inherited from `GymWrapperBase`.  Invokes `disconnect()` to close the socket.  If several wrapper instances share the same socket, closing **any** of them will close the connection for all.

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
