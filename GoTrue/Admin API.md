# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

**For admin methods you need the service role secret which you should never share with anyone nor include it with your
app.**

```kotlin
val client = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {
    //[...]

    install(GoTrue) {
        alwaysAutoRefresh = false
        autoLoadFromStorage = false
    }

}

client.gotrue.importAuthToken("service role secret") 
```

**Get all users**

```kotlin
val users: List<UserInfo> = client.gotrue.admin.retrieveUsers()
```

**Register new users**

```kotlin
client.gotrue.admin.createUserWithEmail {
    email = "example@foo.bar"
    password = "12345678"
    autoConfirm = true //automatically confirm this email address
}
client.gotrue.admin.createUserWithPhone {
    phoneNumber = "123456789"
    password = "12345678"
}
```

**Update users**

```kotlin
client.gotrue.admin.updateUserById("uid") {
    phone = "12345679"
    phoneConfirm = true
}
```

**Generate links**

```kotlin
val (link, user) = client.gotrue.admin.generateLinkFor(LinkType.MagicLink) {
    email = "example@foo.bar"
}
val (link, user) = client.gotrue.admin.generateLinkFor(LinkType.Signup) {
    email = "example@foo.bar"
    password = "12345678"
}
```