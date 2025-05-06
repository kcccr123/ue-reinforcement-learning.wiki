# MultiTcpConnection

`UMultiTcpConnection` is a subclass of `UBaseTcpConnection` designed for multi-environment reinforcement learning scenarios. It pairs with `MultiEnvBridge` to manage separate TCP sockets for each environment instance, allowing batched or parallel training.

---

## Overview

- Accepts one admin socket and `NumEnvironments` environment sockets.
- Routes messages to the correct environment based on an `ENV=` tag in the data.
- Delimits environment messages with a newline (`\n`) and aggregates incoming data with `||`.

This class ensures each environment communicates independently while sharing a single listening port.

---

## Connection Lifecycle

### bool StartListening(const FString& IPAddress, int32 Port)
- Closes any existing connections.
- Allocates `EnvSockets` and `PartialData` arrays sized to `NumEnvironments`.
- Binds a listening socket (backlog = `NumEnvironments + 1`).
- Starts the acceptance thread via `StartAcceptThread()`.

### bool AcceptEnvConnection(FSocket* InNewSocket)
- Acquires a lock on `EnvSocketMutex`.
- Finds the first empty slot in `EnvSockets` and assigns `InNewSocket`.
- Rejects and destroys the socket if all slots are full.
- Stops the accept thread when all environments are connected.

### void CloseConnection()
- Signals the accept thread to stop and kills it.
- Closes and destroys listening, admin, and all environment sockets.
- Clears `EnvSockets` and `PartialData` arrays under lock.

### bool IsConnected() const
Returns `true` if the admin socket is valid and all `EnvSockets` entries are non-null.

---

## Messaging API

### bool SendMessageEnv(const FString& Data)
- Parses `ENV=<id>` from `Data` to select the target `EnvSocket[id]`.
- Appends `\n` to the message.
- Sends the UTF-8 payload to the selected socket.
- Returns `false` if parsing fails or socket is invalid.

### FString ReceiveMessageEnv(int32 BufSize = 1024)
- Iterates over each `EnvSocket[i]` under lock.
- Calls `ReadFromSocket(i, EnvSocket[i], BufSize)` to extract full messages.
- Appends `;ENV=i` to each message and joins all with `||`.
- Returns an empty string if no new data is available.

---

## Acceptance Thread

### void StartAcceptThread()
Spawns an `FRunnableThread` named `"MultiEnvAcceptThread"` that runs a shared `FAcceptRunnable`. The thread calls `AcceptConnection()` repeatedly until all environment sockets are assigned.

---

## Helper Methods & Members

- **NumEnvironments** (`int32`): Number of environment sockets expected.
- **EnvSockets** (`TArray<FSocket*>`): One socket per environment.
- **PartialData** (`TArray<FString>`): Buffers for incomplete messages per environment.
- **EnvSocketMutex** (`FCriticalSection`): Protects socket and buffer arrays.

### FString ReadFromSocket(int32 EnvId, FSocket* Socket, int32 BufSize)
Reads available bytes from `Socket`, appends to `PartialData[EnvId]`, splits on `\n`, and returns the next complete line.

### int32 ExtractEnvIdFromData(const FString& Message)
Extracts the integer after `ENV=` in `Message`. Returns `-1` on failure.

### bool AreAllEnvsAssigned() const
Checks that every entry in `EnvSockets` is non-null.

---

*End of MultiTcpConnection documentation.*
