# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

The Realtime plugin provides a Realtime API Client using Kotlin Coroutines and DSLs.

### Installation

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:realtime-kt:VERSION")
}
```

Install plugin in main supabase client. See [Getting started](https://github.com/supabase-community/supabase-kt/wiki/Getting-Started) for more information
```kotlin
val client = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {
    
    //...
    
    install(Realtime) {
        // settings
    }
    
}
```

Access the realtime Plugin
```
client.realtime
```

or create standalone module, **if you really only need this Supabase Module**
```kotlin
val realtime = standaloneSupabaseModule(Realtime, url = "wss://your.realtime.url.com", apiKey = "your-api-key")
```

Connect to the realtime websocket
```kotlin
client.realtime.connect()
```

**Note:** To use authentication, you need to install and use the [GoTrue](https://github.com/supabase-community/supabase-kt/wiki/GoTrue) plugin or set the jwtToken property in the module config

### Creating a channel:

```kotlin
val channel = supabaseClient.realtime.createChannel("#random") {

    presence {
        //presence options
    }

    broadcast {
        //broadcast options
    }

}

//after you called methods like broadcastFlow or postgrestChangeFlow, join the channel:
channel.join()
```

### See [demo](https://github.com/supabase-community/supabase-kt/tree/master/demos/chat-demo-mpp) for a complete example using realtime

**Note:** To use authentication, you need to install and use the [GoTrue](https://github.com/supabase-community/supabase-kt/wiki/GoTrue) plugin.

## Usage:
- [Listening for database changes](https://github.com/supabase-community/supabase-kt/wiki/Listening-for-database-changes)
- [Broadcast API](https://github.com/supabase-community/supabase-kt/wiki/Broadcast-API)
- [Presence API](https://github.com/supabase-community/supabase-kt/wiki/Presence-API)
