## Table of Contents

* [Install the SDK](#install)
* [Integrate into your project](#integration)
* [Test mode](#testmode)
* [Tracking Events](#tracking)
    * [Tracking User Registrations](#tracking_register)
    * [Tracking In-App Purchases](#tracking_purchase)
    * [Tracking Custom Events](#tracking_custom)
* [Delegate](#delegate)
* [Further information](#further_information)


<a name="install"></a>
## Install the SDK

### CocoaPods
The recommended way to install the Jacky Advertiser SDK is to use [CocoaPods](http://www.cocoapods.org). Just add the `JackyAdvertiserSDK` pod to your `Podfile`:

```ruby
pod "JackyAdvertiserSDK" 
```

Now run `pod install` and you're ready to go.


### Manual

Alternatively, if you don't want to (or can't) use CocoaPods, you can install the SDK manually. To make the integration easier for you, we provide a framework package rather than a plain static library with separate headers.


#### Step 1: Download
Download the latest [SDK archive ZIP](https://github.com/jackymedia/jacky-advertiser-sdk-ios/archive/0.9.zip) and unzip it to an arbitrary location.

#### Step 2: Add Jacky Advertiser framework to project
Open the folder that was unzipped and drag and drop the `JackyAdvertiserSDK.framework` folder into the "Frameworks" group in your Xcode project (or somewhere else, if you want).

![Drag framework](wiki/images/framework_installation_1_drag_drop.png)

The "add files" dialog opens. Make sure to check "Copy items into destination group's folder (if needed)" to make sure the files end up in your project (rather than being referenced from your unzip location).

![Add dialog](wiki/images/framework_installation_2_add_dialog.png)


#### Step 3: Link with system frameworks
The Jacky Advertiser SDK needs your project to be linked with some system frameworks.

Select your project in the project navigator on the left, then select your app's target and select the "Build Phases" tab. Open the "Link Binary With Libraries" section and click **+** to add additional frameworks.

![Build phases](wiki/images/framework_installation_3_target_build_phases.png)


Find the **AdSupport** framework and add it. Repeat the process for the **SystemConfiguration** framework (if not already in the list).

![Add system framework](wiki/images/framework_installation_4_ad_support.png)

Finally, make sure that the **AdSupport** framework is marked as "optional" to ensure compatibility with iOS versions before iOS6.

![Make framework optional](wiki/images/framework_installation_5_optional_frameworks.png)


<a name="integration"></a>
## Integration

To get started, your app needs to identify itself. To do this, open your `AppDelegate.m` file, import the SDK's main header file and call `[JKYAdvertiserManager startWithAPIKey:andAPISecret:]` in `application:didFinishLaunchingWithOptions:`:

```objc
#import <JackyAdvertiserSDK/JackyAdvertiserSDK.h>

...

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // ...
    
    [[JKYAdvertiserManager sharedManager] startWithAPIKey:@"<YOUR API KEY>"
                                             andAPISecret:@"<YOUR API SECRET>"];

    // ...
}
```

You can obtain your API key and secret from the [Jacky Advertiser Dashboard](https://www.jackymedia.com/advertiser/).


<a name="testmode"></a>
## Test mode

To make initial testing easier for you, we provide a **test mode**, which allows you to test all features of the SDK without further configuration in the Jacky Advertiser Dashboard.

**Important: Before you can submit actual tracking requests, you need to hit every tracking event once with test mode enabled! This is a safety net to ensure that your tracking code is correct. You can see the verification status for every event type in your [Jacky Advertiser Dashboard](https://www.jackymedia.com/advertiser/).**

By default, test mode is disabled, so let's enable it for now. You can toggle test mode via the `testModeEnabled` property on `JKYAdvertiserManager`. Make sure you do this **before** calling `startWithAPIKey:andAPISecret:`:

```objc
[JKYAdvertiserManager sharedManager].testModeEnabled = YES;

[[JKYAdvertiserManager sharedManager] startWithAPIKey:@"<YOUR API KEY>"
                                         andAPISecret:@"<YOUR API SECRET>"];
```

**Don't forget to disable test mode in your production code!**



<a name="tracking"></a>
## Tracking Events

The Jacky Advertiser SDK allows you to track several different kinds of events, like user registrations, in-app purchases, or even custom events.

In general, the event tracking API is "fire and forget" - just submit your tracking request and forget about it. The Jacky SDK will do the heavy lifting and ensure that all events are delivered by repeating failed requests, monitoring the device's connectivity and potentially storing unsent tracking requests in a persistent queue for later retrying.

For this reason, the tracking API does not allow to pass completion blocks/callbacks. However, in case you are interested in failures (which is generally a good idea, especially during development), you can [register a delegate](#delegate).

**Please note: The SDK will detect if the user's app installation originates from the Jacky network (that is, if the user is coming from a Jacky ad). If this is not the case, event tracking is immediately disabled.**


<a name="tracking_register"></a>
### Tracking User Registrations

Tracking user registrations is easy. Just supply a unique user ID and an arbitrary (human-readable) name of that user:

```objc
[[JKYAdvertiserManager sharedManager] trackRegistrationOfUserWithId:@"123"
                                                            andName:@"John Doe"];
```

This code should usually be called within the completion handler for successful registrations. The user ID can be an arbitrary ID string, as long as it is unique.


<a name="tracking_purchase"></a>
### Tracking In-App Purchases

Depending on how you handle purchases, there are two alternatives for tracking them.

1. You can manually provide a product identifier, it's price (as an `NSDecimalNumber`) and the corresponding currency (as a 3-letter [ISO 4217 code](http://en.wikipedia.org/wiki/ISO_4217)):

    ```objc
	NSDecimalNumber *price = [NSDecimalNumber decimalNumberWithDecimal:[@(0.89f) decimalValue]];
	[[JKYAdvertiserManager sharedManager] trackInAppPurchaseWithProductIdentifier:@"com.example.testproduct"
	                                                                        price:price
	                                                                 currencyCode:@"EUR"];
	```


2. Or you can just provide an [`SKProduct`](https://developer.apple.com/library/mac/documentation/StoreKit/Reference/SKProduct_Reference/Reference/Reference.html) obtained from StoreKit, and the identifier, price and currency are automatically extracted:

	```objc
	SKProduct *product = ...
	[[JKYAdvertiserManager sharedManager] trackInAppPurchaseWithProduct:product];
	```

<a name="tracking_custom"></a>
### Tracking Custom Events

Apart from the built-in event types, you can also track custom events:

```objc
NSDictionary *userInfo = @{
    @"xyz": @42,
    @"foo": @"bar"
};
[[JKYAdvertiserManager sharedManager] trackCustomEvent:@"subscribed_to_newsletter"
                                              userInfo:userInfo];
```

The user info is optional and can contain any structure that can be [converted into valid JSON](https://developer.apple.com/library/ios/documentation/foundation/reference/nsjsonserialization_class/Reference/Reference.html).


**Please note:** Before you can track custom events, you need to define them in your [Jacky Advertiser Dashboard](https://www.jackymedia.com/advertiser/).



<a name="delegate"></a>
## Delegate

The `JKYAdvertiserManager` defines a delegate protocol that you can implement to get notified about certain events like tracking errors.

Just adopt the `JKYAdvertiserManagerDelegate` protocol (for example, in your `AppDelegate`):

```objc
@interface AppDelegate () <JKYAdvertiserManagerDelegate>
// ...
```

set the `delegate` property

```objc
[JKYAdvertiserManager sharedManager].delegate = self;
```

and implement the methods that you're interested in

```objc
#pragma mark - JKYAdvertiserManagerDelegate

- (void)jackyAdvertiserManager:(JKYAdvertiserManager *)manager trackingRequestDidFailWithError:(NSError *)error
{
    NSLog(@"Jacky tracking request failed: %@", error);
}
```


<a name="further_information"></a>
## Further information

Of course, we also have a [**full API reference**](http://jackymedia.github.io/jacky-advertiser-sdk-ios/).
