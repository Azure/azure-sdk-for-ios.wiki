1. Code complete is typically the first Friday of the month. The next week is known as "Release Week".
2. Prior to release, ensure all relevant code is checked into master and all partner teams have published any binaries they want released.
3. Do a fresh `pod install` of the `AzureSDKSmokeTest` project and verify that it builds without any errors.
4. Tag the master branch with a release tag. This completes the Swift Package Manager release.
5. [Release on CocoaPods](https://github.com/Azure/azure-sdk-for-ios/wiki/Publishing-Cocoapods).
6. [Generated and publish the Jazzy documentation](https://github.com/Azure/azure-sdk-for-ios/wiki/Publishing-Jazzy-Docs-to-GitHub.io).
7. Draft PR to publish release notes in the AzureSDK repo.