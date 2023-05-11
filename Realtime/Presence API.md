# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

Like the [Postgrest Changes](https://github.com/supabase-community/supabase-kt/wiki/Listening-for-database-changes) the presences are also received as a [Flow](https://kotlinlang.org/docs/flow.html).

Let's say we have this data class:
```kotlin
@Serializable
data class PresenceData(val userId: Int, val username: String)
```

**Note:** supabase-kt uses kotlin.serialization for serialization. Make sure to add @Serializable to your data classes and add the serialization plugin to your gradle plugins.
Learn more: [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization#introduction-and-references)

And we want to know which users are online. We can do this by listening for presences:
```kotlin
val presenceFlow: Flow<PresenceAction> = channel.presenceFlow()

presenceFlow.collect {
    otherUsers += it.decodeJoinsAs<PresenceData>()
    otherUsers -= it.decodeLeavesAs<PresenceData>()
}
```

But we also have to send our own presence:
```kotlin
channel.track(PresenceData(2, "Example")) //send your "state"/presence to other clients
```