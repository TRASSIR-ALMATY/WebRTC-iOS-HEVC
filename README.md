# WebRTC with H.265/HEVC Support

## Installation

### Swift Package Manager
Add this package to your project in Xcode:
1. Go to File → Add Package Dependencies
2. Enter the repository URL: `https://github.com/TRASSIR-ALMATY/WebRTC-iOS-HEVC`
3. Select version `1.0.1` or use "Up to Next Major" with `1.0.1`

Or add it to your `Package.swift` file:
```swift
dependencies: [
    .package(url: "https://github.com/TRASSIR-ALMATY/WebRTC-iOS-HEVC", from: "1.0.1")
]
```

### CocoaPods
```ruby
pod 'WebRTC-lib'
```

### Local Build
```bash
git clone https://github.com/TRASSIR-ALMATY/WebRTC-iOS-HEVC
cd WebRTC-iOS-HEVC
./build_all.sh
```

## Modifications
- H.265/HEVC codec support for iOS
- VideoToolbox hardware acceleration
- 19 patches for WebRTC integration
- Based on WebRTC M139
