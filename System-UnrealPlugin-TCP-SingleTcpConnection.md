# SingleTcpConnection

`USingleTcpConnection` implements a TCP connection system for environments with a single Python client. It handles listening, accepting connections, and message communication between Unreal and the environment.

---

## Overview

`USingleTcpConnection` supports exactly one environment connection and one optional admin client. It is built on top of `UBaseTcpConnection`, adding threading for asynchronous acceptance and direct management of the environment socket.

---

## Startup and Shutdown

### bool StartListening(const FString& IPAddress, int32 Port)
Starts a TCP server on the given port and binds a socket that listens for up to 2 clients. Also starts the accept thread to handle incoming environment connections asynchronously.

### void CloseConnection()
Shuts down the TCP server, stops the accept thread, and releases all sockets (admin, environment, listening).

---

## Socket Management

### bool AcceptEnvConnection(FSocket* InNewSocket)
Accepts a connection from the environment. If an environment is already connected, the new socket is rejected and destroyed.

### bool SendMessageEnv(const FString& Data)
Sends a UTF-8 string message to the environment socket.

### FString ReceiveMessageEnv(int32 BufSize)
Reads a message of up to `BufSize` bytes from the environment socket and returns it as an `FString`.

---

## Threads

### Accept Thread (FAcceptRunnable)

`USingleTcpConnection` launches a dedicated background thread to accept incoming environment connections asynchronously. This thread runs independently of the main game thread and polls the listening socket at a short interval.

#### Class: FAcceptRunnable
`FAcceptRunnable` implements the `FRunnable` interface and contains the logic to monitor pending socket connections.

##### Constructor
```cpp
FAcceptRunnable::FAcceptRunnable(USingleTcpConnection* InOwner);
```
Stores a pointer to the owning connection and prepares internal flags.

##### uint32 Run()
The thread's main loop:
- Repeats until manually stopped or ownership is invalid.
- Checks the listening socket for pending connections using `HasPendingConnection()`.
- If one is found, calls `Owner->AcceptConnection()`.
- Sleeps briefly (0.1s) each loop to reduce CPU load.

##### void Stop()
Signals the loop to terminate by setting `bStop = true`. This is called during cleanup.

This thread is started in `StartListening()` and terminated in `CloseConnection()` or after the environment connects successfully.

---

## Logging

Throughout its lifecycle, `USingleTcpConnection` logs key events such as:
- Socket setup
- Acceptance
- Send/receive success and failures
- Thread start and stop events

This makes it easier to debug connection issues and monitor connection state.

---