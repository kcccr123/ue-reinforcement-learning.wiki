# RLBaseBridge

`RLBaseBridge` and `RLBaseBridgeActor` are low-level socket-based classes used to interface Unreal Engine with an external Python agent in a reinforcement learning loop. They manually manage TCP server logic and direct message parsing.

## Overview

These classes are ideal for minimal, bare-metal simulation control without dependency on Unreal’s network abstraction or gameplay framework. `RLBaseBridgeActor` wraps this logic in an `AActor`.

---

## Initialization

### `bool Connect(const FString& IPAddress, int32 port, int32 actionSpaceSize, int32 obsSpaceSize)`
- Binds a socket to the specified port.
- Waits for a Python client to connect.
- Sends a handshake message after accepting the connection.

### `void InitializeBridge()`
- Called at connect time for any custom setup or configuration.

### `void SendHandshake()`
- Sends the following message to Python:

```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize};ENV_TYPE=RLBASE;
```

---

## Runtime Loop

### `void UpdateRL(float DeltaTime)`
- Executes on tick.
- **Training**:
  - Sends state, reward, and done.
  - Waits for an action or `RESET`/`TRAINING_COMPLETE`.
- **Inference**:
  - Calls local model inference to compute action.

### `void Tick(float DeltaTime)`
- Actor-specific tick implementation that invokes `UpdateRL`.

---

## Communication

### `bool SendData(const FString& Data)`
- Sends the string over TCP with a `STEP` delimiter appended.

### `FString ReceiveData()`
- Blocks and reads the next incoming message from the client.

---

## Inference

### `FString RunLocalModelInference(const FString& Observation)`
- Uses an attached `InferenceInterface` to convert state into an action.

---

## Callbacks (To Override)

### `float CalculateReward(bool& bDone)`
- Computes the reward and sets done flag.

### `FString CreateStateString()`
- Serializes the current environment state.

### `void HandleResponseActions(const FString& actions)`
- Applies the action from the agent.

### `void HandleReset()`
- Resets the simulation state.

### `bool IsActionRunning()`
- Returns true if the last action is still executing.

---

## Use Case

Use `RLBaseBridge` or `RLBaseBridgeActor` if you need:
- Maximum control over socket logic.
- Integration without relying on Unreal’s game loop or replication.
- A simplified simulation runner.
