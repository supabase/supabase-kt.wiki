# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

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

**Note:** By default, when signing up with Email or Phone, the user is not automatically logged-in. The user will receive an email or a text message with a confirmation link or code. You can setup deeplinking for automatic login (see [OAuth for Android/IOS](https://github.com/supabase-community/supabase-kt/wiki/Login)) or verify a confirmation code using [GoTrue#verifyEmailOtp/verifyPhoneOtp](https://github.com/supabase-community/supabase-kt/wiki/GoTrue#verify-token-signup-invite-recovery)

You can disable this in the supabase auth provider settings.

Signup with a provider:

```kotlin
supabaseClient.gotrue.signUpWith(Google)
```

(Works like logging in with a provider)