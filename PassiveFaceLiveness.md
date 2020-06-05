## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)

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
    .build()
```

You need to get an API token to instantiate the Builder class. 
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

The `PassiveFaceLivenessResult` object has three parameters: UIImage image, String imageUrl and the missedAttemps counter.

``` swift
public class PassiveFaceLivenessResult: NSObject{
    public var image: UIImage!
    public var imageUrl: String!
    public var missedAttemps: Int!    
}
```