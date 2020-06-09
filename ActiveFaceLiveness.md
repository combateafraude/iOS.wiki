## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)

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
    .setNumberOfSteps(numberOfSteps: 4) //deafult is 3    
    .setActionTimeOut(seconds: 10) //default is 10
    .setRequestTimeout(seconds: 15) //default is 15  
    .setHasSound(hasSound: false)  //default is true    
    .build()
```

You need to get an API token to instantiate the Builder class. The setNumberOfSteps() method indicates how many steps do you want to your client do, the setActionTimeout() method indicates the timeout your client has to act each step and the setRequestTimeout() method indicates what timeout do you need for the CAF's server call.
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

The `ActiveFaceLivenessResult` object has two parameters: `UIImage image` and the `Float missedAttemps` count.

``` swift
public class ActiveFaceLivenessResult: NSObject{
    public var image: UIImage!
    public var missedAttemps: Int!        
}
```