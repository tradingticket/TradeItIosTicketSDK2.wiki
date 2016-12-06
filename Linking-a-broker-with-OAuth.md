# Launching OAuth
After [initializing](https://github.com/tradingticket/TradeItIosTicketSDK2/wiki/Usage#initializing-the-tradeitlauncher) `TradeItLauncher`, use the `linkedBrokerManager` instance to get the URL for the OAUth login popup.  On success, launch the resulting URL in the system browser or a webview and the user will be presented with an OAuth login page.  The `deepLinkCallback` (see [below](https://github.com/tradingticket/TradeItIosTicketSDK2/wiki/_new#deep-linking)) will be used to pass the OAuthVerifier token back into the app.
```swift
TradeItLauncher.linkedBrokerManager.getOAuthLoginPopupUrl(
    withBroker: "dummy",
    deepLinkCallback: "tradeItExampleApp://completeOAuth",
    onSuccess: { url in
        UIApplication.shared.openURL(NSURL(string:url) as! URL)
    }, onFailure: { errorResult in
        AlertManager().showError(errorResult,
                                 onViewController: self)
    }
)
```
# Deep Linking
A successful OAuth login results in the browser redirecting to the provided callback with an appended query string:
```
tradeItExampleApp://completeOAuth?oAuthVerifier=123-456-789-000
```
This should be set up to deep link back into your app.  The `oAuthVerifier` can be parsed out and used to complete linking.  If you already have deep linking in your app, make sure to use a different host/path:
```
func application(_ application: UIApplication,
                 open url: URL,
                 sourceApplication: String?,
                 annotation: Any) -> Bool {
    guard url.scheme == "YOUR SCHEME",
        url.host == "YOUR URL HOST",
        let urlComponents = URLComponents(url: url, resolvingAgainstBaseURL: false),
        let queryItems = urlComponents.queryItems,
        let oAuthVerifier = queryItems.filter({ $0.name == "oAuthVerifier" }).first?.value
    else {
        print("=====> ERROR: Received unvalid deep link URL: \(url)")
        return false
    }

    TradeItLauncher.linkedBrokerManager.completeOAuthBrokerLinking(
        withOAuthVerifier: oAuthVerifier,
        onSuccess: { linkedBroker in
            print("=====> OAuth broker linking successful for \(linkedBroker.brokerName)!")

            if var topViewController = UIApplication.shared.keyWindow?.rootViewController {
                while let presentedViewController = topViewController.presentedViewController {
                    topViewController = presentedViewController
                }

                if let exampleViewController = topViewController as? ExampleViewController {
                    exampleViewController.oAuthFlowCompleted(withLinkedBroker: linkedBroker)
                }
            }
        }, onFailure: { errorResult in
            print("=====> ERROR: OAuth broker linking failed! \(errorResult.errorCode()): \(errorResult.shortMessage): \(errorResult.longMessages?.first)")
        }
    )

    return true
}
```