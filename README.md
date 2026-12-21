<p align="center">
  <a href="https://rudderstack.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://cdn.rudderlabs.com/brand/logo_watermark_dark.png">
      <img alt="RudderStack" width="512" src="https://cdn.rudderlabs.com/brand/logo_watermark_light.png">
    </picture>
  </a>
</p>

# What is RudderStack?

[RudderStack](https://rudderstack.com/) is a **customer data pipeline** tool for collecting, routing and processing data from your websites, apps, cloud tools, and data warehouse.

More information on RudderStack can be found [here](https://github.com/rudderlabs/rudder-server).

## Integrating MoEngage with RudderStack's iOS SDK

1. Add [Moengage](https://app.moengage.com/) as a destination in the [Dashboard](https://app.rudderstack.com/) and define all the fields.

2. Rudder-Moengage is available through [Swift Package Manager](https://www.swift.org/documentation/package-manager/). In Xcode, go to **File > Add Package Dependencies**, enter `https://github.com/rudderlabs/rudder-integration-moengage-ios` and add the `Rudder-Moengage` product. Or add it to your `Package.swift`:

```swift
.package(url: "https://github.com/rudderlabs/rudder-integration-moengage-ios", from: "2.5.0")
```

> **Note:** CocoaPods trunk is read-only, so Rudder-Moengage is no longer published to CocoaPods. The versions already published there keep working. New features, fixes and maintenance releases ship only through Swift Package Manager. Use SPM, or move to it, to get the latest updates.

Existing CocoaPods users can keep using:

```ruby
pod 'Rudder-Moengage'
```

3. After adding the dependency followed by ```pod install```, you can add the imports to your ```AppDelegate.m``` file, as shown:

```
#import "RudderMoengageFactory.h"
```

## Initialize ```RudderClient```

Put this code in your ```AppDelegate.m``` file under the method ```didFinishLaunchingWithOptions```
```
RSConfigBuilder *builder = [[RSConfigBuilder alloc] init];
[builder withDataPlaneUrl:<YOUR_DATA_PLANE_URL>];
[builder withFactory:[RudderMoengageFactory instance]];
[RSClient getInstance:<YOUR_WRITE_KEY> config:[builder build]];
```

## Send Events

Follow the steps from the [RudderStack iOS SDK](https://github.com/rudderlabs/rudder-sdk-ios).

## Contact Us

If you come across any issues while configuring or using this integration, feel free to start a conversation on our [Slack](https://resources.rudderstack.com/join-rudderstack-slack) channel. We will be happy to help you.
