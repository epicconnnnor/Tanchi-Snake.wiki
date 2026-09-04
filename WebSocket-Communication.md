# WebSocket Communication

Tanchi Snake uses WebSockets for real-time communication between the browser and the Spring Boot server.

## Why WebSockets?

Traditional HTTP communication requires a new request for each update.

For a real-time multiplayer game, this would introduce unnecessary latency.

WebSockets provide a persistent connection:

```text
Client ◄──────────────────► Server
       WebSocket Connection