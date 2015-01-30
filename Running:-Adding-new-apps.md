# Configuring New Apps

A few steps is necessary in order to use Thor on new apps.

## Step 1 (instrumentation)

This step is necessary in order for the instrumentation to work on your app.

Note: The step may be skipped if you do not plan to run Thor in the redundancy reduction mode, or using the snapshot option.

### For Espresso test suites

- Open ```Instrumentation/SootAndroidInstrumentation/src/main/resources/apps.xml```, and add your new project

  ```
  <app id="app.package.name">
    <dirs>
      <dir name="APP_CLASSES">/absolute/path/to/app/build/intermediates/classes/debug</dir>
    </dirs>
    <files>
      <file name="TEST_APK">/absolute/path/to/app/app-debug-test-unaligned.apk</file>
    </files>
  </app>
  ```

- Open the ```build.gradle``` file of your app, and add

  ```
  buildscript {
    repositories {
      mavenLocal()
    }
    dependencies {
      classpath 'dk.au.cs.thor.gradle:instrumentation:1.0.0'
    }
  }

  apply plugin: 'instrumentation'
  ```

- Compile your app, usually
  ```
  ./gradlew clean assembleDebug assembleDebugTest
  ```

### For Robotium test suites

TBD

## Step 2 (web interface)

This step makes your test suite available in the web interface, such that test executions can be scheduled using Thor.

- Add the following to the ```projects``` object in the ```BacklogRunner/config.js``` file

  ```
  "app.package.name": {
    srcDir: "/absolute/path/to/app/src",
    classDir: "/absolute/path/to/app/build/intermediates/classes/debug",
    apks: {
      debug: "/absolute/path/to/app/build/apk/app-debug-unaligned.apk",
      debugTest: "/absolute/path/to/app/build/apk/app-debug-test-unaligned.apk"
    }
  }
  ```

- Restart the queuedaemon from the ```BacklogRunner``` folder

  ```
  node --harmony queuedaemon.js
  ```

Note: A cache of the available tests is kept in the folder ```~/backlogOut/test-extractor```. If you add new tests to your test suite, remember to delete the cache.

```
rm -rf ~/backlogOut/test-extractor/app.package.name/
```