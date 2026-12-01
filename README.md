# AdbPairingHelper

ADB Pairing Helper is a helper app for [PermissionManagerX](https://github.com/mirfatif/PermissionManagerX), [WhatsRunning](https://github.com/mirfatif/WhatsRunning), [PrivacyX](https://github.com/mirfatif/PrivacyX) and our other sister apps which use ADB to gain privileges. Using Android's accessibility feature, it tries to auto-fill the ADB pairing code, which may save you the hassle of typing the code manually.

[Wireless Debugging](https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi) is available only on Android 11+. See the [ADB Guide](https://mirfatif.github.io/adb-guide/android-11/#auto-fill).

Additionally, starting with Android 17, using NSD to discover ADB ports requires [local network permission](https://developer.android.com/privacy-and-security/local-network-permission). If the app cannot request the local network access (possibly because requesting the `android.permission.ACCESS_LOCAL_NETWORK` may violate the [Play Store policy](https://support.google.com/googleplay/android-developer/answer/16909972#local_network)), ADB Pairing Helper can help with the [Port Discovery](https://mirfatif.github.io/adb-guide/mdns/#android-17).
