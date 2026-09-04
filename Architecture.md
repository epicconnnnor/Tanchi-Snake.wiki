# Architecture

Tanchi Snake uses a client-server architecture where the game server is responsible for maintaining the authoritative state of the game.

## High-Level Architecture

```text
                ┌─────────────────┐
                │     Browser     │
                │  HTML/CSS/JS    │
                └────────┬────────┘
                         │
                    WebSocket
                         │
                         ▼
                ┌─────────────────┐
                │   Caddy Proxy   │
                │    HTTPS/WSS    │
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │  Spring Boot    │
                │     Server      │
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │   Game State    │
                │                 │
                │ Players         │
                │ Snakes          │
                │ Movement        │
                │ Collisions      │
                └─────────────────┘