# TradPlus Yandex Adapter Swift Package

Swift Package Manager support for the TradPlus Yandex adapter (15.20.0).

## Installation

```text
https://github.com/tradplus/TradPlusAdSDK-SPM-Yandex.git
```

```swift
.package(url: "https://github.com/tradplus/TradPlusAdSDK-SPM-Yandex.git", exact: "15.20.0")
```

Third-party dependency: Yandex Mobile Ads SDK `8.5.0`; AppMetrica `6.6.0` (exact). Minimum iOS 15.

## Notes

- This package automatically resolves `TradPlusAdSDK` 15.20.0.
- **Required:** add `$(inherited) -ObjC` to the app target's `Other Linker Flags` for both Debug and Release configurations.
- Adapter classes are discovered by name at runtime. Without `-ObjC`, the app may build successfully while adapter classes are omitted from the executable.
