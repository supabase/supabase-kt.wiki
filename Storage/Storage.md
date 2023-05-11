# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

The Storage plugin provides a Storage API Client using Kotlin Coroutines and DSLs.

### Installation

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:storage-kt:VERSION")
}
```

Install plugin in main supabase client. See [Getting started](https://github.com/supabase-community/supabase-kt/wiki/Getting-Started) for more information
```kotlin
val client = createSupabaseClient( {
    
    //...
    
    install(Storage) {
        // settings
    }
    
}
```

Access the storage Plugin
```
client.storage
```

or create standalone module, **if you really only need this Supabase Module**
```kotlin
val storage = standaloneSupabaseModule(Storage, url = "https://your.storage.url.com", apiKey = "your-api-key")
```

**Note:** To use authentication, you need to install and use the [GoTrue](https://github.com/supabase-community/supabase-kt/wiki/GoTrue) plugin or set the jwtToken property in the module config

Features:
- [Managing buckets](https://github.com/supabase-community/supabase-kt/wiki/Managing-Buckets)
- [Managing files](https://github.com/supabase-community/supabase-kt/wiki/Managing-files)
- [Resumable uploads](https://github.com/supabase-community/supabase-kt/wiki/Resumable-uploads)