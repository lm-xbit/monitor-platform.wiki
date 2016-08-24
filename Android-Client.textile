To install Android Client
1. When manage user APP, the create new dialog or update dialog will display a download QR code. Use the Android phone to scan that QR code to get the link to download the APP
2. When the user APP is first created at server side, it is in "not connected" state. To connect the APP, click the Connect APP button, a dialog will displaying another QR code.
3. Use installed APP to scan that QR code, the QR code will contains the configuration (in JSON format) as defined in previous Configuration section
4. The installed APP will save the configuration information
5. The installed APP shall use saved configuration to contact server by post to https://hostname/rest/connect/<key>. The payload is optional. If it is given, it should be a string describing the installed client (like phone type, etc.? system information?)