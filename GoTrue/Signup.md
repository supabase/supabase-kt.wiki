Signup with an email:

```kotlin
val result = supabaseClient.gotrue.signUpWith(Email) {
    email = "example@email.com"
    password = "12345"
}
println(result.id)
```

Signup with a phone:

```kotlin
val result = supabaseClient.gotrue.signUpWith(Phone) {
    phoneNumber = "123456"
    password = "12345"
}
println(result.id)
```

Signup with a provider:

```kotlin
supabaseClient.gotrue.signUpWith(Google)
```

--> Works like logging in with a provider