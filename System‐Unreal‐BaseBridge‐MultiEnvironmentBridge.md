# Multi-Environment Bridge

`MultiEnvBridge` allows parallel simulation of multiple independent environments. It supports vectorized training setups with batched state/action/reward updates.

---

## Handshake Format

```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize};ENV_TYPE=MULTI;ENV_COUNT={NumEnvironments}
```

---

## Initialization

### `void InitializeEnvironments(int32 InNumEnvironments, bool bInInferenceMode)`
- Sets up the `bIsActionRunning` state per environment.
- Forces to 1 environment if in inference mode.

---

## Tick Loop

### `void UpdateRL(float DeltaTime)`
- In **training**:
  - Receives batched actions from Python (`||` delimited).
  - Processes each: applies or resets based on content.
  - After actions complete, sends batched `OBS`, `REW`, `DONE`, `ENV` data.
- In **inference**:
  - Runs local model on env 0.
  - Applies action when not running.

---

## Required Overrides

### `FString CreateStateStringForEnv(int32 EnvId)`
- Returns observation string for a specific environment.

### `float CalculateRewardForEnv(int32 EnvId, bool& bDone)`
- Computes reward and sets done flag for an environment.

### `void HandleResponseActionsForEnv(int32 EnvId, const FString& Actions)`
- Applies actions for a specific environment.

### `void HandleResetForEnv(int32 EnvId)`
- Resets the environment identified by `EnvId`.

### `bool IsActionRunningForEnv(int32 EnvId)`
- Checks if action is still running for environment `EnvId`.

---

## Use Case

`MultiEnvBridge` is ideal when paired with Python RL libraries that support multiple environments, like `stable-baselines3` + `SubprocVecEnv`.
