The FLINK.deeplink system offers an enterprise-ready solution for deferred deep linking, ensuring a seamless user journey from web to app. It captures user intent at click-time and restores it post-install, enabling smooth onboarding and contextual routing across mobile platforms.

## 📦 Components

**Routing Site:**

A server-rendered web application that encodes deep link parameters, securely caches them on the user’s device, and redirects to the appropriate app store.

**iOS SDK**

A native Swift SDK that retrieves the cached deep link data and reconstructs the original URL inside your app.

**Android SDK**

A native Kotlin SDK providing the same functionality as the iOS SDK. (Documentation coming soon)

## 🛡️ System Flow

1. A user clicks a deep link.
2. The link is handled by the integrator’s web server, which forwards the user to the FLINK.deeplink Routing Site.
3. The Routing Site:
  - Caches the original deep link on the user’s device.
  - Redirects the user to the correct store (App Store or Play Store).
4. The user installs the app.
5. On first app launch, the SDK retrieves and reconstructs the deep link.
6. Your app uses the deep link to navigate the user to the relevant screen or flow.

## 🚀 Routing Site

### Overview

The FLINK.deeplink Routing Site is available in two distinct deployment models to suit different operational needs:

- **Enterprise (Self-hosted) Deployment**: A containerized solution intended for organizations who prefer to host the Routing Site themselves, often within their own infrastructure or cloud environment. This model is fully described below, including Docker setup and configuration.
- **Managed Deployment (Hosted)**: For partners who prefer not to manage their own infrastructure, a hosted version of the Routing Site is also available. This eliminates the need for self-hosting and operational maintenance.

> 📨 To request access to either a managed environment, please contact us to initiate onboarding and provisioning.

The Routing Site is a self-contained web app. It transforms incoming links into device-cached tokens for later retrieval by the mobile SDKs.

### Deep Link Forwarding Rules

> ⚠️ For the Enterprise (Self-hosted) deployment, deep links must never contain sensitive information (e.g., personal identifiers, authentication tokens, or secrets). All incoming deep links are considered untrusted and should be validated or sanitized by your app before use.

When forwarding users to the Routing Site, the original deep link must be passed as a URL-encoded query parameter named deeplink.

**Parameter Details**

- Name: `deeplink`
- Required: Yes
- Case-sensitive: Yes
- Value: Must be a valid, URL-encoded HTTPS link.
- Domain Restriction: Must match the allowed origin domain (`DEEP_LINK_ORIGIN`).

**URL Format**

```
https://flink.example.com?deeplink=<url-encoded-original-deep-link>
```

Replace `flink.example.com` with your actual hosted Routing Site domain.

**Examples**

Basic link
- Original: `https://example.com/products`
- Forwarding: `https://flink.example.com?deeplink=https%3A%2F%2Fexample.com%2Fproducts`

With query parameters
- Original: `https://example.com/products?id=123&color=blue`
- Forwarding: `https://flink.example.com?deeplink=https%3A%2F%2Fexample.com%2Fproducts%3Fid%3D123%26color%3Dblue`

With special characters
- Original: `https://example.com/products/über-product`
- Forwarding: `https://flink.example.com?deeplink=https%3A%2F%2Fexample.com%2Fproducts%2F%C3%BCber-product`

### Deployment via Docker (AWS ECR)

> ℹ️ This section describes how to deploy the Enterprise (Self-hosted) version of the Routing Site using Docker and AWS ECR. If you are using the Managed Deployment, no action is needed here — hosting is handled for you.

```
# Step 1: Authenticate AWS ECR
export AWS_ACCESS_KEY_ID=(...)
export AWS_SECRET_ACCESS_KEY=(...)

aws ecr get-login-password --region eu-central-1 \
  | docker login --username AWS --password-stdin 897649280006.dkr.ecr.eu-central-1.amazonaws.com

# Step 2: Pull the Routing Site image
docker pull 897649280006.dkr.ecr.eu-central-1.amazonaws.com/mohemian-flink-deeplink-site:latest

# Step 3: Run the container with your environment configuration
docker run -p 3000:3000 --env-file .env.example \
  897649280006.dkr.ecr.eu-central-1.amazonaws.com/mohemian-flink-deeplink-site:latest
```

Required configuration can be supplied via environment variables:

```
# .env.example — FLINK.deeplink Routing Site Configuration

# Display name of your app
APP_NAME=Bagel Buddy

# Short description of your app
APP_DESCRIPTION=Order fresh, handcrafted bagels from the best local bagel shops for pickup or delivery.

# Direct URL to your app icon (must be HTTPS)
APP_ICON_URL=https://(...).jpg

# iOS App Store URL
IOS_STORE_URL=https://apps.apple.com/(...)

# Google Play Store URL
ANDROID_STORE_URL=https://play.google.com/(...)

# Unique app identifier (e.g. bundle ID or package name). Must match what is specified for the mobile SDKs.
DEEP_LINK_TARGET_APP_IDENTIFIER=com.example.app

# Allowed origin domain for incoming deep links
DEEP_LINK_ORIGIN=https://example.com

# The license key you received with your activation
FLINK_LICENSE="ey(...)"
```

Access to the private container image and registry token is provided on request.

## 🍎 iOS SDK

### Installation

#### CocoaPods

1. Add the following to your `Podfile`:

```ruby
source 'https://github.com/mohemian/flink-deeplink-sdks.git'
source 'https://cdn.cocoapods.org'

target 'YourApp' do
  use_frameworks!
  pod 'FlinkDeepLink', '2.0.0'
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
let flink = try! DeepLink(config: .init(
    retrievalType: .always,
    targetAppIdentifier: "com.your.app.identifier",
    licenseKey: "<the license key you received>"
))
```

The configuration options include:
- `retrievalType`: Specifies when to retrieve the deep link (`.always` to retrieve on each invocation, or `.deferred` to only retrieve once after installation)
- `targetAppIdentifier`: The deep link's target app identifier, as specified in your FLINK.deeplink Routing Site configuration (`DEEP_LINK_TARGET_APP_IDENTIFIER`).
- `licenseKey`: The license key you received with your activation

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
    let flink = try! DeepLink(config: .init(
        retrievalType: .deferred,
        targetAppIdentifier: "com.flinklink.demo",
        licenseKey: "<the license key you received>"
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

### Configure dependency

Add repository
```kotlin
maven { url = uri("https://raw.githubusercontent.com/mohemian/flink-deeplink-sdks/master") }
```

Add dependency
```kotlin
implementation("com.flinklink.deeplink:android-sdk:1.0.0-beta")
```

### Define config
```kotlin
private val config = DeepLinkConfig(
    retrievalPolicy = DeepLinkRetrievalPolicy.DEFERRED,
    targetAppIdentifier = "com.your.app.identifier",
    licenseKey = "<the license key you received>"
)
```

The configuration options include:
- `retrievalPolicy`: Specifies when to retrieve the deep link (`ALWAYS` to retrieve on each invocation, or `DEFERREF` to only retrieve once after installation)
- `targetAppIdentifier`: The deep link's target app identifier, as specified in your FLINK.deeplink Routing Site configuration (`DEEP_LINK_TARGET_APP_IDENTIFIER`).
- `licenseKey`: The license key you received with your activation

#### Retrieve deep link and handle result in launcher Activity
```kotlin
FlinkDeepLink.retrieveDeepLink(this, config)
    .onSuccess { /* handle success, might be null */ }
    .onFailure { /* handle failure */ }
```
⚠️ Note that this method should only be called when the application is in the foreground. Eg:
```kotlin
override fun onWindowFocusChanged(hasFocus: Boolean) {
    super.onWindowFocusChanged(hasFocus)
    if (hasFocus) {
        FlinkDeepLink.retrieveDeepLink(this, config)
        //...
    }
}
```

We recommend using the latest version of Kotlin 2.

## 📕 License

The FLINK.deeplink mobile SDKs are licensed under a proprietary license as specified in [LICENSE](https://github.com/mohemian/flink-deeplink-sdks/blob/main/LICENSE).