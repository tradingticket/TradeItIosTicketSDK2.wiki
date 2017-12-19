### Cocoapods (preferred)
Follow the [Cocoapods: Getting started guide](https://guides.cocoapods.org/using/getting-started.html) and [Cocoapods: Using Cocoapods guide](https://guides.cocoapods.org/using/using-cocoapods.html) if you've never used Cocoapods before.

Add the TradeIt spec repo as a source and the Ticket SDK pod as a dependency of the project target:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/tradingticket/SpecRepo'

target 'YourProjectTargetName' do
  use_frameworks!
  pod 'TradeItIosTicketSDK2', '~> 1.1.39' # For Swift 3
  pod 'TradeItIosTicketSDK2', '~> 2.0.3' # For Swift 4
end

post_install do |installer|
        installer.pods_project.targets.each do |target|
            if ['TradeItIosTicketSDK2'].include? target.name
                target.build_configurations.each do |config|
                    config.build_settings['SWIFT_VERSION'] = '3.2' # For Swift 3
                    config.build_settings['SWIFT_VERSION'] = '4.0' # For Swift 4
                end
            end
        end
end
```
Then in your shell:
```
pod repo update
pod install
```

### Carthage
To integrate the Trade.it SDK into your Xcode project using [Carthage](https://github.com/Carthage/Carthage), specify it in your Cartfile:
```
github "tradingticket/TradeItIosTicketSDK2" ~> 1.1.39
```