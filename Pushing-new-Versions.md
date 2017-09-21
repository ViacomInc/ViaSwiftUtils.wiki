Welcome to the ViaSwiftUtils wiki!

Things to check when pushing a new version:
 
Before:
1. set new version in podspec
2. `pod lib lint`
3. run `swift package describe` to make sure the Package-Description for the SwiftPM checks out
4. run tests locally

After merging:
1. tag commit with version set before
2. `pod trunk push` 