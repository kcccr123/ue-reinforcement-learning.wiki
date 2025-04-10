# BaseBridge

`BaseBridge` is an abstract superclass designed for high-level communication between Unreal Engine and a Python reinforcement learning backend. It supports both training and inference loops and handles TCP setup, lifecycle, and tick management.

---

## Handshake Format

```
CONFIG:OBS={ObservationSpaceSize};ACT={ActionSpaceSize}
```

---

## Initialization

### `bool Connect(const FString& IPAddress, int32 Port, int32 InActionSpaceSize, int32 InObservationSpaceSize)`
- Stores dimensions.
- Creates and initializes a TCP connection by calling `CreateTcpConnection()` and `BuildHandshake()`.

### `void Disconnect()`
- Closes the connection and cleans up resources.

### `UBaseTcpConnection* CreateTcpConnection()` *(abstract)*
- Subclasses must implement this to provide a connection class.

---

## Runtime Loop

### `void UpdateRL(float DeltaTime)` *(abstract)*
- Must be overridden by child classes to implement training/inference logic.

### `void Tick(float DeltaTime)`
- Invokes `UpdateRL` if conditions are valid.

### `bool IsTickable() const`
- Returns `true` if training or inference is active and the socket is connected.

---

## Modes

### `void StartTraining()`
- Enables training mode (`bIsTraining = true`).

### `void StartInference()`
- Enables inference mode (`bIsInference = true`).

### `bool SetInferenceInterface(UInferenceInterface* Interface)`
- Sets the interface for running local inference.

### `FString RunLocalModelInference(const FString& Observation)`
- Calls inference interface with parsed observation.

---

## Communication

### `bool SendData(const FString& Data)`
- Appends `STEP` to the message and sends it via the socket.

### `FString ReceiveData()`
- Reads from the socket buffer and returns the latest message.

---

## Use Case

`BaseBridge` is the recommended superclass for building environment-specific bridges like:
- [Single-Environment Bridge](BaseBridge/Single-Environment-Bridge)
- [Multi-Environment Bridge](BaseBridge/Multi-Environment-Bridge)
