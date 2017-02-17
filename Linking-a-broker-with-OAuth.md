# Launching OAuth
After [initializing](https://github.com/tradingticket/TradeItIosTicketSDK2/wiki/Usage) `TradeItSDK`, use the `linkedBrokerManager` instance to get the URL for the OAuth login popup. The `oAuthCallbackUrl` should be a deep link back into your app and will be used to pass the OAuthVerifier token back into the app. On success, launch the resulting URL in the system browser or a webview and the user will be presented with an OAuth login page.  
  
```swift
TradeItSDK.linkedBrokerManager.getOAuthLoginPopupUrl(
    withBroker: "dummy",
    oAuthCallbackUrl: "tradeItExampleApp://completeOAuth",
    onSuccess: { url in
        UIApplication.shared.openURL(NSURL(string:url) as! URL)
    }, onFailure: { errorResult in
        AlertManager().showError(errorResult,
                                 onViewController: self)
    }
)
```

# OAuth Completion
A successful OAuth login results in the browser redirecting to the provided callback with an appended query string including the `oAuthVerifier`. Example:

```
tradeItExampleApp://completeOAuth?oAuthVerifier=123-456-789-000
```

This should be set up to deep link back into your app. If you already have deep linking in your app, make sure to use a unique host/path for the Trade.it OAuth flow. Deep linking is handled in `AppDelegate`.  Parse out the `oAuthVerifier` from the callback URLand use it to complete linking by calling `completeOAuthBrokerLinking`. Example:
```swift
// In AppDelegate
func application(_ application: UIApplication,
                 open url: URL,
                 sourceApplication: String?,
                 annotation: Any) -> Bool {
    // Check for the intended url.scheme, url.host, and url.path before proceeding
    if let urlComponents = URLComponents(url: url, resolvingAgainstBaseURL: false),
        urlComponents.scheme == "tradeItExampleApp",
        urlComponents.host == "completeOAuth",
        urlComponents.path == "whatever/your/path/is",
        let queryItems = urlComponents.queryItems,
        let oAuthVerifier = queryItems.filter({ $0.name == "oAuthVerifier" }).first?.value {
            TradeItSDK.linkedBrokerManager.completeOAuthBrokerLinking(
                withOAuthVerifier: oAuthVerifier,
                onSuccess: { linkedBroker in 
                    // Handle success
                }, onFailure: { errorResult in
                    // Handle error
                }
            )
        }
    }
}
```