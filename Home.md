<a name="install"></a>
## Install the SDK

### CocoaPods
The recommended way to install the Jacky Affiliates SDK is to use [CocoaPods](http://www.cocoapods.org). Just add the `JackyAdvertiserSDK` pod to your `Podfile`:

```ruby
pod "JackyAdvertiserSDK" 
```

Now run `pod install` and you're ready to go.


### Manual

Alternatively, if you don't want to (or can't) use CocoaPods, you can install the SDK manually. To make the integration easier for you, we provide a framework package rather than a plain static library with separate headers.


#### Step 1: Download
Download the SDK archive from **TODO** and unzip it to an arbitrary location.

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

You can obtain your API key and secret from the [Jacky Advertiser Dashboard](http://www.example.com) **TODO**.


<a name="testmode"></a>
## Test mode

To make initial testing easier for you, we provide a **test mode**, which allows you to test all features of the SDK without further configuration in the Jacky Advertiser Dashboard.

**Important: Before you can submit actual tracking requests, you need to hit every tracking event once with test mode enabled! This is a safety net to ensure that your tracking code is correct. You can see the verification status for every event type in your [Jacky Advertiser Dashboard](http://www.example.com) *TODO*.**

By default, test mode is disabled, so let's enable it for now. You can toggle test mode via the `testModeEnabled` property on `JKYAdvertiserManager`. Make sure you do this **before** calling `startWithAPIKey:andAPISecret:`:

```objc
[JKYAdvertiserManager sharedManager].testModeEnabled = YES;

[[JKYAdvertiserManager sharedManager] startWithAPIKey:@"<YOUR API KEY>"
                                             andAPISecret:@"<YOUR API SECRET>"];
```

**Don't forget to disable test mode in your production code!**

