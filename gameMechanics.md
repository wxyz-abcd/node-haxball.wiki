## API and Game mechanics
```mermaid
sequenceDiagram
    participant Host
    participant Client
    Note right of Client: User triggers some event
    Client->>Host: Send event message
    Note left of Host: - onOperationReceived(event)<br/>- Apply event to current game state<br/>- Send the event to all clients
    Host->>Client: Send event message
    Note right of Client: Apply event to current game state
```
