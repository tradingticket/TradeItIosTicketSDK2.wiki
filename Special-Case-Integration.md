If you don't know what this page is then you are probably looking for [[Custom Integration]]

### Branch
`ak/yahoo_trade`

### Integration
First, configure the `TradeItSDK` (preferably as soon as possible, e.g. in `AppDelegate`)
```swift
class AppDelegate: UIResponder, UIApplicationDelegate {
    override init() {
        super.init() 
        TradeItSDK.configure(apiKey: "tradeit-test-api-key", environment: TradeItEmsTestEnv)
        ...
    }
    ...
```

The following code will launch the OAuth flow (use your deep link URL):
```swift
TradeItSDK.yahooLauncher.launchOAuth( 
    fromViewController: self, 
    withCallbackUrl: "tradeItExampleScheme://completeYahooOAuth")
```
When you receive the deep link, complete the OAuth flow by passing the callback URL and the top most view controller to the launcher. Like this:
```swift
// In AppDelegate
func application(_ application: UIApplication,
                 open url: URL,
                 sourceApplication: String?,
                 annotation: Any) -> Bool {
    // Get the top view controller to pass to the launcher
    TradeItSDK.yahooLauncher.handleOAuthCallback(
        onTopmostViewController: topViewController,
        oAuthCallbackUrl: url,
        onOAuthCompletionSuccessHandler: { presentedViewController, oAuthCallbackUrl, linkedBroker in
            // Dismiss the presented OAuth completion view controller
            presentedViewController.dismiss(
                animated: true,
                completion: {
                    // do whatever you want here like sending the user to the portfolio
                }
            )
        }
    )
}
```

And once a broker has been linked, the trading flow can be launched like this:
```swift
let order = TradeItOrder()
// Since you will be launching from a QSP screen with buy/sell buttons you can pre-populate symbol/action
order.symbol = "YHOO"
order.action = .buy
TradeItSDK.yahooLauncher.launchTrading(fromViewController: self, withOrder: order)
```