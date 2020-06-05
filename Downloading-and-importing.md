## Summary

* [Prerequisites](#prerequisites)
* [Project Configuration](#project-configuration)
* [Importing the SDKs](#importing-the-sdks)

## Prerequisites

| Deployment Info |  iOS Version |
|-----------------|--------------|
| `Target`        | iOS 12.0 +   |

* Internet connection
* A valid [combateafraude](https://combateafraude.com) Mobile token. To get one, please mail to [Frederico Gassen](mailto:frederico.gassen@combateafraude.com)

## Project configuration

* In your target app change the configuration `Enable Bitcode` to `No`

### Importing the SDKs

We use pod to install the frameworks. To use it, you must execute the following command in your project's folder to create the structure:

``` Bash
pod init
```

The next step is install the wanted frameworks. For this, you need to add the Combate à Fraude source to the Podfile in your project's folder:

``` Ruby
source 'https://github.com/combateafraude/iOS.git'
source 'https://cdn.cocoapods.org/' # Only for DocumentDetector framework
```

After that, just add the wanted frameworks: 

``` Ruby
pod '<framework_name>', '~> <version>'
```

Example:

``` Ruby
source 'https://github.com/combateafraude/Mobile.git'

target 'TestApp' do
  use_frameworks!
  pod '<Framework Name>', '~> <version>'
end
```

After adding the pods, execute this to install the dependencies:

``` Bash
pod install
```