# Changelog

## v1.25.3
- **Fix: Bass and Multi-Room showing "No Response"** - When a speaker answered late after a Homebridge start, the Bass and Multi-Room tiles (and the optional TV Source, Party Mode, playing sensor and announcement switches) were added to the accessory after it was already published. They then got new internal IDs on every start and Apple Home kept showing "No Response" for them. All tiles are now created right at start; the values are filled in as soon as the speaker answers.
- **After updating** - Restart Homebridge once. If the two tiles still show "No Response" afterwards, remove the speaker from Apple Home and add it again.

## v1.25.2
- **Shuffle without the 2-second false start** - With shuffle on, Spotify already starts on a random track, so the plugin no longer starts a song and immediately skips to another one. It only intervenes when Spotify's shuffle setting differs from the preset (e.g. after someone switched it off in the Spotify app).
- **Fix: first press sometimes did nothing** - Occasionally the speaker hangs in "buffering" after the start. The plugin now notices this after 8 seconds and starts again by itself (up to two more times).
- **"In order"** - If shuffle was on, the plugin switches it off and restarts the playlist from the first track.

## v1.25.1
- **Fix: Spotify preset hangs without sound** - After a while the speaker's Spotify sign-in went stale; the preset then switched the speaker to Spotify but it stayed in "buffering" forever ("Spotify did not start playing"). The plugin now signs the speaker in with a fresh token before every start and briefly retries while Spotify registers the speaker.
- **Fix: shuffle no longer interrupts playback** - Setting shuffle reuses the device found for the start instead of signing the speaker in a second time.

## v1.25.0
- **Spotify login without copy & paste** - After you agree at Spotify you are sent back to Homebridge automatically and the settings switch to "Connected". The error page for `127.0.0.1` is gone. If the browser cannot reach Homebridge directly, a page with a copy button appears instead.
- **Action needed if you set up Spotify in 1.24.0** - The Redirect URI changed. Add `https://dress13.github.io/homebridge-bose-soundtouch/spotify.html` to your Spotify developer app (Settings, Redirect URIs), then click "Connect Spotify" again.
- **Step-by-step setup** - The Spotify section in the custom UI now lists the setup steps with a copy button for the Redirect URI.

## v1.24.0
- **Spotify presets work again** - Since the Bose cloud shutdown the speaker rejects Spotify presets with `MUSIC_SERVICE_ACCOUNT_LOGIN_FAILED`. The plugin now starts them through the Spotify Web API on the speaker as a Spotify Connect device (wakes it from standby). One-time setup in the new **Spotify** section of the custom UI: paste the Client ID of your own free Spotify developer app and sign in (Spotify Premium required). See README, "Spotify Presets".
- **Shuffle for Spotify** - "Playback Order" is now applied via Spotify itself: "Shuffle" turns shuffle on and skips to a random track, "In order" turns it off. This replaces the 1.23.0 approach, which depended on the broken speaker login.
- **Spotify links** - The Spotify URI field also accepts share links (`https://open.spotify.com/playlist/...`). The Account field is no longer needed for Spotify.
- **Works no matter who streamed last** - Before playing, the plugin signs the speaker in to the connected Spotify account through the speaker's local Spotify Connect API. A family member streaming from their phone no longer blocks the preset.
- **Clear log messages** - If Spotify is not connected or a speaker refuses the sign-in, the log says so instead of failing silently.

## v1.23.0
- **Shuffle for Spotify presets** - The "Playback Order" option (and the `shuffle` config field) now also works for Spotify presets. After the playlist starts, the plugin waits until the speaker is actually playing, enables shuffle and skips once so playback starts on a random track. Runs in the background, so the HomeKit switch responds immediately. "In order" leaves Spotify's own shuffle setting untouched.

## v1.22.0
- **Radio station search** - Radio presets in the custom UI get a "Search station" button next to the Stream URL. It searches [radio-browser.info](https://www.radio-browser.info) by name (optional country code, "MP3 only" filter) and fills in the stream URL and, if empty, the preset name. The public API is only contacted when you search.

## v1.21.1
- **Fix: device settings not showing** - In 1.21.0 the device tabs in the custom UI stayed empty because rendering crashed for tabs whose speaker name was not loaded yet.

## v1.21.0
- **Speaker network name** - New "Network name" field per device in the custom UI. It reads the name stored on the speaker and writes a new one via the local API. The speaker announces this name as its DHCP hostname (`SoundTouch-<name>`), so routers like UniFi show it properly. Umlauts are replaced automatically (Küche → Kueche) and a hostname preview is shown. Restart the speaker afterwards so it sends the new hostname.
- **Fix: XML escaping when renaming** - Names containing `&`, `<` or `>` no longer produce an invalid request.

## v1.20.1
- **Custom UI** - The global defaults section now has a proper "Edit Defaults" / "Hide Defaults" button instead of a tiny arrow. Auto-Discovery checkbox sits next to its label.

## v1.20.0
- **Global defaults** - New `defaults` object on the platform takes every device option (icon, names, enable flags, `maxVolume`, `multiRoomPreset`, `presets`, `announcements`, ...) and applies it to all speakers. A device overrides any single value by setting it itself; presets merge by slot, announcements by name. Modelled after the UniFi Protect plugin's global/device options.
- **Custom UI** - New collapsible "Defaults for all devices" section with the full option form. Per device, every field offers "Global (…)" to inherit, text fields show the inherited value as placeholder, and inherited presets/announcements appear greyed out with an "Override" button that copies them to the device for editing.
- **Schema** - Device-level options no longer carry schema defaults, so an unset field inherits the global value instead of being forced to a fixed one. Newly added devices no longer get a hard-coded icon.

## v1.19.0
- **Off input** - New `offInputEnabled` option adds an "Off" entry to the input menu that powers the speaker down (name via `offName`). Useful for scenes/automations built on input selection. (Thanks @vsterian for the idea)
- **TV Source in the input menu** - With `tvSourceEnabled`, TV Source now also appears as an input-menu entry. Menu order: Off, TV Source, presets, AUX, Bluetooth.
- **Momentary TV Source** - New `tvSourceMomentary` option turns the TV Source switch into a button: tap selects the TV input, the switch resets itself. New `tvSourceName` option for a custom name. (Thanks @vsterian)
- **Input sync for TV/Off** - The active input now also follows PRODUCT (TV) and STANDBY (Off) source changes.
- **Fix: preset input names/selection with shifted identifiers** - Preset renaming and hardware-button input highlighting now resolve the HomeKit identifier via the input map instead of assuming slot = identifier (was wrong when preset slots were skipped, and would break with the new Off/TV entries).

## v1.18.0
- **Multi-Room via hardware button** - New `multiRoomPreset` option (1-6): pressing that preset button on the speaker toggles Multi-Room instead of playing content. The speaker joins the zone of the speaker currently playing (master auto-detected, same logic as the HomeKit switch); pressing again leaves the zone. Works without the app and even with the HomeKit Multi-Room switch hidden.

## v1.17.0
- **Announcements** - New per-device `announcements` list: momentary switches that play an audio URL via DLNA (doorbell, TTS message), then restore the previous volume and playback (streaming via `/select`, DLNA via replay, standby returns to standby).
- **Playing sensor** - New `playingSensorEnabled` option adds an occupancy sensor that is active while music plays. Enables HomeKit automations on playback ("when music starts, dim the lights").
- **Party Mode** - New `partyModeEnabled` option adds a switch that groups ALL speakers with one tap (this device becomes master). Turning it off dissolves the zone.
- **Volume limit** - New `maxVolume` option (1-100). HomeKit changes are clamped; volume changes from the device or Bose app above the limit are reduced automatically.
- **Shuffle for NAS presets** - New `shuffle` option per NAS preset plays the album/folder in random order.
- **AUX/Bluetooth hideable** - New `auxEnabled`/`bluetoothEnabled` options remove unused inputs from HomeKit (menu and button mode).
- **Input sync** - AUX/Bluetooth selection made in the Bose app or on the device is now mirrored in the HomeKit input menu.
- **Tests** - New vitest test suite for the SoundTouch client (XML parsing and request building).

## v1.16.15
- **Optional TV Source switch** - New `tvSourceEnabled` option adds a HomeKit switch that selects the Bose TV input (`PRODUCT` source, e.g. SoundTouch 300). Turning it off powers the speaker down. Disabled by default. (Thanks @vsterian)
- **Multi-Room switch can be disabled** - New `multiRoomEnabled` option hides the Multi-Room switch (enabled by default).

## v1.16.14
- **Hardware buttons on grouped slaves** - A speaker that is a slave in a Multi-Room zone no longer starts its own DLNA playback when a hardware preset button is pressed; the master handles playback for the zone.

## v1.16.13
- Maintenance release (documentation update).

## v1.16.12
- **Store presets on device at startup** - Configured presets are written to the device on initialization. This ensures hardware button presses trigger the WebSocket event needed for DLNA playback. Fixes hardware buttons on devices with empty preset slots (e.g. SoundTouch 10 after factory reset).

## v1.16.11
- **Consistent service names** - Multi-Room switch no longer includes the device name prefix. All services (Volume, Bass, Multi-Room) now sort correctly alphabetically.

## v1.16.10
- **English UI** - Entire Custom UI translated to English.

## v1.16.9
- **Multi-Room name configurable** - Multi-Room switch name customizable per device.

## v1.16.7
- **Custom service names** - Volume, Bass, AUX and Bluetooth names are now configurable per device. HomeKit sorts tiles alphabetically by name, so renaming allows controlling the tile order (e.g. rename "Bass" to "Tiefen" to move it below "Lautstärke").
- **Konfigurierbare Namen** - Lautstärke, Bass, AUX und Bluetooth Namen pro Gerät einstellbar. HomeKit sortiert alphabetisch nach Name - so lässt sich die Kachel-Reihenfolge steuern.

## v1.16.5
- **Periodic mDNS re-scan** - Every 5 minutes the plugin actively scans for SoundTouch devices. Catches devices that come online after plugin start with changed IPs.
- **Periodischer mDNS Re-Scan** - Alle 5 Minuten aktiver Scan nach Geräten. Erkennt Boxen die nach dem Start online kommen.

## v1.16.4
- **Buttons mode: AUX + Bluetooth** - In buttons mode, AUX and Bluetooth are also separate switches (not just presets).

## v1.16.0
- **Auto-Resume** - Configurable option to automatically resume the last active preset when the speaker is powered on. Enable per device in settings.
- **Preset Buttons** - New `presetDisplay` option: choose between `menu` (dropdown, default) or `buttons` (separate switch per preset in HomeKit). With buttons, each preset gets its own tile - tap to power on + play. Siri: "Hey Siri, turn on SunshineLive Kitchen"
- **Auto-Resume** - Konfigurierbares automatisches Abspielen des letzten Presets beim Einschalten. Pro Gerät in den Einstellungen aktivierbar.
- **Preset-Buttons** - Neue Option `presetDisplay`: Wahl zwischen `menu` (Dropdown, Standard) oder `buttons` (einzelne Schalter pro Preset in HomeKit). Siri: "Hey Siri, schalte SunshineLive Küche ein"

## v1.15.9
- **Bass as Fan service** - Bass uses Fan service instead of Lightbulb to prevent HomeKit from showing Bass as main volume slider in Control Center

## v1.15.7
- **Input source ordering fixed** - DisplayOrder TLV8 characteristic forces correct order in HomeKit: presets by slot, then AUX, then Bluetooth
- **Service tile ordering** - ServiceLabelIndex on Volume (1) and Bass (2) ensures correct tile order in Home app
- **InputSource names protected** - ConfiguredName is protected from being overwritten by HomeKit setup wizard
- **Eingabequellen-Reihenfolge** - DisplayOrder TLV8 erzwingt korrekte Reihenfolge: Presets nach Taste, dann AUX, dann Bluetooth
- **Kachel-Reihenfolge** - ServiceLabelIndex auf Lautstärke (1) und Bass (2) für korrekte Anordnung
- **InputSource-Namen geschützt** - ConfiguredName wird vom HomeKit Setup-Wizard nicht mehr überschrieben

## v1.15.0
- **Bass control** - Bass slider in HomeKit as "Bass" lightbulb service. Maps 0-100% to the device's bass range. Only shown if the device supports bass. Real-time updates via WebSocket.
- **Bass-Regler** - Bass-Slider in HomeKit als "Bass" Lightbulb. Mappt 0-100% auf den Bass-Bereich der Box. Nur sichtbar wenn die Box Bass unterstützt. Echtzeit-Updates per WebSocket.

## v1.14.6
- **Input source ordering** - Presets are displayed in slot order (1-6), then AUX, then Bluetooth. No more alphabetical sorting by HomeKit. Sequential identifiers ensure correct order.
- **Eingabequellen-Reihenfolge** - Presets werden in Tasten-Reihenfolge (1-6) angezeigt, dann AUX, dann Bluetooth. Keine alphabetische Sortierung mehr.

## v1.14.5
- **Multi-Room state on startup** - Group switch state is refreshed on WebSocket connect/reconnect, so existing zones are correctly shown after plugin restart

## v1.14.3
- **Service labels** - Volume slider shows as "Lautstärke" and group switch as "Multi-Room" in HomeKit via ConfiguredName characteristic

## v1.14.2
- **Multi-Room renamed** - Group switch renamed from "Gruppieren" to "Multi-Room" to match Bose terminology
- **AUX/Bluetooth labels** - AUX renamed to "AUX Eingang" for clearer identification in HomeKit

## v1.14.0 - v1.14.1
- **Multi-Room grouping** - Each speaker gets a "Multi-Room" switch in HomeKit. Turn it on to add the speaker to the zone of the currently playing master. Turn it off to remove it. Master is auto-detected. Siri: "Hey Siri, turn on Multi-Room Kitchen"
- **Zone sync** - WebSocket `zoneUpdated` events keep the group switch state in sync

## v1.13.10
- **Only configured presets** - InputSources are only created for presets configured in settings. Old device-stored presets no longer appear in HomeKit

## v1.13.8 - v1.13.9
- **Child Bridge note** - README explains that the Child Bridge must not be added to HomeKit, only individual speaker accessories

## v1.13.5 - v1.13.6
- **Track names on display** - DIDL-Lite metadata sends station/track names to the Bose display
- **English + German README** - README.md in English, README.de.md in German

## v1.13.3 - v1.13.4
- **Preset switching fix** - NAS playlist is cleared when switching to radio, preventing auto-next-track from overriding
- **Hardware button timing** - 1.5s delay after button press before DLNA command, so first press works reliably

## v1.13.0 - v1.13.2
- **Hardware buttons restored** - Physical preset buttons 1-6 work again via WebSocket `nowSelectionUpdated` interception + DLNA playback. No DNS redirects or external servers needed
- **NAS album playback** - Full albums with auto-next-track via WebSocket STOP_STATE detection

## v1.12.0 - v1.12.3
- **Radio streaming after cloud shutdown** - Internet radio via DLNA `SetAVTransportURI` on port 8091 (replaces discontinued Bose Cloud)
- **HTTPS to HTTP** - HTTPS URLs auto-converted (Bose doesn't support HTTPS)
- **NAS/DLNA after cloud shutdown** - NAS presets resolve DLNA ObjectID to direct media URL via UPnP browse

## v1.11.0 - v1.11.5
- **MAC-based device identification** - Devices identified by MAC address (`deviceID`)
- **HomeKit UUID from MAC** - UUID stays stable across IP changes
- **Auto-save config** - Changed IPs written back to `config.json`
- **Hidden empty presets** - Unconfigured slots not visible in HomeKit
- **Device presets ignored** - Only config presets shown

## v1.9.2 - v1.10.0
- **Retry offline devices** - Retry every 30 seconds
- **WebSocket reconnect refresh** - HomeKit always shows current status
- **mDNS discovery** - Always runs, independent of `autoDiscover`
- **IP remapping** - IPs resolved via mDNS + MAC at startup

## v1.9.1
- NAS/DLNA support with browser wizard in Homebridge UI

## v1.8.6
- Initial release
