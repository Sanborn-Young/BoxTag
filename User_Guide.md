# BoxTag user guide

**You need to be willing and able to sideload a signed Android app.** That means installing an APK on your phone outside Google Play. This repository documents the design. It contains no installer. If you need a build, start with the [rebuild guide](REBUILD.md).

[Setup](#first-time-setup) · [Tag a box](#put-an-rfid-tag-on-a-box) · [Find a box](#find-an-already-tagged-box) · [Replace a tag](#replace-a-tag) · [Scan or share](#scan-or-share-a-label) · [Controls](#switches-and-power-settings)

## Why there are two buttons

Suppose you want the box of plumbing fittings. If you can see it on the shelf and have a new sticker in your hand, you want a list of boxes that still need tags. If you can’t remember where you put it, you want to search the boxes you’ve already tagged.

That’s why the first screen asks which job you’re doing. **Put an RFID tag on a box** hides tagged boxes by default. **Find an already tagged box** shows only records with a usable tag number. You can do either job without opening the Homebox website or scanning the printed label.

<p align="center"><img src="screens/home.svg" width="376" alt="BoxTag home screen with the RFD8500 connected, 74% battery, and two buttons for tagging and finding a box"></p>

The **74%** at the top belongs to the RFD8500. Tap the battery to request a fresh reading. A lightning bolt means the sled is charging. A dash means the reading is unavailable. The meter disappears when the sled disconnects.

*These screenshots show the BoxTag 0.3.0 Android interface running in a test environment. The boxes and server address are fictional. A test reader supplied the battery, tag and signal readings.*

## First-time setup

You’ll need an Android phone (Android 10 or later for this build), a Zebra RFD8500, a Homebox account that can edit the boxes, and UHF RFID stickers that each have a unique number. That number is the **Electronic Product Code**, or **EPC**. BoxTag reads the sticker and saves its EPC in Homebox. It leaves the sticker’s programming alone.

### Install the APK

1. Copy the signed APK you built or obtained from a trusted builder to the phone. Open it in your file manager.
2. If Android prompts you, open **Install unknown apps** and allow installation for the app opening that file. Return to the APK and tap **Install**.
3. After installation, turn off **Allow from this source** for that file manager. Leave Google Play Protect enabled. If the phone blocks sideloading, check its device policy before proceeding.

Android’s wording varies by phone. See [Android’s installation instructions](https://developer.android.com/distribute/marketing-tools/alternative-distribution#unknown-sources) and [Google’s guidance on downloading apps](https://support.google.com/android/answer/9457058?hl=en).

### Connect Homebox and the sled

1. Open the gear on the home screen. Enter your own Homebox HTTPS address. The example address in the picture is a placeholder. For an HTTP-only server or a private certificate, see [server setup](README.md#does-everyone-need-a-home-server-and-a-certificate).
2. In Homebox, open **Profile** and create an API key for BoxTag. Paste it into **Homebox API key** and tap **Connect Homebox**. For a local account you can also choose **Use email and password instead**.
3. Turn on the sled. Open **Android Bluetooth settings** and pair the RFD8500. Squeeze the yellow trigger when the blue light flashes rapidly. Close any other app using the reader.
4. Return to BoxTag, tap **Connect RFD8500** and allow **Nearby devices** when asked. Older phones may request location access for Bluetooth. If you have several sleds, enter the exact paired **Bluetooth name** and tap **Reconnect reader**. Tap **Done**.

![Settings before connecting, then the lower part of Settings with Enroll at 10 dBm, Find at 30 dBm and Zebra single-tag locate enabled](screens/setup.svg)

Start with the power settings shown. You want to read one sticker in your hand when tagging and reach across the room when finding. [The controls table](#switches-and-power-settings) explains when to change them.

## Put an RFID tag on a box

### 1. Pick the box

Tap **Put an RFID tag on a box**. Scroll or type a name, box number, parent location or asset ID. If you keep boxes in Homebox as locations that contain other items, tap **Locations**. Choose **Items** for ordinary inventory records. **All** includes both types.

Here the search is `box`. On the left, **Hide tagged boxes** is on. Four boxes still need stickers and two are hidden. On the right, the switch is off. All six appear, with green checks beside 0041 and 0043.

![The same Locations search with Hide tagged boxes on and off. Box 0042 is available in both lists.](screens/filter.svg)

Tap **0042 Box of plumbing fittings**. Check the name and location before you read the sticker. If you just added a box in Homebox, tap **Refresh**. If the keyboard covers the controls, dismiss it.

### 2. Read one sticker

Take one loose sticker away from the roll. Hold the trigger near the sticker, then release it. You can also tap **Read tags** and **Stop reading**.

![One sticker produces an automatically selected EPC and an active Use this tag button. Two EPCs require a selection.](screens/read.svg)

With one usable EPC, BoxTag selects it for you. With several, the strongest signal appears first, but a nearby sticker can be stronger than the one you’re holding. If you’re unsure, move the other tags away, tap **Clear and read again** and repeat. You can also lower **Enroll** power in Settings.

Tap **Use this tag**. If the EPC belongs to another box, BoxTag names that box and offers **Choose another tag**.

### 3. Save the number, then stick on the tag

Check the box and the EPC together on **Confirm**. Tap **Write to Homebox**. BoxTag saves the number in the record’s `EPC` text field, then reads it back.

![Confirm links box 0042 to an EPC ending in 0042. Tag saved shows a green EPC verified in Homebox message and three next steps.](screens/save.svg)

**Wait for “EPC verified in Homebox” before attaching the sticker.** The matching last four digits in this example are just for illustration. A sticker’s EPC can be completely different from the box number.

- **Test this tag** starts a search for the sticker you just saved.
- **Tag another box** clears the search, keeps the category when you started from the list, and hides tagged boxes again. Box 0042 drops out of the work list.
- **Done** returns to the two choices on the home screen.

## Find an already tagged box

Tap **Find an already tagged box**. Type `plumbing`, `0042`, the asset ID or part of the EPC. For an EPC fragment, use at least four hexadecimal characters. Tap the matching row. The search starts as soon as the reader is connected. You don’t have to hold the trigger.

![Find lists four tagged records. Selecting box 0042 opens a signal meter at 86 with a rising history chart and Beep with signal enabled.](screens/find.svg)

Walk slowly along the shelves. The circle shows the current signal. The bars show the last few seconds, newest on the right. In the picture the signal has climbed to **86** and the phone is beeping faster. Move back the other way if the bars fall. Try a different angle near metal shelving.

The number is relative signal strength. It can’t tell you the distance in feet. When the signal is lost the beeps stop. If the meter responds but you hear nothing, check **Beep with signal** and the phone’s media volume.

- **Pause search** stops reading and clears the meter. **Resume search** keeps the same target.
- **Back** returns to your search and filter. **Stop** returns home.
- **Enter an EPC** lets you type a complete tag number and tap **Start search** without connecting to Homebox.

**Going out of Wi-Fi range?** While still connected, tap **Refresh** in Find or **Refresh tagged boxes** in Settings. An offline list uses the last saved EPCs, which can be stale. Once you have the target, the phone and sled can search over Bluetooth. Saving a new EPC requires Homebox.

## Replace a tag

If you search for `0042` in the tagging list after saving it, you’ll see **0 untagged · 1 hidden**. Turn off **Hide tagged boxes** and tap the record. You can now look for the old sticker with **Find this box** or choose **Read a replacement tag**.

![Searching for 0042 while it is hidden, then opening the record to find the existing tag or read a replacement](screens/replace.svg)

Read the new sticker, choose **Use this tag**, compare the old and new EPCs, then tap **Replace EPC in Homebox** and **Replace**. Wait for verification. The old sticker still carries its original number, so remove it if it’s still on the box.

## Scan or share a label

If the printed label is handy, choose **Scan a label or enter an ID** while tagging, or **Scan a label** in Find. Allow camera access to scan a QR code. On a sled equipped with a barcode imager, choose **Use the sled’s barcode imager** and switch back to RFID mode after scanning.

![The label screen offers the camera, the sled imager or manual entry. The next screen identifies box 0042 and offers Next, read the tag.](screens/label.svg)

For manual entry, paste a Homebox URL or UUID, or type the **asset ID** and tap **Look up label**. In this example `0042` is part of the name and `000-004` is the asset ID. Typing `0042` in the manual ID field asks for asset 42. Use the search list for numbers printed as part of a name.

You can also use **Share → BoxTag** from a Homebox page in your Android browser, or share a single QR image or screenshot. Crop to one code if several are visible. Sharing opens the record for review. It does not save an EPC.

## Switches and power settings

| Control | Starts at | What it changes |
| --- | --- | --- |
| **Hide tagged boxes** in Look up a box | On | Hides records with a usable EPC. Turn it off to inspect or replace one. Find always shows tagged records. |
| **Beep with signal** on the meter | On | Turn it off for a silent search. The meter and chart keep working. |
| **Use Zebra single-tag locate** in Settings | On | Uses Zebra’s proximity reading when available. Turn it off to measure the signal from reads of the matching EPC. |
| **Enroll** in Settings | 10 dBm | Lower it when the sled reads neighboring stickers. Raise it gradually if an isolated tag won’t read. |
| **Find** in Settings | 30 dBm | Start high to cover more shelving. Lower it to narrow the search when several shelves give a strong reading. |

The reader uses the closest power level it supports. The **Enroll** and **Find** sliders work independently. BoxTag remembers the power, locate and beep choices. A fresh tagging job starts with **Hide tagged boxes** on.

To check a saved connection, use **Test or update connection**. **Remove saved connection** clears the saved credential and offline list on this phone. The EPCs remain in Homebox.

[Design overview](README.md) · [Rebuild guide](REBUILD.md)
