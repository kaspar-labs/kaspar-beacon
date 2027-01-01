# User guide

Needs Android 8 or newer, with Bluetooth LE.

## First scan

1. Turn on **Bluetooth** and **location** on the phone.
2. Press **Start scan** and then **Continue**.
3. For location choose **Precise** and **While using the app**. If asked, also allow nearby devices.
4. Wait some seconds. MikroTik tags send every 5 seconds by default.

The scan pauses when you leave the app and goes on when you return.

## What the values mean

| Value | Meaning |
| --- | --- |
| dBm | Signal strength, average of the last 5 signals. -50 is stronger than -80. |
| ~1.5 m | Estimated distance. Walls, metal and people change it a lot. |
| No signal | The beacon has not been heard for more than 15 seconds. |
| Battery | Percentage for MikroTik, voltage for Eddystone. |

Press a beacon to see all its details and to give it a name. The name belongs to the MAC address. If a beacon changes its address, the name does not follow.

## History and CSV

The history keeps one line for each beacon in each scan, up to 1,000. With **Export CSV** you choose:

- **Save:** the file goes to the **Download** folder of the phone. Press **Open** in the message, or find it with the file manager. The Downloads app of some phones, such as Xiaomi, may not show it. On Android 8 and 9 you choose the place.
- **Share:** you send it to another app, such as your email.

If Excel shows everything in one column, open the file from **Data > From Text/CSV** and choose the comma as the delimiter.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| The list stays empty | Check that the beacon is sending, move closer and wait 15 seconds. |
| A permission is missing | Press **Open settings** and allow precise location and nearby devices. |
| The scan stopped | Wait half a minute and try again. Then turn Bluetooth off and on. |
| MikroTik without measurements | The tag sends encrypted data or an unknown format. |
