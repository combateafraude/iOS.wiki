## Summary

* [Module details](#module-details)
* [Required permissions](#required-permissions)
* [Usage](#usage)
* [Examples](#examples)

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

|Parameter | Required |Description |
| --------- | -------- | ----------- |
| [mobile_token](https://github.com/combateafraude/iOS/wiki/Mobile-Token) | Yes | The token associated with your CAF account |
| `setDocumentDetectorFlow(flow :[DocumentDetectorStep])` | Yes | Sets the array of documents to capture. Can be DocumentDetectorBuilder.CNH_FLOW, DocumentDetectorBuilder.RG_FLOW or any custom flow |
| `showPopup(show: Bool)` | No | Shows/hides the document popup that helps the client |
| `setHasSound(hasSound: Bool)` | No | Enables/disables the sound and sound icon|
| `setRequestTimeout(seconds: TimeInterval)` | No | Sets the server request timeout. The default is 15 seconds | 
| `setLayout(layout: DocumentDetectorLayout)`| NO | Sets some layout options to customize the screen. [Example](#Customizing-layout) |
| `showStepLabel(show: Bool)`| NO | Show/hides the step label |
| `showStatusLabel(show: Bool)`| NO | Show/hides the status label |
| `uploadImages(upload :Bool, imageQuality :CGFloat)`| NO | Enable the uploads of the document images, returning its URLs in DocumentDetectorResult.Capture.ImageUrl |

The `DocumentDetectorStep` constructor has the following structure:

``` swift 
public init(document: Document, stepLabel: String?, illustration: UIImage?, audio: URL?, notFoundMessage: String?){
}
```

| Parameter | Required | Description | Default | 
| --------- | -------- | ----------- | ------- |
| `document:Document`       | Yes | Sets which document will be scanned in the correspondent step | |
| `stepLabel:String?`       | No  | Sets the String label that will be shown in the bottom of screen |"Documento"|
| `illustration:UIImage?`   | No  | Sets the illustration that will be shown in the popup | An CPF illustration |
| `audio:URL?`              | No | Sets the audio that will be played in the start of step. [Example](#Example-of-how-to-get-the-audio-URL) | An audio that says "Documento"|
| `notFoundMessage:String?` | No | Sets the String label that will be shown when the user aim the camera to anything except any document | "Documento não encontrado" | 

After that, you can start the `DocumentDetectorController` by passing this object by parameter in the constructor:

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
        // Called when the user cancel
    }

   func documentDetectionController(_ scanner: DocumentDetectorController, didFailWithError error: SDKFailure) {
        //Called when the process terminate with an error
        //The error variable contains info about error
   }

}

```

The `DocumentDetectorResult` class has the following fields:

| Field | Description |
| ----- | ----------- | 
| `captures:[Capture]` | The array of document captures. It will be the same length of flow passed by parameter |
| `type: String` | The read documentType (`rg`, `rg_new`, `cnh`) in case of common flow. This field is filled considering the label of the first document read. If you set a custom flow like DocumentDetectorBuilder.CNH_FLOW, DocumentDetectorBuilder.RG_FLOW, the type will be 'cnh', referent of the first document read. | 

The `Capture` class has the following fields:

| Field | Description |
| ----- | ----------- | 
| `image: UIImage` | The image of document |
| `missedAttemps:Int` | Value that counts each wrong document aimed by user |
| `scannedLabel :String` | The scanned label of the document. Will be one of these: `["cnh_back", "cnh_front", "cnh_full", "generic", "rg_back", "rg_front", "rg_full"", "rg_new_back", "rg_new_front", "rg_new_full"]`|
| `imageUrl :String` | The URL of document uploaded to CAF server. Will be null if you don't set .uploadImages parameter or if the user lost connection while uploading in SDK |

## Examples

#### Customizing layout

You can customize your layout creating an `DocumentDetectorLayout` and passing it to the builder.

```swift
let layout = DocumentDetectorLayout()

layout.changeMaskImages(
    greenMask: UIImage(named: "my_green_mask"),
    whiteMask: UIImage(named: "my_white_mask"),
    redMask: UIImage(named: "my_red_mask"))
        
layout.changeSoundImages(soundOn: UIImage(named: "my_sound_on_image"),
                         soundOff: UIImage(named: "my_sound_off_image"))

layout.closeImage = UIImage(named: "my_close_image")

let documentDetectorConfiguration = DocumentDetectorBuilder(apiToken: "API_TOKEN")
    .setDocumentDetectorFlow(flow: DocumentDetectorBuilder.RG_FLOW)
    .setLayout(layout: layout)
    .build()

```

#### Example of how to get the audio URL

``` swift
let bundle = Bundle.init(for: type(of: self))
let audioURL = URL(fileURLWithPath: bundle.path(forResource: "my_audio_file", ofType: "mp3")!)
```
