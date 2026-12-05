<div align="center">
	<a href="../../../README.md">Home</a> | <a href="../docnavigation.md">Documentation Navigation</a>
</div>

# Developer Setup

How to build and run InteractiveChecklists from source.

## System requirements

- OS: Windows, macOS or Linux (for development)
- Android Studio: Arctic Fox or newer
- JDK: Java 11+
- Android SDK: the API levels from `compileSdk` and `targetSdk` (see `app/build.gradle.kts`)

## Setup

1. **Prerequisites**
   - Install Android Studio and a compatible JDK.
   - Configure the Android SDK and an emulator, or use a physical device.
   - Optional, for the Python forwarder scripts: use a virtual environment and install the
     dependencies from `scripts/DCS-SCRIPTS-FOLDER-Experimental/requirements.txt`.

2. **Clone the repository**

   ```bash
   git clone https://github.com/arn-c0de/InteractiveChecklists.git
   cd InteractiveChecklists
   ```

3. **Open in Android Studio**
   - Open the `InteractiveChecklists` directory.
   - Let Gradle sync and download any missing SDK components.

## Build and run

- **Android Studio:** wait for the Gradle sync, select a device and click **Run**.
- **Command line:**

  ```bash
  ./gradlew assembleDebug   # build a debug APK
  ./gradlew installDebug    # install on a connected device
  ```

## Tests

Unit tests are under `app/src/test`:

```bash
./gradlew test
```

## Next steps

- [Contributing guide](../../../CONTRIBUTING.md)
- [Kotlin code structure](../technical/structure.md)
- [Translation and terminology guide](../technical/TRANSLATION_GUIDE.md)
- [DataPad quick start](QUICKSTART_DATAPAD.md) for testing live data with DCS
