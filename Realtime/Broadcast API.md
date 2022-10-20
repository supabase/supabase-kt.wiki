Like the [Postgrest Changes](https://github.com/supabase-community/supabase-kt/wiki/Listening-for-database-changes) the broadcast messages are also received as a [Flow](https://kotlinlang.org/docs/flow.html).

#### Example:

Position class:

```kotlin
@Serializable
data class Position(val x: Int, val y: Int)
```

**Listen for broadcasts**

```kotlin
val broadcastFlow: Flow<Position> = channel.broadcastFlow("position")

broadcastFlow.collect {
    println(it)
}
```

**Broadcast messages**

```kotlin
channel.broadcast("position", Position(20, 30)) //broadcast your position to other clients (in the event "position")
```