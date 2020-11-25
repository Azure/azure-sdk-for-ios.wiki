1. Run `pod install` to ensure the Pods project is up to date.
2. Ensure you are at the root directory of the repo.
3. Ensure that all podspecs (`*.podspec.json`) are updated with the current SDK version.
4. Ensure that you have an active CocoaPods trunk session with `pod trunk me`. If you do not, you need to register a new session with the following command: `pod trunk register <cocoapods email address> 'Microsoft Corporation' --description='<description of session e.g. brsiegel macbook>'`
5. Publish the podspecs in dependency order. This means that you must publish `AzureCore` first, then any specs that only depend on `AzureCore`, then any specs that depend on those specs, and so on. Each set of podspecs takes some time after you publish for them to become visible in the trunk repo index.
    1. Publish the spec(s) with `pod trunk push <podspec>`.
    2. Wait for the published spec(s) to become available in the trunk repo (~20 minutes).
    3. Run `pod repo update` to update the repo, then `pod search <pod name>` to see if the repo has been updated with the new pod version. Repeat ii & iii until the spec(s) are visible.
    4. Repeat these steps for the next set of podspecs in the dependency order.