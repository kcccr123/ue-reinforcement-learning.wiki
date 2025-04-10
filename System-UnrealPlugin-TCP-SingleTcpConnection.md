# SingleTcpConnection

`USingleTcpConnection` implements a TCP connection system for environments with a single Python client. It handles listening, accepting connections, and message communication between Unreal and the environment.

---

## Overview

`USingleTcpConnection` supports exactly one environment connection and one optional admin client. It is built on top of `UBaseTcpConnection`, adding threading for asynchronous acceptance and direct management of the environment socket.

---

## Startup and Shutdown

### bool StartListening(const FString& IPAddress, int32 Port)
Starts a TCP server on the given port and binds a socket that listens for up to 2 clients. Internally creates a `ListeningSocket` and starts the accept thread using `StartAcceptThread()`.

### void CloseConnection()
Shuts down the TCP server, stops the accept thread, and releases all sockets (admin, environment, listening). Safely kills and deletes the `FRunnableThread`, clears socket state, and logs shutdown.

---

## Socket Management

### bool AcceptEnvConnection(FSocket* InNewSocket)
Accepts a connection from the environment. If `EnvSocket` is already active, the new socket is closed and rejected. If accepted, the accept thread is stopped.

### bool SendMessageEnv(const FString& Data)
Sends a UTF-8 string message to the environment socket. Appends `STEP` when used via the bridge's `SendData()` wrapper.

### FString ReceiveMessageEnv(int32 BufSize)
Reads a message of up to `BufSize` bytes from the environment socket and returns it as an `FString`. Returns empty if no socket is active or no data is available.

---

## Threads

### void StartAcceptThread()
Creates and launches the dedicated thread for accepting incoming connections. Binds `FAcceptRunnable` to a `FRunnableThread` and tracks its lifecycle. Logs success or failure.

- Thread name: `"SingleEnvAcceptThread"`
- Priority: Normal
- Restart behavior: Only started once during listening

### Accept Thread (FAcceptRunnable)

`USingleTcpConnection` launches a background thread to accept environment connections asynchronously. This thread runs independently of the game thread and repeatedly polls for pending connections.

#### Class: FAcceptRunnable
`FAcceptRunnable` is the runnable class powering the thread.

##### Constructor
```cpp
FAcceptRunnable::FAcceptRunnable(USingleTcpConnection* InOwner);
```
Stores a reference to the connection that owns the socket.

##### uint32 Run()
Main loop:
- While not stopped and `Owner` + `ListeningSocket` are valid:
  - Call `HasPendingConnection()` to check for pending sockets.
  - If true, call `Owner->AcceptConnection()`.
  - Sleep for 0.1 seconds each cycle to avoid spinning.

##### void Stop()
Signals the thread to stop by setting `bStop = true`. Safe for use during shutdown and in `CloseConnection()`.

The thread is terminated either after accepting an environment socket or during explicit shutdown.

---

## Logging

Throughout its lifecycle, `USingleTcpConnection` logs key events such as:
- Socket setup success/failure
- Acceptance and rejection of new connections
- Data transmission results
- Thread start and stop status

These logs help trace the lifetime of each connection and make debugging more efficient.

---
