## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)
* [Examples](#examples)

## Module details

Provides an interface used to make sure that the person in front of the device is a live person and not a photo or recording using artificial intelligence.

## Required permissions

In `info.plist` file add the permissions below:

``` swift
Privacy - Camera Usage Description
```

## Usage

To start the `PassiveFaceLivenessController`, first you need to create a `PassiveFaceLivenessConfiguration` object:

``` swift
let passiveFacelivenessConfiguration = PassiveFaceLivenessBuilder(apiToken: "API_TOKEN")
    // see the table below
    .build()
```
|Parameter | Required |Description |
| --------- | -------- | ----------- |
| [mobile_token](https://github.com/combateafraude/iOS/wiki/Mobile-Token) | Yes | The token associated with your CAF account |
| `setHasSound(hasSound: Bool)` | No | Enables/disables the sound and sound icon|
| `setRequestTimeout(seconds: TimeInterval)` | No | Sets the server request timeout. The default is 15 seconds | 
| `setLayout(layout: PassiveFaceLivenessLayout)`| NO | Sets some layout options to customize the screen. [Example](#Customizing-layout) |
| `showStepLabel(show: Bool)`| NO | Show/hides the step label |
| `showStatusLabel(show: Bool)`| NO | Show/hides the status label |
 
After that, you can start the `PassiveFaceLivenessController` by passing this object by parameter in the constructor:

``` swift
let passiveVC = PassiveFaceLivenessController(passiveFaceLivenessConfiguration: passiveFacelivenessConfiguration)
passiveVC.passiveFaceLivenessDelegate = self
present(passiveVC, animated: true, completion: nil)
```

To get the `PassiveFaceLivenessResult` result, you must implement the delegate `PassiveFaceLivenessControllerDelegate` on you Controller:

``` swift

class YouController: UIViewController, PassiveFaceLivenessControllerDelegate{

    // MARK: - Passive Faceliveness Delegates
    func passiveFaceLivenessController(_ passiveFacelivenessController: PassiveFaceLivenessController, didFinishWithResults results: PassiveFaceLivenessResult) {
        //Called when the process was successfully executed
        //The result variable contains the data obtained

    }
    
    func passiveFaceLivenessControllerDidCancel(_ passiveFacelivenessController: PassiveFaceLivenessController) {
        //Called when the process was canceled by the user
    }
    
    func passiveFaceLivenessController(_ passiveFacelivenessController: PassiveFaceLivenessController, didFailWithError error: PassiveFaceLiveness.SDKFailure) {
       //Called when the process terminate with an error
       //The error variable contains info about error

    }

}
```

The `PassiveFaceLivenessResult` class has the following fields:

| Field | Description |
| ----- | ----------- | 
| `image: UIImage` | The image of selfie. |
| `imageUrl: String` | The URL of selfie that are storaged in cloud. It only exists cause the SDK already upload the image, so, you don't need to upload it in your side if you don't want | 
| `missedAttemps: Int` | Value that counts each spoofing tried by user |
| `signedResponse: String` | A signedResponse that allows you to discover if the server communication was intercepted or not. |

## Examples

#### Customizing layout

You can customize your layout creating an `PassiveFaceLivenessLayout` and passing it to the builder.

```swift
let layout = PassiveFaceLivenessLayout()

layout.changeMaskImages(
    greenMask: UIImage(named: "my_green_mask"),
    whiteMask: UIImage(named: "my_white_mask"),
    redMask: UIImage(named: "my_red_mask"))
        
layout.changeSoundImages(soundOn: UIImage(named: "my_sound_on_image"),
                         soundOff: UIImage(named: "my_sound_off_image"))

layout.closeImage = UIImage(named: "my_close_image")

let passiveFacelivenessConfiguration = PassiveFaceLivenessBuilder(apiToken: "API_TOKEN")
    .setLayout(layout: layout)
    .build()

```

