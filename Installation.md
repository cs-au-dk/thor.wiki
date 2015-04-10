# Install instructions

## Step 1 on Ubuntu 14 LTS Steps (prerequisites and emulator)

- Installing dependencies:

  ```
  sudo apt-get update
  sudo apt-get install openjdk-7-jdk git gnupg flex bison gperf build-essential \
  zip curl libc6-dev libncurses5-dev:i386 x11proto-core-dev \
  libx11-dev:i386 libreadline6-dev:i386 libgl1-mesa-glx:i386 \
  libgl1-mesa-dev g++-multilib mingw32 tofrodos \
  python-markdown libxml2-utils xsltproc zlib1g-dev:i386 \
  gradle curl redis-server dpkg-dev nodejs-legacy npm lib32z1 \
  ack-grep
  ```

- Installing the Android SDK(s):

  - Unzip the latest Android SDK from ```https://developer.android.com/sdk/index.html#Other``` to ```/home/USERNAME/android-sdk-linux```
  - Launch the Android SDK Manager: ```./home/USERNAME/android-sdk-linux/tools/android```
  - Install ```Android SDK Build-tools 21.0.0```, ```Android SDK Build-tools 19.0.0```, ```Android 5.0.1 (API 21)```, ```Android 4.4.2 (API 19)```, ```Android 4.1.2 (API 16)```, ```Android Support Repository```, ```Android Support Library```, and ```Google Repository``` (including other tools and SDKs that you may need)

- Setting up an SD card:
  ```
  cd /home/USERNAME/android-sdk-linux/tools
  ./mksdcard -l mysd1 1024M /home/USERNAME/android_images/mysd1.img
  ```

- Prepare the repository folder (the paths are fixed to the following)

  ```
  sudo mkdir -p /Volumes/Android4.4.3/
  sudo chown -R USERNAME /Volumes
  git clone https://github.com/cs-au-dk/thor.git /Volumes/Android4.4.3/thor
  ```

- Download the Android images

  ```
  curl www.brics.dk/thor/files/android-images.zip -o instrumented.zip
  mkdir -p /Volumes/Android4.4.3/thor/Android/out/target/product/generic_x86
  unzip instrumented.zip -d /Volumes/Android4.4.3/thor/Android/out/target/product/generic_x86
  ```

- Final setup

  - Change ```ANDROID_IMAGES_DEST_PATH``` in ```/Volumes/Android4.4.3/thor/Android/emulator1``` to ```/home/USERNAME/android_images```

  - In your ```.bashrc``` add ```ANDROID_HOME=/Volumes/Android4.4.3/thor/Android```

  - Run the script ```init.sh``` in the Android folder:
    ```
    cd /Volumes/Android4.4.3/thor/Android
    sudo ./init.sh
    ```

## Step 1 on Mac OS X


## Step 2 (building)

- Build the gradle plugin
  ```
  cd /Volumes/Android4.4.3/GradlePlugin
  ./gradlew install
  ```

- Build the instrumentation folder
  ```
  cd /Volumes/Android4.4.3/Instrumentation/SootAndroidInstrumentation
  ./gradlew install
  ```

- Build the Espresso wrapper
  
  ```
  cd /Volumes/Android4.4.3/Robotium2Espresso
  echo "sdk.dir=/home/USERNAME/android-sdk-linux" >> local.properties
  ./gradlew install
  ```

- Build every app in the `Applications` folder (```/Volumes/Android4.4.3/Applications```)
  - AnyMemo
    ```
    echo "sdk.dir=/home/USERNAME/android-sdk-linux" >> local.properties
    ./gradlew assembleFreeDebug assembleProDebugTest
    ```

  - Car-Cast, Numix Calculator (com.numix.calculator), Pocket Paint (Paintroid), and Pocket Code (Catroid-latest)
    ```
    echo "sdk.dir=/home/USERNAME/android-sdk-linux" >> local.properties
    ./gradlew assembleDebug assembleDebugTest
    ```

- Download the Node.js dependencies
    ```
    cd /Volumes/Android4.4.3/thor/BacklogRunner
    npm install
    ```