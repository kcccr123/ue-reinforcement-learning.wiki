# GymWrapperBase

The `GymWrapperBase` class provides a minimal **gymnasium.Env**‑compatible wrapper around a **pre‑connected TCP socket** linked to an Unreal simulation. It is intended to be subclassed by concrete single‑ or multi‑environment wrappers that implement RL‑friendly APIs.

---

## Overview

`GymWrapperBase` handles low‑level socket **send / receive**, newline‑delimited message boundaries, and basic environment bookkeeping (`obs_shape`, `act_shape`). It **does not** perform the handshake or establish the network connection — those concerns are left to higher‑level TCP helpers and the Unreal plugin.

---

## Usage

1. Create and connect a `socket.socket` instance.
2. Instantiate a subclass of `GymWrapperBase`, passing the socket and the observation / action sizes.
3. Implement `step()` and `reset()` to translate between Gym actions / observations and the Unreal string protocol.
4. Call `env.close()` when finished to cleanly close the socket.

```python
sock = socket.create_connection(("127.0.0.1", 2000))
env  = MySingleEnvWrapper(sock, obs_shape=36, act_shape=4)

obs, _ = env.reset()
for _ in range(1000):
    action = agent.sample_action(obs)
    obs, rew, term, trunc, info = env.step(action)
    if term or trunc:
        obs, _ = env.reset()

env.close()
```

---

## Initialization and Configuration

### `__init__(sock, obs_shape=0, act_shape=0)`
| Parameter   | Type             | Description                                   |
|-------------|------------------|-----------------------------------------------|
| `sock`      | `socket.socket`  | **Connected** TCP socket to Unreal.           |
| `obs_shape` | `int`            | Number of observation dimensions.             |
| `act_shape` | `int`            | Number of action dimensions.                  |

Raises `ValueError` if `sock` is `None` or not a valid socket.

Internal state:
- `self.recv_buffer` — accumulates bytes until a newline is seen.
- `self.sock` — socket handle for all TX / RX.
- `self.obs_shape`, `self.act_shape` — dimension metadata exposed to agent libs.

---

## Core API

### `step(action) -> (obs, reward, terminated, truncated, info)`
*Abstract.* Subclasses must:
1. Serialize `action` into the Unreal string format.
2. Call `self.send_data(...)`.
3. Block until the corresponding observation / reward message is returned by `self.receive_data(...)`.
4. Parse and return the standard Gymnasium tuple.

### `reset(seed=None, options=None) -> (obs, info)`
*Abstract.* Must send a reset command to Unreal and return the first observation.

### `close()`
Calls `disconnect()` which closes the underlying socket.

---

## TCP Communication Helpers

| Method                | Purpose                                                                                  |
|-----------------------|------------------------------------------------------------------------------------------|
| `send_data(str)`      | Appends `\n`, encodes UTF‑8, and sends via `socket.sendall()`.                           |
| `receive_data()`      | Reads until a newline is found, returns the full message without the delimiter.           |
| `disconnect()`        | Closes the socket and sets `self.sock = None`.                                           |

All messages **must** terminate with `\n` so that `receive_data` can detect message boundaries.

---

## Extending `GymWrapperBase`

When writing a concrete wrapper:
- Keep translation logic in **one place** inside `step()` and `reset()`.
- Store per‑episode book‑keeping in your subclass; `GymWrapperBase` remains stateless.
- Honour `seed` in `reset()` for reproducibility.
