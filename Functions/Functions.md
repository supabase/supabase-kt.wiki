The Functions plugin provides a Edge Functions API Client using Kotlin Coroutines and DSLs.

### Installation

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:functions-kt:VERSION")
}
```

Install plugin in main supabase client. See [Getting started](https://github.com/supabase-community/supabase-kt/wiki/Getting-Started) for more information
```kotlin
val client = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {
    
    //...
    
    install(Functions) {
        // settings
    }
    
}
```

Access the functions Plugin
```
client.functions
```

or create standalone module, **if you really only need this Supabase Module**
```kotlin
val functions = standaloneSupabaseModule(Functions, url = "https://your.functions.url.com", apiKey = "your-api-key")
```

**Note:** To use authentication, you need to install and use the [GoTrue](https://github.com/supabase-community/supabase-kt/wiki/GoTrue) plugin or set the jwtToken property in the module config

**Note:** supabase-kt uses kotlin.serialization for serialization. Make sure to add @Serializable to your data classes and add the serialization plugin to your gradle plugins.
Learn more: [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization#introduction-and-references)

## Usage

#### Executing a function directly

```kotlin
@Serializable
data class SomeData(val name: String)

val response: HttpResponse = client.functions("test")
//with body
val response: HttpResponse = client.functions(
    function = "test",
    body = SomeData("Name")
    headers = Headers.build {
        append(HttpHeaders.ContentType, "application/json")
    }
)
```

#### Storing the function in a variable to recall it multiple times

```kotlin
@Serializable
data class SomeData(val name: String)

val testFunction: EdgeFunction = client.functions.buildEdgeFunction(
    function = "test",
    headers = Headers.build {
        append(HttpHeaders.ContentType, "application/json")
    }
)

val response: HttpResponse = testFunction()
//with body
val response: HttpResponse = testFunction(SomeData("Name"))
```