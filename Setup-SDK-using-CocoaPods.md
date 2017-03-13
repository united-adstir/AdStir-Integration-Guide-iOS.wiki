## Modify Podfile

### Prepare Podfile (If needed)

If you don't have Podfile in your project, then generate the file.
Open Terminal.app and change to project root directry, then type following.

```bash
$ pod init
```
### Add Configuration

Open Podfile with any editor and add AdStir SDK configuration.

```ruby
platform :ios, "6.0"
pod 'AdStir-Ads-SDK'
```
## Import SDKs

Install AdStir Ads

```bash
$ pod install
```

Update AdStir Ads

```bash
$ pod update
```

## Start Developing

Open `PROJECTNAME.xcworkspace` to start developing!!