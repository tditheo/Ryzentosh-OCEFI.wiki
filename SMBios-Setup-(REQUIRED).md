# SMBios SETUP
## Setup SMBios is required boot macOS, and avoid issues when using this EFI.

1. Download [GenSMBios](https://github.com/corpnewt/GenSMBIOS)

2. Open GenSMBios (On Windows, use the *.bat, macOS is the *.command, and Linux is the *.py. For all of these, you need Python 3.)

3. Select Option 1, then select Option 3

4. Now, you want to type the model of your "Mac", and you probably want to use MacPro7,1 , so, you just have to type MacPro7,1.

5. Now, open the config.plist of your downloaded EFI, and go to PlatformInfo section

6. And enter the values of GenSMBios like this : 

| **GenSMBios**          | **config.plist**  |
| ---------------------- | -------------     |
| Type: MacPro7,1        | SystemProductName |
| Serial                 | SystemSerialNumber|
| Board Serial           | MLB               |
| SmUUID                 | SystemUUID        |
| Apple ROM              | ROM               |

7. Save and exit ! You can now boot OpenCore without issues !