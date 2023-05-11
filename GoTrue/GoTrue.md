# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

The GoTrue plugin provides a GoTrue API Client using Kotlin Coroutines and DSLs.

### Installation

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:gotrue-kt:VERSION")
}
```

Install plugin in main supabase client. See [Getting started](https://github.com/supabase-community/supabase-kt/wiki/Getting-Started) for more information
```kotlin
val client = createSupabaseClient(supabaseUrl = "...", supabaseKey = "...") {
    
    //...
    
    install(GoTrue) {
        // settings
    }
    
}
```

Access the gotrue Plugin
```
client.gotrue
```

or create standalone module, **if you really only need this Supabase Module**
```kotlin
val gotrue = standaloneSupabaseModule(GoTrue, url = "https://your.gotrue.url.com", apiKey = "your-api-key")
```

<details><summary>Feature table</summary>

Here you can see the supported features for the corresponding targets:

|               | Login                                            | Signup                                           | Verifying (Signup, Password Reset, Invite) | Logout | Otp                      |
|---------------|--------------------------------------------------|--------------------------------------------------|--------------------------------------------|--------|--------------------------|
| Desktop (JVM) | phone, password, oauth2 via callback http server | phone, password, oauth2 via callback http server | only with token                            | ✅      | only token               |
| Android       | phone, password, oauth2 via deeplinks            | phone, password, oauth2 via deeplinks            | token, url via deeplinks                   | ✅      | token, url via deeplinks |
| IOS           | phone, password, oauth2 via deeplinks            | phone, password, oauth2 via deeplinks            | token, url via deeplinks                   | ✅      | token, url via deeplinks |
| Web (JS)      | phone, password, oauth2                          | phone, password, oauth2                          | token, url                                 | ✅      | token, url               |

🕐 = to be implemented \
❌ = will not be implemented \
✅ = implemented

Session saving: ✅

</details>

## Usage:
- Authentication methods
  - [Login](https://github.com/supabase-community/supabase-kt/wiki/Login)
  - [Signup](https://github.com/supabase-community/supabase-kt/wiki/Signup)
  - [Sending OTPs](https://github.com/supabase-community/supabase-kt/wiki/GoTrue#send-otp-to-phoneemail)
  - [Sending recovery emails](https://github.com/supabase-community/supabase-kt/wiki/GoTrue#send-recovery-email)
  - [Verifying OTPs](https://github.com/supabase-community/supabase-kt/wiki/GoTrue#verify-token-signup-invite-recovery)
  - [Import custom JWTs](https://github.com/supabase-community/supabase-kt/wiki/GoTrue#import-jwt-token-auto-refresh-not-available)
  - [Logout](https://github.com/supabase-community/supabase-kt/wiki/GoTrue#logout)
- [Customizing session saving](https://github.com/supabase-community/supabase-kt/wiki/Session-Saving)
- [Admin API](https://github.com/supabase-community/supabase-kt/wiki/Admin-API)
- [Multi-Factor Authentication API](https://github.com/supabase-community/supabase-kt/wiki/MFA)


#### Send otp to phone/email

```kotlin
supabaseClient.gotrue.sendOtpTo(Email) {
    email = "example@email.com"
    password = "12345"
}
```

#### Send recovery email

```kotlin
supabaseClient.gotrue.sendRecoveryEmail("example@email.com")
```

#### Verify token (signup, invite, recovery)

```kotlin
supabaseClient.gotrue.verifyEmailOtp(OtpType.Email.SIGNUP, token = "token", email = "example@email.com")
supabaseClient.gotrue.verifyPhoneOtp(OtpType.Phone.SMS, token = "token", phoneNumber = "123456")
```

#### Import JWT token (auto refresh not available)

```
supabaseClient.gotrue.importAuthToken("your_token")
```

#### Logout

```kotlin
supabaseClient.invalidateSession()
```