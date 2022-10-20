The Storage plugin provides a Storage API Client using Kotlin Coroutines and DSLs.

### Installation

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:storage-kt:VERSION")
}
```

Install plugin in main supabase client. See [Getting started](https://github.com/supabase-community/supabase-kt/wiki/Getting-Started) for more information
```kotlin
val client = createSupabaseClient {
    
    //...
    
    install(Storage) {
        // settings
    }
    
}
```

**Note:** To use authentication, you need to install and use the [GoTrue](https://github.com/supabase-community/supabase-kt/wiki/GoTrue) plugin.

Features:
- [Managing buckets](https://github.com/supabase-community/supabase-kt/wiki/Managing-Buckets)
- [Managing files](https://github.com/supabase-community/supabase-kt/wiki/Managing-files)