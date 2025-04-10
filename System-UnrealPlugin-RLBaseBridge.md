# RLBaseBridge

The RLBaseBridge and RLBaseBridgeActor classes implement a self-contained TCP bridge for single-agent, single-environment reinforcement learning in Unreal Engine. They are designed for minimal setup, using a direct training loop that communicates with a Python-based agent over TCP.

While both classes implement the same functionality, RLBaseBridgeActor is structured as an AActor to integrate with level-based lifecycle events (e.g., BeginPlay, actor ticking), which can be useful when training needs to be coordinated within a world or scene. RLBaseBridge is a UObject version better suited for standalone, headless, or non-actor use cases.

These bridges are intended for simpler use cases or rapid prototyping. They provide a less flexible but faster-to-use alternative to the more modular `BaseBridge` derived training systems. New users can use them to get started quickly or to learn how the communication and training loop operates end-to-end.

---

## Overview

The bridge runs a TCP server, accepts a client (Python agent), and continuously sends observation-reward-done triples and receives agent actions.

Upon connection, the bridge sends the following handshake:
```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize};ENV_TYPE=RLBASE;
```
This helps the agent initialize with correct dimensions and environment context.

---

## Usage

`RLBaseBridge` and `RLBaseBridgeActor` are practically the same class. The only difference is that `RLBaseBridge` is a `UObject` and `RLBaseBridgeActor` is an `AActor`.

Users must subclass and override the abstract environment callbacks to define the training loop and behavior.

---

## Initialization and Configuration

### bool Connect(const FString& IPAddress, int32 Port, int32 ActionSpaceSize, int32 ObsSpaceSize)
Initializes a TCP server on the given port. Waits for a Python client to connect and then sends the handshake.

### void InitializeBridge()
Called before binding the socket. You may override this method to initialize internal state.

### void SendHandshake()
Sends a handshake string to the connected Python client indicating observation/action dimensions and environment type.

### void Disconnect()
Closes and destroys the TCP connection socket. Can be called manually or when training ends.

---

## Execution Control

### void StartTraining()
Switches the bridge into training mode. Enables Python-driven control.

### void StartInference()
Switches the bridge into inference mode. Enables local model execution.

### void UpdateRL(float DeltaTime)
Main loop that runs during tick:
- **Training Mode:**
  - Sends serialized state + reward + done flag.
  - Waits for an action or control command (e.g., `RESET`, `TRAINING_COMPLETE`).
  - Applies received actions.
- **Inference Mode:**
  - Uses `RunLocalModelInference` to compute and apply actions.

---

## Model and Action Interface

### bool SetInferenceInterface(UInferenceInterface* Interface)
Registers a local model that supports `RunInference`. Returns `true` if set successfully.

### FString RunLocalModelInference(const FString& Observation)
Parses the state string and uses the registered interface to run a local model and return an action string.

---

## Environment Callbacks

### float CalculateReward(bool& bDone)
This method should compute a scalar reward based on the state of the environment after an action has completed. The reward should reflect how good or bad the resulting state is, from the perspective of the task. This value will be used by the agent to learn a policy.
- Set `bDone = true` if the episode should terminate (e.g., the agent succeeded, failed, or ran out of time).
- This is called once `IsActionRunning()` returns `false`.

### FString CreateStateString()
This method must serialize the full observable state into a string. The training loop sends this directly to the agent. The string must match what your Python model expects.

**EXPECTED FORMAT:**
A comma-separated list of floating-point values:
```
"<obs_0>,<obs_1>,...,<obs_n>"
```
Where each `<obs_i>` represents one dimension of the agent’s observation space (e.g., position, velocity, health, distance to target). The order and count of values must remain consistent.

### void HandleReset()
Called when the episode should be restarted. Implement this to reset your agent and environment back to their starting state. Clear timers, reposition actors, and reinitialize dynamic properties. This is called after a RESET message or when the episode is complete.

### void HandleResponseActions(const FString& actions)
Called when the agent sends an action string. This should be parsed and applied to your simulation. You are responsible for decoding the action, validating it, and applying the corresponding control (e.g., movement direction, jump signal, tool use).

### bool IsActionRunning()
Returns `true` if the simulation is still responding to the most recent action. For example, if your agent is still moving, animating, or waiting on a delayed effect, this should return `true`. Once the action is complete, return `false` so that reward and the next observation can be computed.

---

## TCP Communication

### bool SendData(const FString& Data)
Appends `STEP` to the string and sends it over the socket. Returns `true` if sent successfully.

### FString ReceiveData()
Reads from the connected socket and returns the message as a string.

---

## Ticking Methods

### RLBaseBridge (UObject)

- `void Tick(float DeltaTime)` – Called automatically by the UObject tick system. Executes `UpdateRL(DeltaTime)`.
- `bool IsTickable() const` – Returns `true` if training or inference is active and socket is valid.
- `TStatId GetStatId() const` – Returns the stat ID for Unreal's ticking profiler.

### RLBaseBridgeActor (AActor)

- `void Tick(float DeltaTime)` – Called every frame as part of Actor ticking. Calls `UpdateRL(DeltaTime)` if training or inference is active.
- `void BeginPlay()` – Called when the actor begins play. You can initialize environment logic here if needed.

---
