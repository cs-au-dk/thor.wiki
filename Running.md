# Running
- Start the test server, by running the following commands from the ```BacklogRunner``` folder
  ```
  ./redis-start.sh
  node --harmony queuedaemon.js
  ```

  The server hosts the web interfaces, and spawns a pool of emulators.
  The size of the emulator pool can be adjusted in the file ```BacklogRunner/config.js```.

- Schedule new test jobs from the web interface
  ```
  http://localhost:3043/thor
  ```

  Tooltips on the web page provide a description of the options available.

- Manage existing, scheduled jobs (e.g. delay, kill, prioritize) using the Kue web page on
  ```
  http://localhost:3043
  ```