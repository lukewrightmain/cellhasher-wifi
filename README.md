# Cellhasher WiFi

Joins an Android phone to a WiFi network from your computer, over USB. Nobody has to touch the phone, so it also works for phones with a broken screen or no screen.

**[Download the app](https://github.com/lukewrightmain/cellhasher-wifi/raw/main/cellhasher-wifi.apk)** (`cellhasher-wifi.apk`, version 1.2.0)

It's made for Android 7 and newer and needs no root. It was tested on Android 9 and 14.

## Before you start

1. Install [ADB](https://developer.android.com/tools/releases/platform-tools) on your computer.
2. Turn on USB debugging on the phone and connect it with a USB cable.
3. Run `adb devices`. The phone must be in the list with `device` behind it.

If you use Cellhasher, you can skip all of this and join phones to WiFi on its Network page.

## Install the app

```
adb install cellhasher-wifi.apk
```

## Join a network

Put in your own network name and password. Keep the outer double quotes and the inner single quotes.

```
adb shell "am start -n com.cellhasher.wifijoin/.MainActivity -e ssid 'My WiFi' -e password_type WPA -e password 'my password'"
```

| Setting | Value |
|---|---|
| `ssid` | the name of the network, exactly as it's written, capital letters included |
| `password_type` | `WPA` (also for WPA2), `WEP` or `OPEN`; networks that only allow WPA3 don't work |
| `password` | the password; leave it out for `OPEN` |

An open network needs no password:

```
adb shell "am start -n com.cellhasher.wifijoin/.MainActivity -e ssid 'Guest WiFi' -e password_type OPEN"
```

The app turns WiFi on if it's off, joins the network and closes itself. Wait about 25 seconds before you check the result.

## Check that it worked

```
adb logcat -d -s CELLHASHER_WIFIJOIN
```

The last line tells you how it went:

| Result | What it means |
|---|---|
| `RESULT=OK reason=joined` or `already_connected` | The phone is on the network. |
| `RESULT=OK reason=joined_existing` | The phone already knew this network from its own settings and is on WiFi now. Android doesn't tell the app on which network, so check with the command below. |
| `RESULT=FAIL reason=wrong_password` | The network refused the password. Run the command again with the right one. |
| `RESULT=FAIL reason=timeout` | It couldn't connect. Check the name, and that the phone is close enough. |
| `RESULT=FAIL reason=saved_but_not_owned` | The phone already knew this network from its own settings, and Android doesn't let an app change that. Forget the network in the phone's WiFi settings, then try again. |
| `RESULT=FAIL reason=no_radio` or `wifi_enable_failed` | WiFi didn't turn on. The phone's WiFi hardware may be broken. |
| `RESULT=FAIL reason=missing_ssid` | The command had no network name in it. |

After a failed try, the phone goes back to a network it knew before. That can take a minute.

On Android 11 and newer you can also ask the phone itself which network it's on:

```
adb shell cmd wifi status
```

## More than one phone

Pick a phone with `-s` and its serial number from `adb devices`:

```
adb -s SERIAL shell "am start -n com.cellhasher.wifijoin/.MainActivity -e ssid 'My WiFi' -e password_type WPA -e password 'my password'"
```

## Good to know

- Leave the app installed. Android forgets the networks an app added when you remove that app.
- The app can only see and change WiFi. It has no access to the internet, your files or your location.
- Android may say that the app was made for an older version. That's on purpose: only such apps may join a network without someone tapping on the phone.

To remove it: `adb uninstall com.cellhasher.wifijoin`
