# RLBaseBridge

This page documents the `RLBaseBridge` and `RLBaseBridgeActor` classes, which implement a low-level TCP communication bridge for Unreal Engine reinforcement learning.

`RLBaseBridge` is a `UObject` designed for lightweight simulation contexts. `RLBaseBridgeActor` is an `AActor` variant with the same logic, better suited for scene-based interactions.

---

## RLBaseBridge (UObject)

### void Tick(float DeltaTime)
Invokes `UpdateRL(DeltaTime)` every frame if training or inference is active.

### bool IsTickable() const
Returns `true` if the bridge is in training or inference mode and has a connected socket.

### TStatId GetStatId() const
Used by Unreal's tick system to profile tick performance.

### bool Connect(const FString& IPAddress, int32 Port, int32 ActionSpaceSize, int32 ObsSpaceSize)
Initializes and binds a TCP server to the provided port. Waits for the Python agent to connect, then sends handshake.

### void InitializeBridge()
Optional extension hook called at connect time.

### void SendHandshake()
Sends a formatted handshake string to the connected Python agent:
```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize};ENV_TYPE=RLBASE;
```

### void StartTraining()
Enables training mode and disables inference.

### void StartInference()
Enables inference mode and disables training.

### bool SetInferenceInterface(UInferenceInterface* Interface)
Stores a reference to a local inference model. Returns `false` if the interface is null.

### FString RunLocalModelInference(const FString& Observation)
Parses the observation and forwards it to the attached inference model. Returns the model's action string.

### void UpdateRL(float DeltaTime)
Called every frame to run the RL loop. In training mode:
- Sends current state, reward, and done.
- Waits for action.
- Handles RESET and TRAINING_COMPLETE messages.
In inference mode:
- Calls `RunLocalModelInference` and applies the result.

### bool SendData(const FString& Data)
Appends `STEP` to the message and sends it over the socket. Logs any send failures.

### FString ReceiveData()
Reads the next message from the TCP socket. Returns an empty string if no data was received.

### float CalculateReward(bool& bDone)
Default implementation returns zero reward and sets `bDone = false`.

### FString CreateStateString()
Returns an empty observation string. Should be overridden in subclasses.

### void HandleReset()
No-op. Override to implement environment reset.

### void HandleResponseActions(const FString& actions)
No-op. Override to apply received actions.

### bool IsActionRunning()
Returns `false`. Override to check if an agent action is still running.

### void Disconnect()
Closes and destroys the TCP connection socket.

---

## RLBaseBridgeActor (AActor)

### void Tick(float DeltaTime)
Runs every frame. If in training or inference mode, calls `UpdateRL(DeltaTime)`.

### void BeginPlay()
Standard Unreal `BeginPlay` hook. No custom logic.

### bool Connect(const FString& IPAddress, int32 Port, int32 ActionSpaceSize, int32 ObsSpaceSize)
Identical to `RLBaseBridge::Connect`, but runs in actor context.

### void SendHandshake()
Sends configuration string to Python agent.

### void UpdateRL(float DeltaTime)
Same logic as the `UObject` version. Called during Tick.

### bool SendData(const FString& Data)
Sends data string with `STEP` suffix over the connection socket.

### FString ReceiveData()
Reads and decodes UTF-8 bytes into an FString.

### void StartTraining()
Enables training mode.

### void StartInference()
Enables inference mode.

### bool SetInferenceInterface(UInferenceInterface* Interface)
Stores the inference model reference.

### FString RunLocalModelInference(const FString& Observation)
Returns action string from local inference model.

### float CalculateReward(bool& bDone)
Default implementation returns 0.0f.

### FString CreateStateString()
Returns an empty string.

### void HandleReset()
No-op.

### void HandleResponseActions(const FString& Actions)
No-op.

### bool IsActionRunning()
Returns false.

### void Disconnect()
Closes and destroys the TCP connection.

---

## Use Cases
- Use `RLBaseBridge` for headless or code-only training scenarios.
- Use `RLBaseBridgeActor` when integrating RL logic into placed world actors with scene lifecycle hooks.
