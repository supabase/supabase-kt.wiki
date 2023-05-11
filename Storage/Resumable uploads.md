# Wiki deprecated. Use new [documentation](https://supabase.com/docs/reference/kotlin/introduction)

storage-kt supports the resumable upload api endpoint out of the box. (Currently under early access, request access in their support)

**Note:** This feature is currently experimental, so it might change in the future. Feel free to open an issue if you have any suggestions or problems.

You can see a full demo [here](https://github.com/supabase-community/supabase-kt/tree/master/demos/file-upload)

**Create or continue upload**
```kotlin
//JVM/Android
val upload = client.storage["test"].resumable.createOrContinueUpload(
    file = File("video.mp4"),
    path = "video.mp4",
)
//Android
val upload = client.storage["test"].resumable.createOrContinueUpload(
    uri = Uri.parse("content://media/external/video/media/1"),
    path = "video.mp4",
)
//Other platforms (you might create extension functions yourself
client.storage["test"].resumable.createOrContinueUpload(data = bytearray, source = "source for resuming after restart", path = "path")
```
**Start uploading**
```kotlin
upload.startOrResumeUploading()
```
**Pause & Resume the upload**
```kotlin
upload.pause()
delay(2000)
upload.startOrResumeUploading()
```
**Cancel upload**. Note: this will also remove the upload url from the cache
```
upload.cancel()
```

**Listen to upload progress**
```kotlin
upload.stateFlow.collect {
        println(it.paused)
        println(it.progress)
        println(it.status)
}
```

**Continue all cached uploads (after app restart/crash)**
```kotlin
//JVM/Android
client.storage["test"].resumable.continuePreviousFileUploads().forEach { upload ->
    scope.launch { 
        val upload = upload.await()
        upload.startOrResumeUploading()
    }
}
//Other platforms (you might want to create your own extension function)
client.storage["test"].resumable.continuePreviousUploads { source ->
    //create bytereadchannel from source
}.forEach { upload ->
    scope.launch { 
        val upload = upload.await()
        upload.startOrResumeUploading()
    }
}
```

## Caching

By default, storage-kt uses a disk based cache for the upload urls. You can customize the cache by changing the resumableCache in the Storage config. Examples:

**Save location urls to memory**
```kotlin
install(Storage) {
    resumable {
         cache = ResumableCache.Memory()
    }
}
```

**Save location urls to disk (default)**
```kotlin 
install(Storage) {
    resumable {
       cache = ResumableCache.Disk()
    }

