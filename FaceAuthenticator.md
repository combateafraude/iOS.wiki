## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)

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
    .setCpf(cpf: "00000000000")
    .setRequestTimeout(seconds: 15)
    .build()
```

You need to get an API token to instantiate the Builder class and need to call setCpf(). The setRequestTimeout() method indicates what timeout do you need for the CAF's server call.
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

The `FaceAuthenticatorResult` object has only one boolean that indicates if the authentication was a success or not. In other words, if the face registered in the CPF passed in the `FaceAuthenticator` constructor is the same of the read in the `CFFaceAuthController`, the boolean will be true. Otherwise, false.

``` swift
public class FaceAuthenticatorResult: NSObject{    
    public var authenticated: Bool!    
}
```