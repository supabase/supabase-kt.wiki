# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

# Installation

Newest version: [![Maven Central](https://img.shields.io/maven-central/v/io.github.jan-tennert.supabase/supabase-kt)](https://search.maven.org/search?q=g%3Aio.github.jan-tennert.supabase)

supabase-kt consists of multiple modules. You can install each one independently, but all include the core module (supabase-kt) and you must install the module (Plugin) in your supabase client. See [Getting started](./Getting Started) for more information

Gradle:

```groovy
dependencies {
    implementation 'io.github.jan-tennert.supabase:[module e.g. functions-kt or gotrue-kt]:VERSION'

    //add ktor client engine (if you don't already have one, see https://ktor.io/docs/http-client-engines.html for all engines)
    //e.g. the CIO engine
    implementation 'io.ktor:ktor-client-cio:KTOR_VERSION'
}
```

Gradle Kotlin DSL:

```kotlin
dependencies {
    implementation("io.github.jan-tennert.supabase:[module e.g. functions-kt or gotrue-kt]:VERSION")

    //add ktor client engine (if you don't already have one, see https://ktor.io/docs/http-client-engines.html for all engines)
    //e.g. the CIO engine
    implementation("io.ktor:ktor-client-cio:KTOR_VERSION")
}
```

Add [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization#introduction-and-references) to your plugins if you want to use serialization for your classes

```kotlin 
plugins {
    id("org.jetbrains.kotlin.plugin.serialization") version KOTLIN_VERSION
}
```