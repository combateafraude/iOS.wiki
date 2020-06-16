## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)

## Module details

Provide an interface used to capture predefined documents with quality and assurance that facilitates the process of Optical Character Recognition (OCR).

## Required permissions

In `info.plist` file add the permissions below:

``` swift
Privacy - Camera Usage Description
```

## Usage

To start the `DocumentDetectorController`, first you need to create a `DocumentDetectorConfiguration` object:

``` swift
let documentDetectorConfiguration = DocumentDetectorBuilder(apiToken: "API_TOKEN")
    // see the table below
    .build()
```

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| [mobile_token](https://github.com/combateafraude/iOS/wiki/Mobile-Token) | Yes | The token associated with your CAF account |
| setDocumentDetectorFlow(flow :[DocumentDetectorStep]) | Yes | Sets the array of documents to capture. Can be DocumentDetectorBuilder.CNH_FLOW, DocumentDetectorBuilder.RG_FLOW or any custom flow |
| showPopup(show: Bool) | No | Shows/hides the document popup that helps the client |
| setHasSound(hasSound: Bool) | No | Enables/disables the sound and sound icon|



You need to get an API token to instantiate the Builder class and need to call setDocumentType(). The setRequestTimeout() method indicates what timeout do you need for the CAF's server call. The setHasSound method indicate if DocumentDetectorController has sound enabled. After that, you can start the `DocumentDetectorController` by passing this object by parameter in the constructor:

``` swift
let scannerVC = DocumentDetectorController(documentDetectorConfiguration: documentDetectorConfiguration)
scannerVC.documentDetectorDelegate = self
present(scannerVC, animated: true, completion: nil)
```

To get the DocumentDetector result, you must implement the delegate `DocumentDetectorControllerDelegate` on you Controller:

``` swift
class YouController: UIViewController, DocumentDetectorControllerDelegate{

    // MARK: - Document Detection Delegates
    
    func documentDetectionController(_ scanner: DocumentDetectorController, didFinishWithResults results: DocumentDetectorResult) {
        //Called when the process was successfully executed
        //The result variable contains the data obtained
    }
    
    func documentDetectionControllerDidCancel(_ scanner: DocumentDetectorController) {
        //Called when the process was canceled by the user
    }
    
    func documentDetectionController(_ scanner: DocumentDetectorController, didFailWithError error:  DocumentDetector.SDKFailure) {
        //Called when the process terminate with an error
        //The error variable contains info about error
    }

}

```

The `DocumentDetectorResult` class,  has a Capture for documentFront and other for documentBack, where each Capture has the `UIImage` of the document and the float confidence value of the detected image. For example, if you start a DocumentDetectorController with the CNH DocumentDetectorType, the DocumentDetectorResult object will contains the the front CNH image and the confidence for that capture and the back CNH image and confidence for that capture.

``` swift
public class DocumentDetectorResult: NSObject {
    public var documentDetectorType: DocumentDetectorType!;
    public var captureFront: Capture!;
    public var captureBack: Capture!;
}
```

``` swift
public class Capture: NSObject{
    public var image = UIImage()
    public var confidence = Float()
}

```