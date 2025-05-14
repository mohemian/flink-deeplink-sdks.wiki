# FLINK.deeplink Enterprise – System Overview & SDKs

The FLINK.deeplink system provides an enterprise ready solution for **deferred deep linking**. It ensures a seamless transition from web to app by capturing user intent at click-time and restoring it post-install.

---

## 📦 Components

1. **Routing Site**  
  A server-rendered web application that encodes deep link parameters and stores them on the user’s device before redirecting to the app store.

2. **iOS SDK**  
  A native Swift SDK that reads and decodes previously stored deep link parameters and reconstructs the original deep link URL in-app.

3. **Android SDK**
  A native Kotlin SDK that reads and decodes previously stored deep link parameters and reconstructs the original deep link URL in-app.

---

## 🧭 System Flow

1. A user clicks a deep link
1. The deep link is handled by the integrators web server which hands off the user to the FLINK.deeplink Routing Site
2. The FLINK.deeplink Routing Site:
   - Stores the original deep link on the users device
   - Redirects them to the appropriate store (App Store on iOS, Play Store on Android)
3. The user installs the app from the store
4. On app launch, the SDK reconstructs the original deep link
5. The app can then use the deep link to navigate the user to the correct screen.

---

## 🚀 Routing Site

### Overview

The Routing Site is a self-contained web application. It handles incoming deep links and prepares context information for the mobile SDKs.

- It can be deployed as a Docker container
- It accepts configuration via environment variables

### Deep Link Forwarding Rules

When handing users off to the FLINK.deeplink Routing Site, the original deep link must be passed as a URL-encoded parameter.

#### Parameter Specification

**Parameter Name**

- Name: deeplink
- Case: Sensitive
- Required: Yes

**Parameter Value**

- Must be URL-encoded
- Must be a valid URL
- Must match the configured allowed origin domain (see `DEEP_LINK_ORIGIN` below)

### URL Structure

```
https://flink.example.com?deeplink=<url-encoded-original-deep-link>
```

Where `flink.example.com` is where you are hosting the routing site.

#### Examples

Basic Deep Link
- Original: `https://example.com/products`
- Forwarding URL: https://flink.example.com?deeplink=https%3A%2F%2Fexample.com%2Fproducts

Deep Link with Query Parameters
- Original: https://example.com/products?id=123&color=blue
- Forwarding URL: https://flink.example.com?deeplink=https%3A%2F%2Fexample.com%2Fproducts%3Fid%3D123%26color%3Dblue

Deep Link with Special Characters
- Original: https://example.com/products/über-product
- Forwarding URL: https://flink.example.com?deeplink=https%3A%2F%2Fexample.com%2Fproducts%2F%C3%BCber-product

### Deployment via Docker

```
# Step 1: Authenticate Docker with AWS ECR
aws ecr get-login-password --region <region> \
  | docker login --username AWS --password-stdin <aws-account-id>.dkr.ecr.<region>.amazonaws.com

# Step 2: Pull the latest image of the routing site
docker pull <aws-account-id>.dkr.ecr.<region>.amazonaws.com/flink-deeplink-site:latest

# Step 3: Run the container using a local environment file
docker run -p 3000:3000 --env-file .env.example \
  <aws-account-id>.dkr.ecr.<region>.amazonaws.com/flink-deeplink-site:latest

```

The following environment variable sneed to be configured for the routing site to work

```
# .env.example — FLINK.deeplink Routing Site Configuration

# Display name of your app
APP_NAME=(...)

# Short description of your app
APP_DESCRIPTION=(...)

# Direct URL to your app icon (must be HTTPS).
APP_ICON_URL=https://(...).jpg

# iOS App Store URL of your app
IOS_STORE_URL=https://apps.apple.com/(...)

# Google Play Store URL of your app
ANDROID_STORE_URL=https://play.google.com/(...)

# A unique identifier for the app that should handle the deep link (e.g., bundle identifier or package name)
DEEP_LINK_TARGET_APP_IDENTIFIER=com.example.app

# The allowed origin domain of your original deep link
DEEP_LINK_ORIGIN=https://example.com

```

You’ll receive access to the container image and registry token upon request.

## 🍎 iOS SDK

### Installation

#### CocoaPods

1. Add the following to your `Podfile`:

```ruby
source 'https://github.com/mohemian/flink-deeplink-sdks.git'
source 'https://cdn.cocoapods.org'

target 'YourApp' do
  use_frameworks!
  pod 'FlinkDeepLink'
end
```

2. Run `pod install` in your terminal
3. Open the generated `.xcworkspace` file

### Usage

1. Import the SDK in your app:

```swift
import FlinkDeepLink
```

2. Initialize your FLINK.deeplink instance:

```swift
let flink = DeepLink(config: .init(
    retrievalType: .always,
    targetAppIdentifier: "com.your.app.identifier"
))
```

The configuration options include:
- `retrievalType`: Specifies when to retrieve the deep link (`.always` to retrieve on each invocation, or `.deferred` to only retrieve once after installation)
- `targetAppIdentifier`: The deep link's target app identifier, as specified in your FLINK.deeplink Routing Site configuration.

3. Retrieve the deferred deep link:

```swift
Task {
    let result = await flink.retrieveDeepLink()

    if let url = result?.deeplink {
        print(url.absoluteString)
    }
}
```

### Example Implementation

Here's a complete example using SwiftUI that handles the deferred deep link on app launch:

```swift
import SwiftUI
import FlinkDeepLink

struct ContentView: View {
    let flink = DeepLink(config: .init(
        retrievalType: .deferred,
        targetAppIdentifier: "com.flinklink.demo"
    ))

    @State private var deepLink: String? = nil

    var body: some View {
        VStack {
            if let deepLink {
                Text(deepLink)
            }
        }
        .padding()
        .onAppear {
            Task {
                let result = await flink.retrieveDeepLink()

                if let url = result?.deeplink {
                    Task { @MainActor in
                        self.deepLink = url.absoluteString
                    }
                }
            }
        }
    }
}
```

## 🤖 Android SDK

*Coming soon*

## License

The FLINK.deeplink mobile SDKs are licensed under a proprietary license as specified in [LICENSE](https://github.com/mohemian/flink-deeplink-sdks/blob/main/LICENSE).