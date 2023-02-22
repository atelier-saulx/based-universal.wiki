## Using of Kotlin client with Android application

### 1. Gradle setup
Currently gradle is configured to publishing with Airhub credentials (same as old client).
The following repository must be added to get the library:

```
maven {
   url = uri("https://archiva.devtools.airhub.app/repository/internal/")
   credentials {
   username = System.getenv("AIRHUB_ARCHIVA_USERNAME")
   password = System.getenv("AIRHUB_ARCHIVA_PASSWORD")
   }
}
```

System variables are equal to:
```
AIRHUB_ARCHIVA_PASSWORD - s%Nv98q8s#8&
AIRHUB_ARCHIVA_USERNAME - applicationuser
```

### 2. Include client library
Kotlin client is configured as java-library so it takes default Java implementation of jna. It must be excluded from both dependencies and imported manually with @aar postfix:
```
implementation("com.saulx.based-client:core:$client_version") { exclude group: 'net.java.dev.jna'}
implementation("com.saulx.based-client:gson:client_version") {exclude group: 'net.java.dev.jna'}
implementation "net.java.dev.jna:jna:5.12.1@aar"
```
### 3. Include .so files
Gradle is not configured for publishing .so files and it must be included manually. Actual native library files are located at the path:
```
./kotlin-client/core/src/main/jniLibs
```
Also c libraries will be published with each release

Copy the folder and place it at the same path at your application.
