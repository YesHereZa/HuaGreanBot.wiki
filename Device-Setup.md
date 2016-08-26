##IMPORTANT
Add the following to your auth.json file to not overwrite your current custom device information:
`"DevicePackageName": "custom",`
**USING YOUR OWN PERSONAL INFORMATION ON HuaGreanBot REQUIRES AN ANDROID DEVICE**
## This release features automatic random device generation!
You can now opt to leave the device values static and your device will not be the same as everyone else's. This means that your account will *not* look like the exact same as other people using HuaGreanBot.

If you still prefer to use your own device, you can do that as well!
If you do you use your own device info, note that it will look the exact same as when you are signed into PoGo on your phone

## Use your own device info
To change the device information in /Config/auth.json to YOUR personal device, you will need android-sdk with adb (and drivers for your phone). Here are the correlating values with the command to run to grab the value off your phone:
<br>

`"DeviceId": "",` _adb.exe shell settings get secure android_id_<br>
`"AndroidBoardName": "",` _adb.exe shell getprop ro.product.board_<br>
`"AndroidBootloader": "",` _adb.exe shell getprop ro.boot.bootloader_<br>
`"DeviceBrand": "",` _adb.exe shell getprop ro.product.brand_<br>
`"DeviceModel": "",` _adb.exe shell getprop ro.product.model_<br>
`"DeviceModelIdentifier": "",` _adb.exe shell getprop ro.product.name_<br>
`"DeviceModelBoot": "qcom",`<br>
`"HardwareManufacturer": "",` _adb.exe shell getprop ro.product.manufacturer_<br>
`"HardwareModel": "",` _adb.exe shell getprop ro.product.model_<br>
`"FirmwareBrand": "",` _adb.exe shell getprop ro.product.name_<br>
`"FirmwareTags": "",` _adb.exe shell getprop ro.build.tags_<br>
`"FirmwareType": "",` _adb.exe shell getprop ro.build.type_<br>
`"FirmwareFingerprint": ""` _adb.exe shell getprop ro.build.fingerprint_