Like the [Postgrest Changes]() the broadcast messages are also received in a flow.

#### Example:

Position class:

```kotlin
@Serializable
data class Position(val x: Int, val y: Int)
```

**Listen for broadcasts**

```kotlin
val broadcastFlow: Flow<Position> = channel.broadcastFlow("position")
```

**Broadcast messages**

```kotlin
channel.broadcast("position", Position(20, 30)) //broadcast your position to other clients (in the event "position")
```