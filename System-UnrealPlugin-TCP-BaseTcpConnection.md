# BaseTcpConnection

`UBaseTcpConnection` defines a shared foundation for handling TCP connections between Unreal Engine and external Python clients. It is used as a superclass for specialized implementations like `USingleTcpConnection`, and provides support for listening sockets, message transmission, and multi-client delegation.

---

## Overview

This class accepts incoming TCP clients, routes them as admin or environment sockets, and provides message passing utilities for both. It does not manage threads itself but is designed to be safely used from threaded contexts.

The bridge layer interacts with this class to receive data and manage connected clients.

---

## Connection Acceptance

### bool AcceptConnection()
Attempts to accept a new incoming socket connection on the `ListeningSocket`.
- The first accepted connection becomes the "admin" socket.
- Subsequent connections are passed to `AcceptEnvConnection()`.
- Returns `true` on successful connection and handshake.

### virtual bool AcceptEnvConnection(FSocket* NewSocket)
Virtual method to be implemented by subclasses. Defines how non-admin (environment) connections should be handled.

### FSocket* GetListeningSocket()
Returns the internal `ListeningSocket` pointer for use in monitoring or threading contexts.

---

## Messaging API

### bool SendMessageAdmin(const FString& Data)
Sends a UTF-8 message to the connected admin socket. Returns `true` if the message was successfully transmitted.

### FString ReceiveMessageAdmin(int32 BufSize)
Receives and returns a UTF-8 string from the admin socket. Returns an empty string if no data is available or if the socket is invalid.

### bool SendMessageEnv(const FString& Data) *(expected in subclass)*
Subclasses must implement this to send messages to the environment connection (e.g., Python agent).

### FString ReceiveMessageEnv(int32 BufSize) *(expected in subclass)*
Subclasses must implement this to read messages from the environment connection.

---

## Handshake

### void SetHandshake(const FString& InHandshakeMsg)
Sets the message that will be sent automatically to the admin client upon successful connection.

### void SendHandshake()
Sends the previously stored handshake message to the connected admin client.

---

## Logging

`UBaseTcpConnection` provides logging for all major connection events including acceptance, message send/receive, and socket errors.

---
