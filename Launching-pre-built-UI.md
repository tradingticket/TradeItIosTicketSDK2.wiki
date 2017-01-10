If the user has no previously linked brokers, launching any of the pre-built screens will result in the user first being prompted to link a broker.

### Launch Portfolio
By default the first valid account is preselected.
```swift
TradeItSDK.launcher.launchPortfolio(fromViewController: self)
```
### Launch Portfolio with a specific account pre-selected
```swift
let linkedBroker = TradeItSDK.linkedBrokerManager.linkedBrokers.first
let account = linkedBroker.accounts.first

TradeItSDK.launcher.launchPortfolio(fromViewController: self, forLinkedBrokerAccount: account)
```
### Launch Trading
```swift
TradeItSDK.launcher.launchTrading(fromViewController: self)
```
### Launch Trading with a pre-configured order
If a `TradeItOrder` is passed when launching trading, the trading ticket screen inputs will be prepopulated from the provided order.
```swift
let order = TradeItOrder()
order.symbol = "SYMB"
order.quantity = 100
order.action = .buyToCover
order.expiration = .goodForDay
TradeItSDK.launcher.launchTrading(fromViewController: self, withOrder: order)
```
### Launch Account Management
```swift
TradeItSDK.launcher.launchAccountManagement(fromViewController: self)
```
### Launch Account Linking
```swift
TradeItSDK.launcher.launchBrokerLinking(fromViewController: self, onLinked: { linkedBroker in
    print("Newly linked broker: \(linkedBroker)")
}, onFlowAborted: {
    print("User aborted linking")
})
```

### Themes
The SDK supports color themes that lets you have some basic style control over the TradeIt screens so that the user doesn't have a jarring experience switching between your app screens and the TradeIt screens.

The SDK includes a light and dark theme which you can further modify as needed.

```swift
// Set light theme
TradeItSDK.theme = TradeItTheme.light()

// Set dark theme
TradeItSDK.theme = TradeItTheme.dark()
```

Customising a `TradeItTheme` object will let you better integrate it with your existing design.

```swift
theme.textColor // standard text color
theme.warningTextColor // warning text color

theme.backgroundColor // background color used on most screens including trading and linking screens
theme.alternativeBackgroundColor // background color used on the portfolio screen

theme.tableHeaderBackgroundColor // table header background color
theme.tableHeaderTextColor = // table header text color

theme.interactivePrimaryColor // standard background color for buttons and other interactive items
theme.interactiveSecondaryColor // standard text color for buttons and other interactive items

theme.warningPrimaryColor // warning background color for buttons and other interactive items
theme.warningSecondaryColor // warning text color for buttons and other interactive items 

theme.inputFrameColor // color used to frame input elements like UITextField
```