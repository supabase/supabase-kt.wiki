Example message dto:

```kotlin
//a data class for a message
@Serializable
data class Message(val text: String, @SerialName("author_id") val authorId: String, val id: Int)

```

<b>If you use the syntax with property references the client will automatically look for @SerialName annotations on your class property and if it has one it will use the value as the column name. (Only JVM, as JS doesn't support reflection)</b>

**Note:** supabase-kt uses kotlin.serialization for serialization. Make sure to add @Serializable to your data classes and add the serialization plugin to your gradle plugins.
Learn more: [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization#introduction-and-references)

#### Select

```kotlin
val result = client.postgrest["messages"]
    .select {
        //you can use that syntax
        Message::authorId eq "someid"
        Message::text neq "This is a text!"
        Message::authorId isIn listOf("test", "test2")

        //or this. But they are the same
        eq("author_id", "someid")
        neq("text", "This is a text!")
        isIn("author_id", listOf("test", "test2"))
    }

println(result.decodeList<Message>())
```

#### Insert

```kotlin
client.postgrest["messages"]
    .insert(Message("This is a text!", "someid", 1))
```

#### Update

```kotlin
client.postgrest["messages"]
    .update(
        {
            Message::text setTo "This is the edited text!"
        }
    ) {
        Message::id eq 2
    }
```

#### Delete

```kotlin
client.postgrest["messages"]
    .delete {
        Message::id eq 2
    }
```