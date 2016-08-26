# Getting Started - Compiled Release Setup
Note: You will need some basic Computer Experience.

***
## Installation & Configuration

### Compiled release steps are recommended for any end-user who has no intention of modifying the source code.


### Using compiled release
1. Download the latest release [Release.zip](https://github.com/YesHereZa/HuaGreanBot/releases).
2. Unzip the downloaded files, run the program (HuaGreanBot.exe).
3. A console window will appear and then soon close. This is generating the config/auth JSON files.
4. Navigate to the Config/auth.json file.
5. Change AuthType to `google` or `ptc` based on your login type of choice.
6. Enter your username and password with quotes around them. You can find an example below.
 * For Google logins, use `GoogleUsername` and `GooglePassword`.
   - If the Google login uses 2-factor authentication, you will be prompted when HuaGreanBot attempts to login.
 * For PTC logins, use `PTCUsername` and `PTCPassword`. Make sure to keep the quotations " " in front and at the end.

````
For Google
 auth.json
 "AuthConfig": {
    "AuthType": "google",
    "GoogleUsername": "your-email@gmail.com",
    "GooglePassword": "your-password",
    "PtcUsername": null,
    "PtcPassword": null
  }
```

```
For PTC
 auth.json
 "AuthConfig": {
    "AuthType": "ptc",
    "GoogleUsername": null,
    "GooglePassword": null",
    "PtcUsername": your-username,
    "PtcPassword": your-password
  }
```

7. Save the auth.json file.
8. Edit Config/config.json with your desired settings.
 * The defaults settings are generic so you WILL have to modify these to match what you desire from HuaGreanBot.
 * More details on these settings can be found [here](https://github.com/YesHereZa/HuaGreanBot/wiki/Config)
 * For GPX Path Setup, follow the guide at [GPX Pathing Setup](https://github.com/YesHereZa/HuaGreanBot/wiki/Getting-Started#gpx-pathing-setup)
 * For Sniping Setup, follow the guide at [Sniping Setup](https://github.com/YesHereZa/HuaGreanBot/wiki/Sniping-Setup)
9. Insert your latitude and longitude values in the `DefaultLatitude` and `DefaultLongitude` variables. 
 * You can find GPS coordinates [here](http://mondeca.com/index.php/en/any-place-en) to fit your desired location.
10. Save the config.json file.
11. Run `HuaGreanBot` again.
 * If you are using a Google account to login which is setup with 2-factor authentication, HuaGreanBot will open a Google page in your default browswer and request for your 2-factor token.
11. Enjoy!

## Changing the Location of the Bot
1. If your Bot is running, close it.
2. Change the value of `DefaultLatitude` and `DefaultLongitude` in your `Config/config.json` file.
3. Run the bot. Done!