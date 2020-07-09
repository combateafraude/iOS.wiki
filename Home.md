Welcome to the Combate a Fraude's iOS SDKs wiki! Start the integration [here](./Downloading-and-importing)!

- [First steps](./Downloading-and-importing)
- [How to generate the mobile token?](./Mobile-Token)
- [Are the SDKs secure?](./SDK-Security)

## Latest SDK versions

|           SDK           |                        Framework                        |
| ----------------------- | ------------------------------------------------------- |
| [DocumentDetector](./DocumentDetector) | `pod 'DocumentDetector', '~> 1.2.0'` |
| [PassiveFaceLiveness](./PassiveFaceLiveness) | `pod 'PassiveFaceLiveness', '~> 1.2.0'` |
| [ActiveFaceLiveness](./ActiveFaceLiveness) | `pod 'ActiveFaceLiveness', '~> 1.1.0'` |
| [FaceAuthenticator](./FaceAuthenticator) | `pod 'FaceAuthenticator', '~> 1.2.0'` |
| [DeviceAuthenticator](./DeviceAuthenticator)     |                         soon                         |

## Release notes

### Update - July 7, 2020
- **Release**: FaceAuthenticator **1.2.0**
  - **Added**: a String signedResponse in FaceAuthenticatorResult to know if the server request was modified by third
- **Release**: DocumentDetector **1.2.0**
  - **Added** a DocumentDetectorBuilder parameter .uploadImages(upload :Bool, imageQuality :CGFloat), desired if you want to upload the images inside the SDK and return its URLs in DocumentDetectorResult

### Update - July 2, 2020
- **Release**: PassiveFaceLiveness **1.2.0**
  - **Added**: a String signedResponse in PassiveFaceLivenessResult to know if the server request was modified by third

### Update - June 30, 2020
- **Release**: ActiveFaceLiveness **1.1.0**
  - **Added**: parameter .setLayout() in ActiveFaceLivenessBuilder, you can now customize some layout options.
  - **Added**: parameter .showStatusLabel() in ActiveFaceLivenessBuilder
  - **Added**: parameter .showStepLabel() in ActiveFaceLivenessBuilder

### Update - June 25, 2020
- **Release**: FaceAuthenticator **1.1.0**
  - **Added**: parameter .setLayout() in FaceAuthenticatorBuilder, you can now customize some layout options.
  - **Added**: parameter .showStatusLabel() in FaceAuthenticatorBuilder
  - **Added**: parameter .showStepLabel() in FaceAuthenticatorBuilder
- **Release**: PassiveFaceLiveness **1.1.0**
  - **Added**: parameter .setLayout() in PassiveFaceLivenessBuilder, you can now customize some layout options.
  - **Added**: parameter .showStatusLabel() in PassiveFaceLivenessBuilder
  - **Added**: parameter .showStepLabel() in PassiveFaceLivenessBuilder

### Update - June 23, 2020
- **Release**: DocumentDetector **1.1.0**
  - **Added** a type field in DocumentDetectorResult that says what type of document was scanned (rg, rg_new or cnh)
  - **Added** a field in Capture that says what type of document was scanned (e.g. rg_back, rg_new_back)
- **Release**: release the DocumentDetector **1.0.3** version
  - Bug correction

### Update - June 18, 2020

- **Release**: DocumentDetector **1.0.2**
  - **Added**: parameter .setLayout() in DocumentDetectorBuilder, you can now customize some layout options of the document detection screen.
  - **Added**: parameter .showStatusLabel() in DocumentDetectorBuilder
  - **Added**: parameter .showStepLabel() in DocumentDetectorBuilder

### Update - June 16, 2020

- **Release**: DocumentDetector **1.0.1**
  - **Improved**: DocumentDetector recognition speed by 350% reduced size of sdk.
  - **Changed**: constructor of DocumentDetector. Now you can start it with your own flow!
  - **Removed**: the .setConfidence() parameter in DocumentDetectorBuilder. There is no reason to allow the user to edit it.
  - **Added**: support to other documents in DocumentDetector, like Registro Nacional de Estrangeiros (RNE), Carteira de Identidade de Advogado (OAB) and Identidade Militar.
  - **Added**: parameter .showPopup() in DocumentDetectorBuilder.

### Update - June 09, 2020

- **Changed**: the source of the podspecs from `source 'https://github.com/combateafraude/Mobile.git'` to `source 'https://github.com/combateafraude/iOS.git'`
- **Fix**: Fixed bug that caused .ipa generation to fail in all versions 1.0.0 of the frameworks
- **Release**: ActiveFaceLiveness version 1.0.1 released
  - Improvements in detecting face movements

### Update - May 25,2020

- **Release**: released the stable 1.0.0 versions of all frameworks