## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)
* [Examples](#examples)

## Module details

Provides an interface used to capture a selfie and compare it with a server-storaged image, making sure they are the same person.

## Required permissions 

In `info.plist` file add the permissions below:

``` swift
Privacy - Camera Usage Description
```

## Usage

To start the `FaceAuthenticatorController`, first you need to create a `FaceAuthenticatorConfiguration` object:

``` swift
let faceAuthenticatorConfiguration = FaceAuthenticatorBuilder(apiToken: "API_TOKEN")
    // see the table below
    .build()
```
|Parameter | Required |Description |
| --------- | -------- | ----------- |
| [mobile_token](https://github.com/combateafraude/iOS/wiki/Mobile-Token) | Yes | The token associated with your CAF account |
| `setCpf(cpf: String)` | Yes | Sets the user CPF to server get the registered user selfie to compare|
| `setHasSound(hasSound: Bool)` | No | Enables/disables the sound and sound icon|
| `setRequestTimeout(seconds: TimeInterval)` | No | Sets the server request timeout. The default is 15 seconds | 
| `setLayout(layout: FaceAuthenticatorLayout)`| No | Sets some layout options to customize the screen. [Example](#Customizing-layout) |
| `showStepLabel(show: Bool)`| No | Show/hides the step label |
| `showStatusLabel(show: Bool)`| No | Show/hides the status label |

After that, you can start the `FaceAuthenticatorController` by passing this object by parameter in the constructor:

``` swift
let faceAuthController = FaceAuthenticatorController(faceAuthenticatorConfiguration: faceAuthenticatorConfiguration)
faceAuthController.faceAuthenticatorDelegate = self
present(faceAuthController, animated: true, completion: nil)
```

To get the `FaceAuthenticatorResult` result, you must implement the delegate `FaceAuthenticatorControllerDelegate` on you Controller:

``` swift
class YouController: UIViewController, FaceAuthenticatorControllerDelegate{

    // MARK: Delegates Face Auht
    func faceAuthenticatorController(_ faceAuthenticatorController: FaceAuthenticatorController, didFinishWithResults results: FaceAuthenticatorResult) {
        //Called when the process was successfully executed
        //The result variable contains the data obtained
    }
    
    func faceAuthenticatorControllerDidCancel(_ faceAuthenticatorController: FaceAuthenticatorController) {
        //Called when the process was canceled by the user
    }
    
    func faceAuthenticatorController(_ faceAuthenticatorController: FaceAuthenticatorController, didFailWithError error: SDKFailure) {
        //Called when the process terminate with an error
        //The error variable contains info about error
    }

}

```

The `FaceAuthenticatorResult` class has the following fields:

| Field | Description |
| ----- | ----------- | 
| `authenticated: Bool` | A boolean that indicates if the user selfie is the same of server-storaged with the correspondent CPF |
| `signedResponse: String` | A signedResponse that allows you to discover if the server communication was intercepted or not. |

## Examples

#### Customizing layout

You can customize your layout creating an `FaceAuthenticatorLayout` and passing it to the builder.

```swift
let layout = FaceAuthenticatorLayout()

layout.changeMaskImages(
    greenMask: UIImage(named: "my_green_mask"),
    whiteMask: UIImage(named: "my_white_mask"),
    redMask: UIImage(named: "my_red_mask"))
        
layout.changeSoundImages(soundOn: UIImage(named: "my_sound_on_image"),
                         soundOff: UIImage(named: "my_sound_off_image"))

layout.closeImage = UIImage(named: "my_close_image")

let faceAuthenticatorConfiguration = FaceAuthenticatorBuilder(apiToken: "API_TOKEN")
    .setLayout(layout: layout)
    .build()

```

