If you don't know what this page is then you are probably looking for [[Deep-Integration]]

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
When you receive the deep link, complete the OAuth flow like this:
```swift
TradeItSDK.linkedBrokerManager.completeOAuth(
    withOAuthVerifier: oAuthVerifier,
    onSuccess: { linkedBroker in
        TradeItSDK.yahooLauncher.launchOAuthConfirmationScreen( 
            fromViewController: self,
            withLinkedBroker: linkedBroker)
    }, onFailure: { errorResult in
        // Do something with the error. The SDK has code for generating UIAlertController instances from errors if you want to use our alerts. Lemme know and I can show you.
    }
)
```
And once a broker has been linked, the trading flow can be launched like this:
```swift
let order = TradeItOrder()
// Since you will be launching from a QSP screen with buy/sell buttons you can prepopulate symbol/action
order.symbol = "YHOO"
order.action = .buy
TradeItSDK.yahooLauncher.launchTrading(fromViewController: self, withOrder: order)
```