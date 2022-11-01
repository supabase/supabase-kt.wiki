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

### See [RealtimeDemo](https://github.com/supabase-community/supabase-kt/blob/master/desktopDemo/src/jvmMain/kotlin/RealtimeDemo.kt) for a full example
