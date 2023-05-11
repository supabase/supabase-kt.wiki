# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

Independently of which supabase-kt module you installed, all of them include the core module.
To use one or multiple modules you have to create a supabase client:

```kotlin
val client = createSupabaseClient(
    supabaseUrl = "https://PROJECT_ID.supabase.co",
    supabaseKey = "YOUR_KEY"
)
```

Now if you use this, the client can't really do anything, so you need to install the modules (Plugins) you want to use:

For example, if you wamt to install the GoTrue module:

```kotlin
val client = createSupabaseClient(
    supabaseUrl = "https://PROJECT_ID.supabase.co",
    supabaseKey = "YOUR_KEY"
) {
    install(GoTrue)
}
```
All the main plugins have configuration options, such as a custom url. To configure a plugin you can use the builder on the install function:

```kotlin
val client = createSupabaseClient(
    supabaseUrl = "https://PROJECT_ID.supabase.co",
    supabaseKey = "YOUR_KEY"
) {
    install(GoTrue) {
        customUrl = "https://my-custom-auth-url.com"
    }
}
```

Every plugin includes an extension property on SupabaseClient to easily access the corresponding methods:

E.g.:
```kotlin
client.gotrue.loginWith(Email) {
    email = "example@email.com"
    password = "12345"
}
```

If you don't have the corresponding plugin installed, calling the extension property will throw an exception.

**Note:** supabase-kt uses kotlin.serialization for serialization. Make sure to add @Serializable to your data classes and add the serialization plugin to your gradle plugins.
Learn more: [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization#introduction-and-references)