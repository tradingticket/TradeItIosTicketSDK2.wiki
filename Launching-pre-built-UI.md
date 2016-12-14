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