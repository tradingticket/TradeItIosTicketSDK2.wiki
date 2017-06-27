## TradeIt eToro iOS SDK integration
The country code should match ISO3166 alpha-2: http://dev.maxmind.com/geoip/legacy/codes/iso3166/
```swift
// Set theme
TradeItSDK.theme = TradeItTheme.bb()

// Disable portfolio button on the confirmation screen
TradeItSDK.isPortfolioEnabled = false 

// Set the user country code
TradeItSDK.userCountryCode = "GB"

// Launch FX ticket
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
        // Load logo
    }
}

TradeItSDK.brokerLogoService = YourBrokerLogoService()
```
