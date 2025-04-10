# Single-Environment Bridge

`SingleEnvBridge` extends `BaseBridge` to enable communication with a single environment instance. This bridge is ideal for non-vectorized training or inference.

---

## Handshake Format

```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize};ENV_TYPE=SINGLE
```

---

## Key Methods

### `FString BuildHandshake()`
- Customizes the handshake to include `ENV_TYPE=SINGLE`.

### `UBaseTcpConnection* CreateTcpConnection()`
- Returns a `USingleTcpConnection` object.

### `void UpdateRL(float DeltaTime)`
- In **training**:
  - Waits for agent action.
  - If `RESET`, resets the env.
  - Else, applies action, waits for it to complete, and sends `OBS`, `REW`, and `DONE`.
- In **inference**:
  - Runs local model on tick.
  - Applies action if not currently running.

---

## Override Hooks

### `float CalculateReward(bool& bDone)`
- Computes reward and sets episode done flag.

### `FString CreateStateString()`
- Serializes the observation.

### `void HandleResponseActions(const FString& Actions)`
- Applies parsed agent actions to the simulation.

### `void HandleReset()`
- Resets environment to initial state.

### `bool IsActionRunning()`
- Checks if the current action is still executing.

---

## Use Case

Use `SingleEnvBridge` for:
- Debugging environments.
- Curriculum learning.
- Inference where batching is not required.
