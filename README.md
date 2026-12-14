# BoxTag

**Finding a storage box with Homebox, an Android phone and a Zebra RFD8500**

I use Homebox to keep track of what I put in boxes. Each box has a printed QR label. If I have the box in front of me, I can scan the label and see what’s in it. If I know what I want and can’t find the box, the QR code is on the very thing I’m looking for.

I wanted to type a few words on my phone, pick the box and walk along the shelves with an RFID reader. As I get closer, the phone should beep faster, much like a Geiger counter.

There’s a second problem. If I’m adding RFID stickers to boxes that are already on the shelf, I don’t want to pull each one down to scan its QR code. I want to pick the box from a list, read one loose sticker, save the number and stick it on the box.

Those two jobs dictated the design. The [illustrated user guide](User_Guide.md) shows what you see on the phone, from picking a box to following its signal.

**You’ll need to be comfortable sideloading an Android app.** BoxTag runs from a signed APK that you or someone you trust builds and installs outside Google Play. This repository contains the design, screenshots and instructions. There’s no APK to download here.  So, you will need to go to Zebra, pull their SDK, and feed it to your AI coder.  Conceivable, you could have it do it from scratch, but the Zebra folks have a solid SDK, so I would highly suggest starting from a proven base.

## Why publish the design?

I had the reader, the Homebox installation and the printed labels. I obtained the [Zebra RFID Reader SDK for Android](https://www.zebra.com/us/en/support-downloads/software/rfid-software/rfid-sdk-for-android.html) and supplied it to Codex, along with my Homebox version, a sample label and a sketch of the screens. Codex inspected the supplied library, built the Android client around it and tested the Homebox side against a temporary installation.

The next section lays out the architecture, and this is the important stuff.  The Android project can change as the tools change. The [rebuild guide](REBUILD.md) gives a developer or coding assistant the interfaces, decision rules and tests to build a version for another installation.

**If you want to build one, get the SDK from Zebra yourself.** Give your builder access to the library in your own development environment. You’ll also need the reader, compatible tags and a way to reach your own Homebox server. 

## One number connects the two systems

An RFID sticker can come with a number already programmed into it, called an Electronic Product Code or **EPC**. BoxTag reads that number and puts it in a text field named `EPC` on the existing Homebox record. The sticker keeps its number and the printed label stays where it is.

```mermaid
flowchart TB
    tag["RFID sticker"] <-->|UHF radio| reader["Zebra RFD8500"]
    reader <-->|Bluetooth| phone["BoxTag on Android"]
    label["QR label or shared page"] -->|Record ID| phone
    phone <-->|HTTPS on the LAN| homebox["Homebox API"]
    browser["Web browser"] <-->|HTTPS| homebox
    homebox <--> db[("Homebox database")]
```

The phone uses the Zebra SDK to operate the reader and the Homebox API to read and update inventory. Homebox handles the database. There’s no separate RFID database to maintain, no Homebox modification and no AI service involved when you use the app. If you remove BoxTag from the phone, the EPCs remain in Homebox.  Basically, this is just another frontend to the Homebox backend, which makes it pretty simple.  

For example, suppose the label says **0042 Box of plumbing fittings**. The three identifiers have different jobs.

| Identifier | What it tells us |
| --- | --- |
| `0042` | A number you can type to search the box name. It may differ from the Homebox asset ID. |
| Homebox UUID | The exact record to update, even if two boxes have the same name. |
| `00A150000000000000000042` | A fictional EPC for the reader to locate. It is stored as text so the leading zeros survive. |

The supplied QR label turned out to identify a **location**. That matters because Homebox can treat a box as a location containing items. Searching only the ordinary item list would miss the box itself.

## Two ways to start

### Put an RFID tag on a box

Search by name, box number, location or asset ID. Choose **Locations** to narrow the list to containers stored that way. **Hide tagged boxes** starts on, so the list gets shorter as you work. Turn it off to replace a damaged sticker. You can also scan an existing QR label or share a Homebox link or QR image from Android.

Read one loose sticker away from the roll. The reader can see several tags at once. The strongest signal is a clue, and the operator makes the selection. BoxTag checks whether that EPC already belongs to another record, asks for confirmation, saves it and reads it back. Only then is it time to stick it on the box.

### Find an already tagged box

Search the tagged records directly in BoxTag. Tap a result to start the reader. The phone displays a signal meter and recent history, and increases the beep rate as the signal gets stronger. A battery indicator shows the sled’s charge.

Once the phone has the EPC, the search needs only Bluetooth and the reader. This is useful if the shelves are beyond Wi-Fi coverage. The phone keeps an encrypted copy of previously saved tags and marks offline results. Refresh after changing a tag elsewhere.

The meter measures relative signal strength. A metal shelf, a change in angle or a reflection can make the indication jump. It cannot tell you how many feet away the box is.

## Does everyone need a home server and a certificate?

**You need a reachable Homebox instance to look up new records or save an EPC.** It can run in Docker, on another computer or on a hosted service you control. However, I run it in Docker, which seems to be the most clear and popular choice.  So, if it is in Docker, you are going to need to reach it. The phone needs the final HTTPS address and a credential for that installation.  For a lot of reasons, the center of my Homebox install is an Android (or actually many) Android phone(s).  Because it is in Docker, you can get to it through any PC web browser, but generally, you want to take photos of your stuff, and you might as well use your phone to get a one stop shop.  However, this means your phone needs to go to the Docker container from a different IP address, and this brings up a secure connection ensures smooth handoffs.  So you need to have a cert.

The certificate lets the phone verify the server’s identity. The API key lets Homebox identify the account making the request. A valid API key cannot fix an untrusted certificate.

| What you have | What to do |
| --- | --- |
| HTTPS with a certificate Android trusts | Enter the matching server name. A publicly trusted certificate can work on a private LAN. |
| An internal certificate authority (CA) | Configure the Android build to trust that CA for your exact Homebox hostname. The certificate must cover that name. |
| An HTTP-only Docker service | Put an HTTPS reverse proxy in front of Homebox. Keep the container port private and point the phone at the proxy. |
| An IP address and a certificate for a DNS name | Use the matching DNS name and make it resolve on the phone. An IP address needs a matching IP entry in the certificate. |

The original BoxTag 0.3.0 build allowed the server address to change, but its Android trust rule for user-installed CAs applied to one specific hostname. Changing the URL alone would not carry that rule to a different household. The build also rejected plain HTTP to a LAN server. A new build should ask for the server address and start with Android’s system trust settings.

For a private LAN, one option is to use a domain you control, point the name at a private address in local DNS and obtain a certificate using [DNS-01 validation](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge). The certificate authority verifies a DNS record. The Homebox web server can stay closed to the public internet. A household with its own CA can instead follow Android’s [per-domain trust configuration](https://developer.android.com/privacy-and-security/security-config#CustomTrust).

## What we tested

The reference build used Android 10 or later, [Homebox 0.27.1](https://github.com/sysadminsmedia/homebox/releases/tag/v0.27.1) and [Zebra SDK 2.0.5.292](https://techdocs.zebra.com/dcs/rfid/android/2-0-5-292/guide/about/). The app passed 19 automated tests. Separate tests used a disposable Homebox server with 219 inventory records and a later set of 26 tagged records. They covered duplicate names, replaced or removed tags, existing custom fields and the relationship between a box and its contents.

The automated tests simulated reader events. Bluetooth behavior, trigger timing, battery reporting and useful power settings still need checks with the actual reader and tags. The [rebuild guide](REBUILD.md) separates the software tests from the hardware checks.

## AI Note

For the git, I did the outline, but AI types a lot of my verbiage.  Unfortunately, sometimes you get that weird AI sh*t that says obvious stuff in a super complicated way.  Sorry if I've missed something and file a bug report if you read something and it doesn't make sense.  Probably just some incomprensible AI overhead.  However, if you design to this guide, I think you'll like the result.  
