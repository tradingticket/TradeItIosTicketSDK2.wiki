## TradeIt eToro iOS SDK integration
### Bump SDK version

Update the SDK in your Podfile to `~> 1.1.9`

### Configuring the theme
```swift
TradeItSDK.theme = TradeItTheme.bb()
```

### Disable portfolio
Remove button on the trade confirmation screen
```swift
TradeItSDK.isPortfolioEnabled = false 
```

### Configuring user's region
The country code should match ISO3166 alpha-2: http://dev.maxmind.com/geoip/legacy/codes/iso3166/
```swift
TradeItSDK.userCountryCode = "GB"
```

### Launch FX ticket
```swift
let order = TradeItFxOrder()
order.symbol = "USD/AUD"
TradeItSDK.launcher.launchFxTrading(fromViewController: self, withOrder: order)
```

### Configure Welcome screen headline text
```swift
TradeItSDK.welcomeScreenHeadlineText = "Put your headline text here"
```

### Adding broker logos
To inject broker logos in to the Welcome and Broker Selection screen you can implement the `BrokerLogoService`.
```swift
class YourBrokerLogoService: BrokerLogoService {
    func getLogo(forBroker broker: String) -> UIImage? {
        // Load logo into an instance of UIImage...
        return logoImage
    }
}

TradeItSDK.brokerLogoService = YourBrokerLogoService()
```

### Adding tracking to TradeIt screens
We are using Google Analytics to track impressions on SDK screens. Rather than adding a dependency on the Google Analytics SDK, instead we're just going to use the Javascript version in a `UIWebView`.
```swift
@objc public class BloombergTrackingService: NSObject, AdService {
    static let GA_ID = "UA-53437641-1"

    public func populate(adContainer: UIView, rootViewController: UIViewController, pageType: TradeItAdPageType, position: TradeItAdPosition) {
        guard let url = URL(string: "https://www.tradingticket.com/widget/bloomberg/sdkTracker.html?pageType=\(TradeItAdPageType.labelFor(pageType))") else { return }
        let webView = UIWebView()
        let request = URLRequest(url: url)
        webView.loadRequest(request)
        adContainer.addSubview(webView)
        guard let constraint = (adContainer.constraints.filter { $0.firstAttribute == .height }.first) else { return }
        constraint.constant = 0
    }
}

# Configure SDK to use the new service
TradeItSDK.adService = BloombergTrackingService()
```

### Adding tracking to Bloomberg screens that have a TradeIt button
For quote pages that display a TradeIt button to launch in to trading you can add a hidden `UIWebView` pointing at:
https://www.tradingticket.com/widget/bloomberg/sdkTracker.html?pageType=quote/SYMBOL

Substitute in the symbol that the user is looking at to the string.