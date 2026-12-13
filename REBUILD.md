# Rebuilding BoxTag

Start with the [two workflows](README.md#two-ways-to-start) and the [screenshots in the user guide](User_Guide.md). This is a specification for a new implementation. The version numbers identify the combination used for the original build. Verify the interfaces again if you change versions.

## What the person building it supplies

| Input | Why it matters |
| --- | --- |
| A Zebra RFD8500, a paired Android phone and several uniquely encoded UHF RFID stickers | You need physical equipment to check which tag the trigger selects and how the signal behaves on a shelf. |
| The [Zebra Android RFID SDK](https://www.zebra.com/us/en/support-downloads/software/rfid-software/rfid-sdk-for-android.html) | Obtain it directly from Zebra. The reference build used the handheld Android library `rfidapi3lib-2.0.5.292.aar`. Keep it in a private development directory. |
| Homebox version and a sanitized example label | Establish the API version and whether a box is an item or a location. A fictional example is `https://inventory.example.org/location/11111111-2222-4333-8444-555555555555`. |
| A deployment choice | Supply a server name that resolves on the phone and describe how the phone will trust its certificate. For a private CA, supply only the public CA certificate if the build needs it. |

The developer can work with a disposable Homebox account. Enter the real credentials on the phone. Keep passwords, bearer tokens, signing keys, DNS credentials, CA private keys and live QR labels out of prompts and source control.

## A starting prompt for a coding assistant

> Read README.md, User_Guide.md and REBUILD.md. Use the screenshots in the user guide to check the two starting choices, filters and control defaults. Build a sideloadable Android client for the two BoxTag workflows. Inspect the Zebra library I supply and the API for my Homebox version. Tell me about any incompatible interfaces before substituting another operation. Keep the Homebox client, reader control and screen logic separate so each can be tested independently. Make the server address configurable and follow the HTTPS policy below. Test against a disposable Homebox instance with synthetic records and simulated radio events. Report exactly what you verified and give me the remaining checks for the physical reader. Keep the resulting project and credentials private.

## Homebox interface

The original client used the [0.27.1 API routes](https://github.com/sysadminsmedia/homebox/blob/v0.27.1/backend/app/api/routes.go#L202-L214). Paths below start after `/api/v1`. Use the default collection for the connected account. If you add support for switching collections, isolate the cached data for each collection.

| Method and path | Purpose |
| --- | --- |
| `GET /status` | Read the build version. Verify entity access separately with an authenticated request. |
| `POST /users/login` | Optional local login. Exchange the password for a session token. An API key also works. |
| `GET /entities?isLocation=true` | List locations. Repeat with `false` for ordinary items. Read all pages of both lists. |
| `GET /assets/{number}` | Resolve an explicit asset ID. Require exactly one match. |
| `GET /entities/{uuid}` | Read the complete record, including its custom fields and `updatedAt`. |
| `GET /entities/fields` | Discover the actual spelling of the EPC field. |
| `GET /entities/fields/values?field=EPC` | List values for that field. Use the exact field name returned by the server. |
| `GET /entities?isLocation=true&includeArchived=true&fields=EPC%3D{value}` | Match records by field value. Repeat for ordinary items. Include archived records when checking for duplicates. |
| `PUT /entities/{uuid}` | Send the complete update for the selected record. |

**Authentication.** Send the API key or session token in the `Authorization` header using the Bearer scheme. Bind the credential to the configured server. Use the QR code or Android share only to extract an identifier. Never send a credential to a host supplied by a label. Reject redirects and ask for the final server URL. Encrypt saved credentials and tagged records with an Android Keystore key. Clear the saved list when the account or server changes.

**TLS.** Start with an empty address field and Android system trust. For an installation using a private CA, limit added trust to the intended hostname, preferably using the specific CA’s public certificate in a domain configuration. Keep hostname verification enabled. An Android build that trusts user-added CAs for one host does not automatically trust them for another. Use the [network security configuration](https://developer.android.com/privacy-and-security/security-config) and [TLS guidance](https://developer.android.com/privacy-and-security/security-ssl). Reject unencrypted LAN connections. An HTTP-only backend can sit behind an HTTPS proxy on the same machine.

**Search.** Inventory summaries omit the full custom fields. The reference build requested 100 summaries per page, grouped up to 12 field filters in a query and joined results by record UUID. The tagging list needs only the IDs with EPCs. For Find, fetch the tagged records and reuse unchanged revisions on subsequent refreshes. Keep a failed refresh from erasing the last usable list. Label cached results when the server is unavailable.

## Save one EPC without losing other fields

The Homebox [custom field schema](https://github.com/sysadminsmedia/homebox/blob/v0.27.1/backend/internal/data/ent/schema/entity_field.go) already supports text. The following is one **new field object** inside the update’s `fields` array. It is only a fragment of the request.

```json
{
  "name": "EPC",
  "type": "text",
  "textValue": "00A150000000000000000042",
  "booleanValue": false,
  "numberValue": 0
}
```

```mermaid
sequenceDiagram
    actor User
    participant App as BoxTag
    participant Reader as RFD8500
    participant API as Homebox
    User->>App: Select a box
    App->>API: GET by UUID
    API-->>App: Record and revision
    User->>Reader: Squeeze and release the trigger
    Reader-->>App: EPC readings and signal levels
    App->>API: Check the selected EPC
    API-->>App: No other owner
    User->>App: Confirm box and sticker
    App->>API: Repeat duplicate check and read latest record
    API-->>App: Current fields and revision
    App->>App: Check revision and merge the EPC
    App->>API: PUT complete update
    API-->>App: Success
    App->>API: GET by UUID again
    API-->>App: Stored record
    App-->>User: Report verification result
```

1. Read the selected record and retain its UUID, revision, name, asset ID and original EPC. If the EPC already exists, offer Find or an explicit replacement. Reject ambiguous or non-text EPC fields.
2. Keep the EPC as uppercase hexadecimal text, preserving leading zeros. The reference build accepted 4 to 124 hex characters in groups of four and rejected all-zero values. Deduplicate repeated reads. If several different EPCs appear, require a deliberate choice or another scan.
3. Block a duplicate belonging to any other record. Recheck after confirmation. Abort if the selected record changed since the first read.
4. Construct the update from the latest record using the version’s update schema. On 0.27.1, `PATCH` cannot set the custom fields. The [update routine](https://github.com/sysadminsmedia/homebox/blob/v0.27.1/backend/internal/data/repo/repo_entities.go#L1868-L1975) removes omitted fields. Preserve every existing field ID, including the EPC field’s ID on replacement. Retain tag IDs, parent, entity type, child synchronization setting and other editable values. Preserve an explicit location override only when the record actually has one. Copying an inherited location into an override changes future behavior.
5. Fetch the record again. Verify the EPC, record identity, parent, location status and counts of fields and tags. If verification fails, report an uncertain save and inspect the server before retrying. The check and write are separate requests. Two simultaneous writers can still race.

## Reader interface

Inspect the methods in the supplied SDK. These names come from [Zebra API3 2.0.5.292](https://techdocs.zebra.com/dcs/rfid/android/2-0-5-292/guide/about/). Keep SDK operations off the Android UI thread and ignore callbacks from an earlier scan after a stop or reconnect.

| Event | Reference behavior |
| --- | --- |
| Connect | Discover paired Bluetooth readers. Ask for a choice if there are several. Subscribe to trigger, tag, battery and disconnect events. |
| Enroll | Start inventory on trigger press. Use `Actions.getReadTags` for reports and stop on release. Request 10 dBm, selecting the closest supported setting. Freeze the candidates for review. Leave the sticker’s memory unchanged. |
| Find | Request 30 dBm and start `Actions.TagLocationing.Perform` for the selected EPC if supported. If unavailable or unable to start, run inventory and filter to the exact target EPC. Offer a manual switch to the fallback. |
| Signal | Prefer the reader’s relative proximity. Otherwise use peak RSSI, the received signal level in dBm. Apply smoothing and display recent history. Ignore every unrelated tag. |
| Battery | Subscribe to [battery events](https://techdocs.zebra.com/dcs/rfid/android/2-0-5-292/tutorials/battery_event/). Request status on connect, on tap and roughly every minute in the foreground. Show an unknown level when reports expire. |
| Stop | End the active operation and silence the tone on pause, disconnect or exit. Clear stale readings. Restore temporary reader settings on disconnect where possible. |

The following are tuning choices from the reference build. They provide a starting point for another reader or room.

- For RSSI fallback, calculate `2 × (dBm + 80)` and clamp to 1–100. For example, −60 dBm gives 40. The value expresses relative strength.
- Smooth a fresh reading with 55% of the previous level and 45% of the new level. Reset after signal loss.
- Keep 20 samples, about 240 ms apart. The nominal interval between beeps is `85 + 8.5 × (100 − level)` milliseconds. Stop the tone after 1.2 seconds without a target reading.

## Acceptance checks

Run these on disposable records before using a household inventory.

- [ ] Create two locations with identical names and an item inside one. Tag just one location. Confirm that only the intended UUID disappears from the untagged list.
- [ ] Load enough records to cross a page boundary and enough tags for multiple filter batches. Verify both lists, including the last record.
- [ ] Add notes, custom fields, tags and child items. Save and replace an EPC. Compare the full data before and after, including child relationships and quantities.
- [ ] Try an EPC already on an archived record. Change a box in a second client during confirmation. Each attempt must stop before overwriting data.
- [ ] Simulate a lost response after a successful write. Read the server before offering another write.
- [ ] Share a QR screenshot and a page link. A different hostname in the shared data must never receive the credential.
- [ ] Test a trusted HTTPS host, an untrusted certificate, a mismatched name and a plain HTTP LAN address. Only the correctly trusted and named HTTPS connection should succeed.
- [ ] Refresh after replacing or removing an EPC in another client. Then take Homebox offline. Find should still search the saved list and identify it as offline.

**On the actual hardware**, pair the sled, read a single loose sticker, repeat near a roll and verify that several EPCs require selection. Put two tagged boxes side by side and find each in turn. Check the battery meter, charging indication, trigger release, pause, reconnect and silence after signal loss. Repeat near metal shelving before choosing power defaults for the installation.
