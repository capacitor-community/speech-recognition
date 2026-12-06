# Breaking Changes

This is a comprehensive list of the breaking changes introduced in the major version releases.

## Versions

- [Version 9.x.x](#version-9xx)
- [Version 8.x.x](#version-8xx)

## Version 9.x.x

### Capacitor 9

This plugin now supports **Capacitor 9**. The minimum Android SDK version is **26** and the iOS deployment target is **16.0**. Ensure your project meets these requirements before upgrading.

## Version 8.x.x

### Capacitor 8

This plugin now supports **Capacitor 8**. The minimum Android SDK version is **24** and the iOS deployment target is **15.0**. Ensure your project meets these requirements before upgrading.

### Removed methods on iOS

The methods `hasPermission()` and `requestPermission()` are no longer available on iOS. Use `checkPermissions()` and `requestPermissions()` instead.
