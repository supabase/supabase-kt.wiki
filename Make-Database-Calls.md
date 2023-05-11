# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

Example message dto:

```kotlin
//a data class for a message
@Serializable
data class Message(val text: String, @SerialName("author_id") val authorId: String, val id: Int)

```

<b>As of version 0.9.0: If you use the syntax with property references the client will automatically convert the property name to the column name depending on the propertyConversionMethod (customizable via Postgrest Config).</b>
<b>By default it converts camel case to snake case (all platforms), but you can change it, so it uses the SerialName annotation value (only JVM because of reflection)</b>

<b>Before version 0.9.0: only the SerialName annotation method was supported</b>

**Note:** supabase-kt uses kotlin.serialization for serialization. Make sure to add @Serializable to your data classes and add the serialization plugin to your gradle plugins.
Learn more: [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization#introduction-and-references)

#### Select

```kotlin
val result = client.postgrest["messages"]
    .select {
        //you can use that syntax
        Message::authorId eq "someid"
        Message::text neq "This is a text!"
        Message::channelId isIn listOf("test", "test2")

        //or this. But they are the same
        eq("author_id", "someid")
        neq("text", "This is a text!")
        isIn("channel_id", listOf("test", "test2"))
        
        //use and + or to combine multiple filters
        or {
            eq("author_id", "someid")
            and {
                eq("author_id", "someid")
                neq("text", "This is a text!")
            }
        }
    }

println(result.decodeList<Message>())
```
Restrict which columns you want to receive
```kotlin
val result = client.postgrest["messages"]
    .select(Columns.type<Message>()) { //use Columns.type to get all columns of a type's properties
        Message::authorId eq "someid"
    }
//or use Columns.list
val result = client.postgrest["messages"]
    .select(Columns.list("text")) { 
        Message::authorId eq "someid"
    }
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