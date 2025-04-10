# BaseBridge

`BaseBridge` is an abstract base class designed for creating TCP-based training bridges in Unreal Engine. It provides common logic for managing communication with Python RL environments, supporting both training and inference modes.

## Handshake Format
```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize}
```

---

## Connection Lifecycle

### `bool Connect(const FString& IPAddress, int32 Port, int32 InActionSpaceSize, int32 InObservationSpaceSize)`
Initializes action and observation sizes, and creates a TCP connection. Starts listening on the given IP and port.

### `void Disconnect()`
Closes and cleans up the TCP connection.

---

## Training Control

### `void StartTraining()`
Sets `bIsTraining` true and disables inference.

### `void StartInference()`
Sets `bIsInference` true and disables training.

### `bool SetInferenceInterface(UInferenceInterface* Interface)`
Assigns a pointer to a user-defined inference module.

### `FString RunLocalModelInference(const FString& Observation)`
Uses the provided inference interface to compute actions from observations.

---

## Data I/O

### `bool SendData(const FString& Data)`
Sends the given data string to the Python client with a `STEP` suffix.

### `FString ReceiveData()`
Reads a message from the TCP socket.

---

## Runtime Loop

### `void UpdateRL(float DeltaTime)` *(To be overridden)*
This function must be implemented by derived classes to define the RL interaction logic.

---

## Ticking (UObject)

`BaseBridge` is a tickable UObject.

### `void Tick(float DeltaTime)`
Runs every frame while the bridge is active. It internally calls `UpdateRL(DeltaTime)`.

### `bool IsTickable() const`
Returns `true` if training or inference is active and a connection is established.

### `TStatId GetStatId() const`
Provides a unique identifier for Unreal's tick system.

---

## Extension Points

### `virtual FString BuildHandshake()`
Customizable string that describes environment config to Python side.

### `virtual UBaseTcpConnection* CreateTcpConnection()`
Pure virtual method. Must return a valid TCP connection implementation.

---

## Usage
`BaseBridge` is not used directly. Extend it via child classes that implement `UpdateRL`, handshake format, and connection creation:
- [Single-Environment Bridge](BaseBridge/Single-Environment-Bridge)
- [Multi-Environment Bridge](BaseBridge/Multi-Environment-Bridge)