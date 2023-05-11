# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

To receive database changes, make sure you have replication enabled for your table. [Learn more](https://supabase.com/docs/guides/database/replication)

Database changes a received as a [Flow](https://kotlinlang.org/docs/flow.html).
You can filter which changes you want to receive depending on the action type. \
Example:
```kotlin
val changeFlow: Flow<PostgresAction.Insert> = channel.postgresChangeFlow<PostgresAction.Insert>(schema = "public") {
    table = "test" //only listen for changes in table "test"
}

changeFlow.collect {
    println(it.decodeRecord<Message>())
}
```

You can also listen for all changes (not just inserts):
```kotlin
val changeFlow: Flow<PostgresAction> = channel.postgresChangeFlow<PostgresAction>(schema = "public") {
    table = "test"
}
```

And also restrict the row:
```kotlin
val changeFlow: Flow<PostgresAction> = channel.postgresChangeFlow<PostgresAction>(schema = "public") {
    table = "test"
    filter = "id=eq.${someId}"
}
```

**Note:** supabase-kt uses kotlin.serialization for serialization. Make sure to add @Serializable to your data classes and add the serialization plugin to your gradle plugins.
Learn more: [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization#introduction-and-references)

### See [Chat Demo](https://github.com/supabase-community/supabase-kt/tree/master/demos/chat-demo-mpp) for a full example
