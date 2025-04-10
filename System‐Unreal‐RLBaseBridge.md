# RLBaseBridge (UObject) and RLBaseBridgeActor (AActor)

These classes implement a low-level TCP communication bridge for reinforcement learning. `RLBaseBridge` is a tickable UObject, while `RLBaseBridgeActor` wraps the same logic in an Actor-based interface suitable for scene placement.

---

## Shared Behavior

### Handshake Format
```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize};ENV_TYPE=RLBASE;
```

### `bool Connect(const FString& IPAddress, int32 Port, int32 ActionSpaceSize, int32 ObsSpaceSize)`
- Binds a TCP server socket to the given port.
- Accepts the incoming Python client connection.
- Sends the initial handshake message.

### `void InitializeBridge()`
- Optional setup hook called inside `Connect()`.

### `void SendHandshake()`
- Sends a formatted configuration string to the Python client.

### `bool SendData(const FString& Data)`
- Sends data over TCP. Appends `STEP` to each message.

### `FString ReceiveData()`
- Reads incoming bytes from the client and returns as UTF-8 string.

### `FString RunLocalModelInference(const FString& Observation)`
- Converts the state string into a float array and returns model output via `InferenceInterface`.

---

## RL Loop

### `void UpdateRL(float DeltaTime)`
- In **training**:
  - Sends the observation, reward, and done state to Python.
  - Receives and applies agent actions.
- In **inference**:
  - Uses a local model to generate actions.
  - Waits for the action to complete.

---

## Environment Callbacks (To Override)

### `float CalculateReward(bool& bDone)`
Returns the reward for the current state and sets done flag.

### `FString CreateStateString()`
Serializes the agent's current observation.

### `void HandleReset()`
Resets the simulation to the initial state.

### `void HandleResponseActions(const FString& Actions)`
Applies the received agent actions.

### `bool IsActionRunning()`
Returns `true` if the agent is still executing the previous action.

---

## Ticking (UObject: RLBaseBridge)

### `void Tick(float DeltaTime)`
- Called every frame.
- Internally triggers `UpdateRL()`.

### `bool IsTickable() const`
Returns true if training or inference is active and socket is valid.

### `TStatId GetStatId() const`
Returns a stat ID for Unreal's ticking system.

---

## Ticking (AActor: RLBaseBridgeActor)

### `void Tick(float DeltaTime)`
- Actor’s Tick function.
- Calls `UpdateRL()` only if training or inference is enabled and a client is connected.

### `void BeginPlay()`
Standard actor lifecycle hook. No-op by default.

---

## When to Use
- Use **RLBaseBridge** when embedding inside logic-only systems or simulation managers.
- Use **RLBaseBridgeActor** when you want to drag-drop into the scene or take advantage of Actor-based lifecycle (BeginPlay, Components, etc.).
