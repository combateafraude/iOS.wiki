## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)
* [Examples](#examples)

## Module details

Provides an interface used to make sure that the person in front of the device is a live person and not a photo or recording using facial movements.

## Required permissions

In `info.plist` file add the permissions below:

``` swift
Privacy - Camera Usage Description
```

## Usage

To start the `ActiveFaceLivenessController`, first you need to create a `ActiveFaceLivenessConfiguration` object:

``` swift
let activeFaceLivenessConfiguration = ActiveFaceLivenessBuilder(apiToken: "API_TOKEN")
    // see the table below   
    .build()
```

|Parameter | Required |Description |
| --------- | -------- | ----------- |
| [mobile_token](https://github.com/combateafraude/iOS/wiki/Mobile-Token) | Yes | The token associated with your CAF account |
| `setNumberOfSteps(numberOfSteps: Int)` | No | Sets the number of steps that your user must do to capture his/her selfie|
| `setActionTimeOut(seconds: Int)` | No | Sets the time to restart the actions flow for each movement|
| `setHasSound(hasSound: Bool)` | No | Enables/disables the sound and sound icon|
| `setRequestTimeout(seconds: TimeInterval)` | No | Sets the server request timeout. The default is 15 seconds | 
| `setLayout(layout: ActiveFaceLivenessLayout)`| NO | Sets some layout options to customize the screen. [Example](#Customizing-layout) |
| `showStepLabel(show: Bool)`| NO | Show/hides the step label |
| `showStatusLabel(show: Bool)`| NO | Show/hides the status label |

After that, you can start the `ActiveFaceLivenessController` by passing this object by parameter in the constructor:

``` swift
let scannerVC = ActiveFaceLivenessController(activeFaceLivenessConfiguration: activeFaceLivenessConfiguration)
scannerVC.activeFaceLivenessDelegate = self
present(scannerVC, animated: true, completion: nil)
```

To get the `ActiveFaceLivenessResult` result, you must implement the delegate `ActiveFaceLivenessControllerDelegate` on you Controller:

``` swift

class YouController: UIViewController, ActiveFaceLivenessControllerDelegate{

    // MARK: - ActiveFaceLiveness Delegates
    func activeFaceLivenessController(_ scanner: ActiveFaceLivenessController, didFinishWithResults results: ActiveFaceLivenessResult) {
        //called when results ok
    }
    
    func activeFaceLivenessControllerDidCancel(_ scanner: ActiveFaceLivenessController) {
        //called when canceled
    }
    
    func activeFaceLivenessController(_ scanner: ActiveFaceLivenessController, didFailWithError error: ActiveFaceLiveness.SDKFailure) {
        //called on error
    }

}
```

The `ActiveFaceLivenessResult` class has the following fields:

| Field | Description |
| ----- | ----------- | 
| `image: UIImage` | The image of selfie. |
| `missedAttemps: Int` | Value that counts each spoofing tried by user |

## Examples

#### Customizing layout

You can customize your layout creating an `PassiveFaceLivenessLayout` and passing it to the builder.

```swift
let layout = ActiveFaceLivenessLayout()

layout.changeMaskImages(
    greenMask: UIImage(named: "my_green_mask"),
    whiteMask: UIImage(named: "my_white_mask"),
    redMask: UIImage(named: "my_red_mask"))
        
layout.changeSoundImages(soundOn: UIImage(named: "my_sound_on_image"),
                         soundOff: UIImage(named: "my_sound_off_image"))

layout.closeImage = UIImage(named: "my_close_image")

let activeFaceLivenessConfiguration = ActiveFaceLivenessBuilder(apiToken: "API_TOKEN")
    .setLayout(layout: layout)
    .build()

```


