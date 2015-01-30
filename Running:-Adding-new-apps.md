# Configuring New Apps

## Instrumentation

This step is necessary in order for the instrumentation to work on your app.

- Open ```Instrumentation/SootAndroidInstrumentation/src/main/resources/apps.xml```

- Add your new project to the file:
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

- 

## Web interface