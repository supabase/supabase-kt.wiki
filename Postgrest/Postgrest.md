The Postgrest plugin provides a Postgrest API Client using Kotlin Coroutines and DSLs.

### Installation

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:postgrest-kt:VERSION")
}
```

Install plugin in main supabase client. See [Getting started](https://github.com/supabase-community/supabase-kt/wiki/Getting-Started) for more information
```kotlin
val client = createSupabaseClient {
    
    //...
    
    install(Postgrest) {
        // settings
    }
    
}
```

## Usage:
- [Make Database Calls](https://github.com/supabase-community/supabase-kt/wiki/Make-Database-Calls)
- [Execute database functions](https://github.com/supabase-community/supabase-kt/wiki/Execute-Database-functions)