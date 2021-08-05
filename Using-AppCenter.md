# Using AppCenter 

The process currently requires the ownership of the repo. If you do not own the repo, use a fork.

## Requirements to Build on AppCenter
AppCenter uses `xcodebuild` to building Swift/Objective-C. `xcodebuild` does not resolve implicit dependencies the way Xcode does. The build will not succeed unless the project and the local dependencies are in the same workspace container. The container itself should be a workspace.

Once your app's target and its local dependencies are within the same workspace container you can follow the instructions on AppCenter for building Swift/Objective-C

## Changing The Containers
You can change a target's container within Xcode by going to Product > Scheme > Manage Scheme.
Inside the window you will see all your workspace targets and their containers.
