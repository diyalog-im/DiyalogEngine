# DiyalogEngine

[![CI Status](https://img.shields.io/travis/djderasari@weblineindia.com/DiyalogEngine.svg?style=flat)](https://travis-ci.org/djderasari@weblineindia.com/DiyalogEngine)
[![Version](https://img.shields.io/cocoapods/v/DiyalogEngine.svg?style=flat)](https://cocoapods.org/pods/DiyalogEngine)
[![License](https://img.shields.io/cocoapods/l/DiyalogEngine.svg?style=flat)](https://cocoapods.org/pods/DiyalogEngine)
[![Platform](https://img.shields.io/cocoapods/p/DiyalogEngine.svg?style=flat)](https://cocoapods.org/pods/DiyalogEngine)

## Installation

Simply add the following line to your Podfile by updating \<version no> to the desired version.


```ruby
pod 'DiyalogEngine', :git => 'https://github.com/diyalog-im/DiyalogEngine.git', :tag => '<version no>'
```

DiyalogEngine also needs WebRTC. Add it to your Podfile as well:

```ruby
pod 'WebRTC', :git => 'https://github.com/diyalog-im/WebRTC.git', :tag => '156.8078.0'
```

DiyalogEngine 5.16.0 and later require iOS 14.0 or above.

### Upgrading from 5.15 or earlier

j2objc and opus are now built into DiyalogEngine:

1. Remove the `j2objc` and `opus` pods from your Podfile, and the `post_install` script you added for j2objc.
2. Set the WebRTC tag to `156.8078.0`.
3. Delete `import j2objc` lines and any `j2objc.` type prefixes from your code.
4. Run `pod install`, then Product → Clean Build Folder in Xcode.

## Author

Diyalog Yazılım Teknolojileri Ltd. Şti.

## License

DiyalogEngine is available under the MIT license. See the LICENSE file for more info.
