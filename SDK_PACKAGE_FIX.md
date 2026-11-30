# Android SDK package correction

GitHub's Ubuntu 24.04 runner publishes the Android 17 preview platform under `platforms;android-37.0` (not `platforms;android-37`). The workflow now installs the exact SDK package and Build Tools 37.0.0.
