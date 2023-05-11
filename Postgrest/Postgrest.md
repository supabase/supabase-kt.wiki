# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

The Postgrest plugin provides a Postgrest API Client using Kotlin Coroutines and DSLs.

### Installation

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:postgrest-kt:VERSION")
}
```

Install plugin in main supabase client. See [Getting started](https://github.com/supabase-community/supabase-kt/wiki/Getting-Started) for more information
```kotlin
val client = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {
    
    //...
    
    install(Postgrest) {
        // settings
    }
    
}
```

Access the postgrest Plugin
```
client.postgrest
```

or create standalone module, **if you really only need this Supabase Module**
```kotlin
val postgrest = standaloneSupabaseModule(Postgrest, url = "https://your.postgrest.url.com", apiKey = "your-api-key")
```

**Note:** To use authentication, you need to install and use the [GoTrue](https://github.com/supabase-community/supabase-kt/wiki/GoTrue) plugin or set the jwtToken property in the module config

## Usage:
- [Make Database Calls](https://github.com/supabase-community/supabase-kt/wiki/Make-Database-Calls)
- [Execute database functions](https://github.com/supabase-community/supabase-kt/wiki/Execute-Database-functions)