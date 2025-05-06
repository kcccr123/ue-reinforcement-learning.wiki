# GymWrapperSingleEnv

`GymWrapperSingleEnv` is a concrete **gymnasium.Env** implementation that speaks the **Single‑Environment Bridge** text protocol over a pre‑connected TCP socket. It inherits all low‑level networking from `GymWrapperBase` and adds the logic required for a **one‑to‑one** Unreal simulation ↔ Gym environment mapping.

---

## Overview

- **Reset**: Sends `ACT=RESET` to Unreal and waits for the first state message.
- **Step**: Serialises the NumPy action vector into `ACT=<a0>,<a1>,…` and blocks until the bridge returns a keyed response of the form:
  ```
OBS=<obs0>,<obs1>,…;REW=<reward>;DONE=<0|1>
```
- Observations and actions are exposed via `gymnasium.spaces.Box` for easy integration with RL libraries such as Stable‑Baselines3.

---

## Usage

```python
sock = socket.create_connection(("127.0.0.1", 2000))
env  = GymWrapperSingleEnv(sock, obs_shape=36, act_shape=4)

obs, _ = env.reset()
done = False
while not done:
    action = policy(obs)            # your agent
    obs, rew, done, _, _ = env.step(action)

env.close()
```

---

## Initialization and Configuration

### `__init__(sock, obs_shape=0, act_shape=0)`
| Parameter   | Type             | Description                                   |
|-------------|------------------|-----------------------------------------------|
| `sock`      | `socket.socket`  | **Connected** TCP socket to the Unreal bridge.|
| `obs_shape` | `int`            | Length of the flat observation vector.        |
| `act_shape` | `int`            | Length of the flat action vector.             |

Upon construction the wrapper initialises:
- `self.observation_space = spaces.Box(-∞, ∞, (obs_shape,), np.float32)`
- `self.action_space      = spaces.Box(-1.0, 1.0, (act_shape,), np.float32)`

---

## Gymnasium API

### (np.ndarray, dict) reset(seed=None, options=None)
Sends `ACT=RESET`, waits for the first bridge message, parses it, and returns the initial observation along with an empty `info` dict.

### (np.ndarray, float, bool, bool, dict) step(action)
1. Formats the NumPy action array as a comma‑separated list with **two‑decimal precision**.
2. Sends `ACT=<a0>,<a1>,…` to Unreal.
3. Blocks on `receive_data()`.
4. Parses the returned string via `_parse_state()` and returns the standard Gym tuple *(obs, reward, terminated, truncated, info)*. `truncated` is always `False` because time‑limit logic lives on the bridge side.

### void close()
Inherited. Calls `disconnect()` on the underlying socket.

---

## Internal Helpers

### (np.ndarray, float, bool) _parse_state(data)
Parses a state string in the shape
```
OBS=<obs0>,<obs1>,…;REW=<reward>;DONE=<0|1>
```
into an observation vector, reward, and done flag. Invalid or malformed messages fall back to zeros, reward 0, and `done = True`.

---

## TCP Communication Helpers

`GymWrapperSingleEnv` relies on the inherited methods below for all socket I/O:

### void send_data(msg)
Appends `\n`, encodes as UTF‑8, and transmits with `socket.sendall()`.

### str receive_data()
Reads from the socket until `\n` is encountered and returns the complete message **without** the delimiter.

### void disconnect()
Closes the socket and sets `self.sock = None`.

All messages **must** terminate with `\n` so that `receive_data` can detect message boundaries.

---
