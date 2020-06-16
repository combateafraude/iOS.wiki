Welcome to the Combate a Fraude's iOS SDKs wiki! Start the integration [here](./Downloading-and-importing)!

|           SDK           |                        Framework                        |
| ----------------------- | ------------------------------------------------------- |
| DocumentDetector        | `pod 'DocumentDetector', '~> 1.0.0'` |
| PassiveFaceLiveness     | `pod 'PassiveFaceLiveness', '~> 1.0.0'` |
| ActiveFaceLiveness      | `pod 'ActiveFaceLiveness', '~> 1.0.1'` |
| FaceAuthenticator       | `pod 'FaceAuthenticator', '~> 1.0.0'` |
| DeviceAuthenticator     |                         soon                         |

## Release notes

### Update - June 16,2020

- **Release**: release the DocumentDetector **1.0.1** version
  - **Improved**: DocumentDetector recognition speed by 350% reduced size of sdk.
  - **Changed**: constructor of DocumentDetector. Now you can start it with your own flow!
  - **Removed**: the .setConfidence() parameter in DocumentDetectorBuilder. There is no reason to allow the user to edit it.
  - **Added**: support to other documents in DocumentDetector, like Registro Nacional de Estrangeiros (RNE), Carteira de Identidade de Advogado (OAB) and Identidade Militar.
  - **Added**: parameter .showPopup() in DocumentDetectorBuilder.

### Update - June 09,2020

- **Changed**: the source of the podspecs from `source 'https://github.com/combateafraude/Mobile.git'` to `source 'https://github.com/combateafraude/iOS.git'`
- **Fix**: Fixed bug that caused .ipa generation to fail in all versions 1.0.0 of the frameworks
- **Release**: ActiveFaceLiveness version 1.0.1 released
  - Improvements in detecting face movements

### Update - May 25,2020

- **Release**: released the stable 1.0.0 versions of all frameworks