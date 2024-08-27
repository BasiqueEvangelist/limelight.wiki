To start setting up your extension, add an optional dependency on Limelight:

```properties
# gradle.properties

limelight_version=0.1.0+1.21
```

```gradle
// build.gradle

repositories {
    maven { url 'https://maven.wispforest.io/releases/' } // owo-lib (limelight dependency)
    mavenLocal() // Limelight
}

dependencies {
	modCompileOnly "me.basiqueevangelist:limelight:${project.limelight_version}"
	modLocalRuntime "me.basiqueevangelist:limelight:${project.limelight_version}"
}
```

Now that you have Limelight's code in your development environment, you need to define a Limelight entrypoint:
```json5
// fabric.mod.json

{
    // ...

    "entrypoints": {
        "limelight": [
            "com.example.exampleextension.ExampleLimelightCompat"
        ]
    },

    // ...
}
```

```java
package com.example.exampleextension;

import me.basiqueevangelist.limelight.api.LimelightEntrypoint;
import me.basiqueevangelist.limelight.api.extension.LimelightExtension;

import java.util.function.Consumer;

public class ExampleLimelightCompat implements LimelightEntrypoint {
    @Override
    public void registerExtensions(Consumer<LimelightExtension> extensionRegistry) {
        // extensionRegistry.accept(MyFunExtension.INSTANCE);
    }
}
```