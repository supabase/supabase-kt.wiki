# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

Executing database functions is pretty straightforward:

```kotlin
client.postgrest.rpc("do_something")
//with parameters and filter
client.postgrest.rpc("do_something", mapOf("param1" to "value1")) {
    eq("id", 1) 
}
```