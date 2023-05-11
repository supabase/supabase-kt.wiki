# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

Supabase supports Multi-Factor Authentication (currently only via TOTPs)

MFA Flow:

![mfa](https://user-images.githubusercontent.com/26686035/208106883-6b19a1c8-7845-40b3-b907-f6f863e51f2d.png)

For more information, see supabase's [blog post](https://supabase.com/blog/mfa-auth-via-rls)

## Setting up MFA

To set up MFA for a user, you need to enroll a new factor first via the MfaApi:

```kotlin
val factor = client.gotrue.mfa.enroll(FactorType.TOTP, friendlyName = "Name", issuer = "Issuer") //no other type supported currently
```

This factor provides additional data for every factor type. E.g. for TOTP, it provides the secret and the qr code url:

```kotlin
val qrCode = factor.data.qrCode //qrcode svg as string
val secret = factor.data.secret
```

Now you can create a challenge for the user to verify the factor:

```kotlin
val challenge = client.gotrue.mfa.createChallenge(factor.id)
```

After the user scanned the QR-Code you can verify the factor:

```kotlin
client.gotrue.mfa.verifyChallenge(factor.id, challenge.id, "123456") //123456 is the code the user entered

//or verify without creating a challenge
client.gotrue.mfa.createChallengeAndVerify(factor.id, "123456")
```

Now the factor is verified and the user is logged in using AAL2

## Logging in with MFA

Logging in with MFA starts pretty much the same as without MFA:

You log in using a provider:

```kotlin
supabaseClient.gotrue.loginWith(Email) {
    email = "example@email.com"
    password = "12345"
}
```

Then the user is logged in using AAL1

To log in using AAL2, you need to verify the user with a verified factor.
Verified factors are either stored in the user's session:

```kotlin
val verifiedFactors = client.gotrue.mfa.verifiedFactors
``` 

Or you can retrieve them using the Api:

```kotlin
val factors = client.gotrue.mfa.retrieveFactorsForCurrentUser().filter(UserMfaFactor::isVerified)
```

Now you can create a challenge for the user to verify the factor:

```kotlin
client.gotrue.mfa.createChallengeAndVerify(factor.id, "123456")
```

Now the user is logged in using AAL2.

To help you with the MFA flow, we provide multiple properties:

`MfaApi#isMfaEnabled` returns true if the user has at least one verified factor

`MfaApi#loggedInUsingMfa` returns true if the user is logged in using AAL2

And there are also `Flow` variants of these, emitting new values whenever the current session changes:

`MfaApi#isMfaEnabledFlow`

`MfaApi#loggedInUsingMfaFlow`

**Note:** supabase-kt doesn't know when you update 2FA factors on a different platform, so you may need to manually call `GoTrue#retriveUserForCurrentSession(true)` to update the factors locally.