## TradeIt eToro iOS SDK integration
### Bump SDK version

Update the SDK in your Podfile to `~> 1.1.8`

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
