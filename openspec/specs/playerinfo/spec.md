# playerinfo Specification

## Purpose

The PlayerInfo Thunder plugin (callsign `org.rdk.PlayerInfo`) reports the media playback capabilities of the device (supported audio/video codecs, current playback resolution, audio equivalence) and exposes Dolby audio output information and controls to JSON-RPC and HTTP clients.

## Overview
The PlayerInfo plugin reports device media playback capabilities and Dolby audio output state/controls (see Purpose above, which OpenSpec requires under that heading). It is provided in two platform variants, GStreamer and DeviceSettings.

## Description
PlayerInfo is a Thunder (WPEFramework) plugin with callsign `org.rdk.PlayerInfo`. It serves audio/video codec support, playback resolution, audio equivalence and Dolby output information over JSON-RPC and a legacy HTTP GET endpoint. The spec documents existing behavior of the plugin; no behavior change was introduced when it was created. The GStreamer variant derives codec support from installed GStreamer decoders; the DeviceSettings variant additionally queries the DeviceSettings plugin for resolution, audio equivalence, Atmos and sound mode information.

## Requirements

### Requirement: Plugin activation
The plugin SHALL load its platform implementation and register its JSON-RPC interfaces during activation. Activation SHALL fail with a descriptive message when the implementation cannot be created or when the audio or video codec list cannot be obtained.

#### Scenario: Successful activation
- **WHEN** the plugin is activated and the platform implementation provides both audio and video codec lists
- **THEN** activation succeeds with an empty error message and the player properties are served over JSON-RPC

#### Scenario: Implementation cannot be instantiated
- **WHEN** the platform implementation cannot be created within the startup timeout
- **THEN** activation fails with the message "PlayerInfo could not be instantiated."

#### Scenario: Audio codecs unavailable
- **WHEN** the implementation cannot provide an audio codec list
- **THEN** activation fails with the message "PlayerInfo Audio Codecs not be Loaded."

#### Scenario: Video codecs unavailable
- **WHEN** the implementation provides audio codecs but cannot provide a video codec list
- **THEN** activation fails with the message "PlayerInfo Video Codecs not be Loaded."

#### Scenario: Cleanup after failed activation
- **WHEN** activation fails after resources were acquired
- **THEN** all acquired resources are released as during deactivation

### Requirement: Deactivation and implementation failure
The plugin SHALL release the codec lists, Dolby output, notification registrations, JSON-RPC registrations and the implementation connection on deactivation. It SHALL deactivate itself when its implementation process terminates unexpectedly.

#### Scenario: Normal deactivation
- **WHEN** the plugin is deactivated
- **THEN** its JSON-RPC methods are unregistered and the implementation process is released and, if still alive, terminated

#### Scenario: Implementation process terminates
- **WHEN** the connection to the implementation process is lost while the plugin is active
- **THEN** the plugin is deactivated with a failure reason, on a worker thread separate from the notifying thread

### Requirement: Audio and video codec properties
The plugin SHALL expose read-only `audioCodecs` and `videoCodecs` JSON-RPC properties listing the codecs the platform can decode. Codec support SHALL be determined once at implementation start-up from the installed GStreamer decoders and parsers.

#### Scenario: Audio codecs query
- **WHEN** a client reads `org.rdk.PlayerInfo.audioCodecs`
- **THEN** the response is an array of codec names drawn from AUDIO_UNDEFINED, AUDIO_AAC, AUDIO_AC3, AUDIO_AC3_PLUS, AUDIO_DTS, AUDIO_MPEG1, AUDIO_MPEG2, AUDIO_MPEG3, AUDIO_MPEG4, AUDIO_OPUS, AUDIO_VORBIS_OGG, AUDIO_WAV

#### Scenario: Video codecs query
- **WHEN** a client reads `org.rdk.PlayerInfo.videoCodecs`
- **THEN** the response is an array of codec names drawn from VIDEO_UNDEFINED, VIDEO_H263, VIDEO_H264, VIDEO_H265, VIDEO_H265_10, VIDEO_MPEG, VIDEO_MPEG2, VIDEO_MPEG4, VIDEO_VP8, VIDEO_VP9, VIDEO_VP10, VIDEO_AV1

#### Scenario: Codec without a decoder
- **WHEN** no GStreamer decoder (or parser feeding a decoder) exists for a codec
- **THEN** that codec is not listed

#### Scenario: Properties are read-only
- **WHEN** a client attempts to set `audioCodecs`, `videoCodecs`, `resolution` or `isAudioEquivalenceEnabled`
- **THEN** the request fails because only a getter is registered for these properties

#### Scenario: Audio codecs probed
- **WHEN** the implementation starts (either variant)
- **THEN** AUDIO_MPEG1, AUDIO_MPEG2, AUDIO_MPEG4, AUDIO_MPEG3, AUDIO_AAC, AUDIO_AC3, AUDIO_AC3_PLUS, AUDIO_OPUS, AUDIO_DTS, AUDIO_VORBIS_OGG and AUDIO_WAV are the only audio codecs probed, so AUDIO_UNDEFINED is never listed

#### Scenario: Video codecs probed by variant
- **WHEN** the implementation starts
- **THEN** the DeviceSettings variant probes VIDEO_H263, VIDEO_H264, VIDEO_H265, VIDEO_MPEG, VIDEO_MPEG2, VIDEO_MPEG4, VIDEO_VP8, VIDEO_VP9, VIDEO_VP10 and VIDEO_AV1, and the GStreamer variant probes VIDEO_H263, VIDEO_H264, VIDEO_H265, VIDEO_MPEG, VIDEO_VP8, VIDEO_VP9 and VIDEO_VP10; VIDEO_UNDEFINED and VIDEO_H265_10 are never listed

### Requirement: Playback resolution property
The plugin SHALL expose a read-only `resolution` JSON-RPC property returning the current video playback resolution as a `RESOLUTION_*` value (for example RESOLUTION_1080P, RESOLUTION_2160P60). It SHALL return RESOLUTION_UNKNOWN when the resolution cannot be determined.

#### Scenario: DeviceSettings variant resolves current resolution
- **WHEN** the DeviceSettings variant is active and the default video port (HDMI0 preferred, otherwise first available) reports a resolution
- **THEN** the response is the matching `RESOLUTION_*` value, matched by resolution name (e.g. "1080p60"), then by name without frame-rate suffix, then by pixel dimensions (e.g. "1920x1080"), then by pixel resolution and interlace flag

#### Scenario: DeviceSettings unavailable
- **WHEN** the DeviceSettings plugin is not active or the video port configuration is not loaded
- **THEN** the call succeeds with RESOLUTION_UNKNOWN

#### Scenario: GStreamer variant
- **WHEN** the GStreamer variant is active
- **THEN** the call succeeds and no resolution is reported

### Requirement: Audio equivalence property
The plugin SHALL expose a read-only `isAudioEquivalenceEnabled` JSON-RPC property returning whether loudness equivalence is enabled on the active audio output. The call SHALL succeed with `false` when the state cannot be determined.

#### Scenario: HDMI output present
- **WHEN** the DeviceSettings variant is active, an HDMI audio output exists and HDMI0 is enabled
- **THEN** the result is the loudness equivalence setting of HDMI0

#### Scenario: HDMI output absent
- **WHEN** the DeviceSettings variant is active and no HDMI audio output exists
- **THEN** the result is the loudness equivalence setting of SPEAKER0

#### Scenario: HDMI0 disabled or DeviceSettings unavailable
- **WHEN** HDMI0 is not enabled, or the DeviceSettings audio interface is unavailable
- **THEN** the result is `false`

#### Scenario: GStreamer variant
- **WHEN** the GStreamer variant is active
- **THEN** the call succeeds and no equivalence state is reported

### Requirement: Legacy HTTP codec endpoint
The plugin SHALL answer HTTP GET requests on its web prefix with a JSON document listing the supported audio and video codecs in members named `audio` and `video`. It SHALL reject any other HTTP verb with status 400.

#### Scenario: GET request
- **WHEN** a client sends HTTP GET to the plugin's web prefix
- **THEN** the response is 200 "OK" with a JSON body whose `audio` and `video` members are the audio and video codec lists

#### Scenario: Unsupported verb
- **WHEN** a client sends a non-GET request (for example POST)
- **THEN** the response is 400 with message "Unsupported request for the [PlayerInfo] service."

### Requirement: Dolby output availability
The plugin SHALL expose the Dolby output JSON-RPC interface only when the platform implementation provides Dolby output. Absence of Dolby output SHALL NOT prevent activation or the codec, resolution and audio equivalence properties.

#### Scenario: Dolby output provided
- **WHEN** the implementation provides Dolby output
- **THEN** the `dolby_*` properties and the `dolby_audiomodechanged` notification are registered

#### Scenario: Dolby output not provided
- **WHEN** the implementation does not provide Dolby output
- **THEN** activation still succeeds, a startup log entry notes that Dolby output switching is unavailable, and no `dolby_*` methods are registered

### Requirement: Dolby sound mode property
The plugin SHALL expose a read-only `dolby_soundmode` property returning one of UNKNOWN, MONO, STEREO, SURROUND, PASSTHRU, DOLBYDIGITAL, DOLBYDIGITALPLUS, SOUNDMODE_AUTO.

#### Scenario: DeviceSettings port selection
- **WHEN** the DeviceSettings variant is active
- **THEN** the mode is taken from the first port, in priority order HDMI_ARC, HDMI, SPEAKER, SPDIF, HEADPHONE, that is enabled and connected

#### Scenario: Auto mode on ARC or SPDIF
- **WHEN** the selected port is HDMI_ARC or SPDIF and its stereo auto setting is on
- **THEN** the mode is SOUNDMODE_AUTO

#### Scenario: No eligible port
- **WHEN** no enabled and connected port exists, or DeviceSettings is unavailable
- **THEN** the call succeeds with UNKNOWN

#### Scenario: Unsupported on GStreamer Dolby build
- **WHEN** the GStreamer variant with Dolby support is active
- **THEN** the call fails with an unavailable error

### Requirement: Dolby Atmos metadata property
The plugin SHALL expose a read-only `dolby_atmosmetadata` property returning `supported` as true only when the connected sink reports Dolby Atmos metadata capability.

#### Scenario: TV profile with ARC enabled
- **WHEN** the DeviceSettings variant runs on a TV profile and HDMI_ARC0 is enabled per DisplaySettings
- **THEN** `supported` reflects the Atmos capability of HDMI_ARC0

#### Scenario: TV profile without ARC
- **WHEN** the DeviceSettings variant runs on a TV profile and ARC is not enabled
- **THEN** `supported` reflects the Atmos capability of the TV panel sink

#### Scenario: STB profile
- **WHEN** the DeviceSettings variant runs on a non-TV profile
- **THEN** `supported` reflects the Atmos capability of HDMI0 when connected, otherwise of the host sink

#### Scenario: DeviceSettings unavailable
- **WHEN** the DeviceSettings audio interface is unavailable
- **THEN** the call succeeds with `supported` false

### Requirement: Dolby Atmos output control
The plugin SHALL expose a write-only `dolby_enableatmosoutput` property accepting a boolean `enable` to turn Atmos output on or off.

#### Scenario: HDMI present and enabled
- **WHEN** the DeviceSettings variant is active, HDMI audio output exists, HDMI0 is enabled, and a client sets `enable`
- **THEN** Atmos output mode of HDMI0 is set to the requested value

#### Scenario: HDMI absent
- **WHEN** no HDMI audio output exists
- **THEN** the setting is applied to the first available audio port

#### Scenario: HDMI present but disabled
- **WHEN** HDMI0 exists but is not enabled
- **THEN** no change is applied and the call still succeeds

#### Scenario: Unsupported on GStreamer Dolby build
- **WHEN** the GStreamer variant with Dolby support is active
- **THEN** the call fails with an unavailable error

### Requirement: Dolby mode property
The plugin SHALL expose a read/write `dolby_mode` property with values DIGITAL_PCM, DIGITAL_PLUS, DIGITAL_AC3, AUTO, DIGITAL_PASSTHROUGH, MS12.

#### Scenario: GStreamer variant with Dolby support
- **WHEN** a client gets or sets `dolby_mode`
- **THEN** the value is read from or applied to the audio output device, failing with an illegal-state error if the device cannot be initialized and a general error if the value cannot be mapped or set

#### Scenario: DeviceSettings variant
- **WHEN** a client gets or sets `dolby_mode`
- **THEN** the call fails with a general error

### Requirement: Dolby audio mode change notification
The plugin SHALL broadcast a `dolby_audiomodechanged` JSON-RPC notification with parameters `mode` (a sound mode value) and `enabled` (boolean) when the platform reports an audio mode change.

#### Scenario: DeviceSettings audio mode event
- **WHEN** the DeviceSettings audio plugin signals a stereo mode change
- **THEN** observers receive `dolby_audiomodechanged` with the mapped sound mode (MONO, STEREO, SURROUND, PASSTHRU, DOLBYDIGITAL, DOLBYDIGITALPLUS, or UNKNOWN for unmapped modes) and `enabled` true

#### Scenario: DeviceSettings re-activation
- **WHEN** the DeviceSettings plugin activates or re-activates after the PlayerInfo implementation is running
- **THEN** the plugin (re-)subscribes to audio mode events

### Requirement: Platform implementation selection
The build SHALL select exactly one platform implementation: DeviceSettings when `USE_DEVICESETTINGS` is set, otherwise GStreamer. Optional Dolby output SHALL be built only for the GStreamer implementation when `DOLBY_SUPPORT` is enabled (default OFF). GStreamer SHALL be required in all cases.

#### Scenario: DeviceSettings build
- **WHEN** `USE_DEVICESETTINGS` is set
- **THEN** resolution, audio equivalence, Dolby properties and audio mode notifications are provided through DeviceSettings

#### Scenario: GStreamer build without Dolby
- **WHEN** `USE_DEVICESETTINGS` is unset and `DOLBY_SUPPORT` is OFF
- **THEN** only codec properties are functional

#### Scenario: GStreamer build with Dolby
- **WHEN** `USE_DEVICESETTINGS` is unset and `DOLBY_SUPPORT` is ON
- **THEN** Dolby mode is served by the audio output device library

### Requirement: Plugin configuration
The plugin SHALL install as `libWPEFrameworkPlayerInfo.so` with callsign `org.rdk.PlayerInfo`. Autostart SHALL default to true, startup order SHALL be configurable and unset by default, and the process mode SHALL default to "Off" and be configurable.

#### Scenario: Default configuration
- **WHEN** the plugin is built with default options
- **THEN** its generated configuration has autostart "true", no startup order, and root mode "Off"

#### Scenario: Overridden configuration
- **WHEN** `PLUGIN_PLAYERINFO_AUTOSTART`, `PLUGIN_PLAYERINFO_STARTUPORDER` or `PLUGIN_PLAYERINFO_MODE` is set at build time
- **THEN** the generated configuration uses the given values

### Requirement: Version identification
The plugin SHALL register with Thunder under a Major.Minor.Patch API version, currently 1.0.8, and report it through Thunder plugin metadata.

#### Scenario: Metadata query
- **WHEN** Thunder loads the plugin library
- **THEN** the plugin metadata reports version 1.0.8

### Requirement: Local and time-bounded dependency access
The plugin SHALL wait at most 2000 ms for its implementation to be instantiated, and SHALL call the DisplaySettings JSON-RPC service only over the loopback address 127.0.0.1:9998 with a 2000 ms timeout.

#### Scenario: Implementation instantiation times out
- **WHEN** the implementation is not instantiated within 2000 ms
- **THEN** activation fails with the message "PlayerInfo could not be instantiated."

#### Scenario: DisplaySettings call fails
- **WHEN** the `getEnableAudioPort` call for HDMI_ARC0 fails or times out on a TV profile
- **THEN** ARC is treated as not enabled and the Atmos capability of the TV panel sink is reported

#### Scenario: Unknown device profile
- **WHEN** `/etc/device.properties` is missing or has no recognizable `RDK_PROFILE`
- **THEN** the non-TV (STB) Atmos logic is used

### Requirement: L2 test codec methods
When built with `RDK_SERVICE_L2_TEST`, the plugin SHALL additionally register JSON-RPC methods `audiocodecs` and `videocodecs` that return an object with a single `audiocodecs` or `videocodecs` string-array member. These methods SHALL NOT exist in other builds.

#### Scenario: Codecs available
- **WHEN** an L2-test build receives `audiocodecs` or `videocodecs`
- **THEN** the response contains the named codec strings, omitting any codec whose name is empty

#### Scenario: Codecs unavailable
- **WHEN** codec lists are not loaded
- **THEN** the call fails with an unavailable error and the response carries an `error` message

#### Scenario: Non-test build
- **WHEN** the plugin is built without `RDK_SERVICE_L2_TEST`
- **THEN** only the standard property methods are registered

## Architecture / Design
- The plugin layer (`PlayerInfo`) runs in the Thunder process and loads a platform implementation (`PlayerInfoImplementation`) through the Thunder root mechanism (default mode "Off", configurable to out-of-process).
- One platform implementation is compiled in: DeviceSettings (COM-RPC link to the DeviceSettings plugin) or GStreamer (optionally with a Dolby output library).
- Dolby output is an optional interface of the implementation; the plugin registers its JSON-RPC and notification only when present.

```
  JSON-RPC / HTTP clients                      Thunder (PluginHost)
            |                                        ^
            v                                        | remote connection lost
+--------------------------------------+             |
| PlayerInfo (plugin layer)            |-------------+
|  IPlugin / IWeb / JSONRPC            |  Notification
|  DolbyNotification (audio mode)      |
+------------------+-------------------+
                   | Root<IPlayerProperties>, 2000 ms
                   v
+--------------------------------------+
| PlayerInfoImplementation (one build) |
+---------+-----------------+----------+
          |                 |
  DeviceSettings variant   GStreamer variant
          |                 |
          v                 v
  DeviceSettings plugin   GStreamer registry (codecs)
  (audio, video port,     [+ Dolby output library
   COM-RPC) + GStreamer     when DOLBY_SUPPORT]
  registry (codecs)
  DisplaySettings JSON-RPC
  (TV, loopback)
```

| Component | Responsibility | Code |
| :-- | :-- | :-- |
| Plugin layer | lifecycle, JSON-RPC, HTTP | plugin/PlayerInfo.h, plugin/PlayerInfo.cpp |
| Remote connection sink | deactivate plugin when implementation dies | `PlayerInfo::Notification` |
| Dolby notification sink | forward audio mode changes to JSON-RPC | `PlayerInfo::DolbyNotification` |
| DeviceSettings implementation | codecs, resolution, audio equivalence, Dolby | plugin/DeviceSettings/PlatformImplementation.cpp |
| DeviceSettings audio sink | receives DS audio mode events | `DSAudioNotification` |
| GStreamer implementation | codecs only | plugin/GStreamer/PlatformImplementation.cpp |
| Dolby output library | Dolby mode (GStreamer + DOLBY_SUPPORT) | plugin/Dolby/ |
| Profile helper | TV vs STB detection | helpers/UtilsSearchRDKProfile.h |

## External Interfaces
- JSON-RPC (callsign `org.rdk.PlayerInfo`): properties `audioCodecs`, `videoCodecs`, `resolution`, `isAudioEquivalenceEnabled`, `dolby_atmosmetadata`, `dolby_enableatmosoutput`, `dolby_mode`, `dolby_soundmode`; notification `dolby_audiomodechanged`.
- HTTP: GET on the plugin web prefix returns `{"audio": [...], "video": [...]}` (arrays of codec names); other verbs return 400.
- Consumed: DeviceSettings audio and video-port interfaces (DeviceSettings variant), DisplaySettings `getEnableAudioPort` JSON-RPC (TV profile), GStreamer registry.

| Interface | Access | Input | Output |
| :-- | :-- | :-- | :-- |
| `audioCodecs` | read | none | array of string (AUDIO_*) |
| `videoCodecs` | read | none | array of string (VIDEO_*) |
| `resolution` | read | none | `res`: string (RESOLUTION_*) |
| `isAudioEquivalenceEnabled` | read | none | `ae`: bool |
| `dolby_atmosmetadata` | read | none | `supported`: bool |
| `dolby_enableatmosoutput` | write | `enable`: bool | none |
| `dolby_mode` | read/write | `mode`: string (DIGITAL_PCM, DIGITAL_PLUS, DIGITAL_AC3, AUTO, DIGITAL_PASSTHROUGH, MS12) | `mode`: string |
| `dolby_soundmode` | read | none | `mode`: string (SoundModes) |
| `dolby_audiomodechanged` | notification | none | `mode`: string, `enabled`: bool |
| HTTP GET | read | none | `audio`: array, `video`: array |

Request/response examples for every JSON-RPC property are in the generated PlayerInfo.md.

## Performance
- Codec discovery runs once when the implementation starts; codec queries only iterate the cached list.
- DeviceSettings port handles and configuration are loaded once and cached; per-call work is limited to the DeviceSettings interface calls needed for the request.
- Measurable limits defined by the spec: implementation instantiation ≤ 2000 ms and DisplaySettings call timeout 2000 ms (see requirement "Local and time-bounded dependency access").
- No latency or throughput targets are specified and no performance tests exist (see Open Queries).

## Security
Threat analysis (derived from the current behavior):

| Threat | Mitigation in this plugin |
| :-- | :-- |
| Unauthorized state change | Only `dolby_enableatmosoutput` and `dolby_mode` change state; HTTP is GET-only (other verbs get 400); read-only properties have no setters. Access control to JSON-RPC is left to the Thunder framework. |
| Spoofed or remote DisplaySettings service | DisplaySettings JSON-RPC is called only through loopback 127.0.0.1:9998. |
| Malformed `/etc/device.properties` | read line by line into a fixed 256-byte buffer; missing or unknown profile falls back to the STB logic. |
| Hung dependency (DoS) | instantiation and DisplaySettings calls time out after 2000 ms; loss of the implementation process deactivates the plugin. |
| Information disclosure | only device media capability data is exposed; no user data. |

Security requirements are the requirements "Legacy HTTP codec endpoint", "Local and time-bounded dependency access" and "Deactivation and implementation failure". Validation: L1 test `ProcessMethodTest_1` verifies the 400 response for a non-GET request; the other mitigations have no automated test.

## Versioning & Compatibility
- Scheme: Major.Minor.Patch, applied to four separate identities that are not expected to match: (1) the plugin API version set in `plugin/PlayerInfo.cpp` and reported through Thunder metadata (currently 1.0.8); (2) the JSON-RPC interface version registered with Thunder by the generated `JPlayerProperties` bindings (1.0.0, also shown in PlayerInfo.md); (3) repository release tags recorded in CHANGELOG.md by auto-changelog (currently 2.0.1); (4) the CMake `project_version` (1.0.0).
- Change control: the `update-changelog-and-api-version` workflow fails pushes and pull requests to `main` and `release/**` that change plugin sources without modifying CHANGELOG.md.
- Compatibility: callsign `org.rdk.PlayerInfo`, the JSON-RPC property and notification names and the HTTP response shape are listed under External Interfaces; the DeviceSettings and GStreamer variants differ as stated in the requirements. CI pins the entservices-apis interface version in the L1/L2 workflows. No formal backward-compatibility guarantee is stated.
- Migration: CHANGELOG.md 2.0.0 records the move from libds/IARM communication to COM-RPC with the entservices-devicesettings plugin. No other upgrade path is documented (see Open Queries).

## Conformance Testing & Validation
- L1 unit tests: `Tests/L1Tests/tests/test_PlayerInfo.cpp` (instance, Information, Inbound, Deactivated, Info, Process, Dolby notification, Initialize/Deinitialize).
- L2 tests: `Tests/L2Tests/tests/PlayerInfo_L2Test.cpp` (`AudioCodecs_Test`, `VideoCodecs_Test`), using the L2-test-only `audiocodecs`/`videocodecs` methods.
- Automation: `.github/workflows/L1-tests.yml` builds and runs the L1 tests with gcc and clang, with and without coverage; `.github/workflows/L2-tests.yml` builds and runs the L2 tests. Running instructions are in Tests/README.md.

| Requirement | Automated test |
| :-- | :-- |
| Plugin activation, Deactivation and implementation failure | L1 `Initialize_Test`, `Deinitialize_Test`, `DeactivatedTest` |
| Audio and video codec properties | L1 `InfoMethodTest`; L2 `AudioCodecs_Test`, `VideoCodecs_Test` |
| Legacy HTTP codec endpoint | L1 `ProcessMethodTest_1`, `ProcessMethodTest_2` |
| Dolby audio mode change notification (plugin layer) | L1 `DolbyNotification_Initialize_Test`, `AudioModeChanged_Test` |
| L2 test codec methods | L2 `AudioCodecs_Test`, `VideoCodecs_Test` |
| Playback resolution, audio equivalence, Dolby sound mode, Atmos, Dolby mode, platform selection, plugin configuration, version, dependency access | none |

## Covered Code
- plugin/PlayerInfo.h:
    - PlayerInfo
    - PlayerInfo::Notification::Activated (no-op; only Deactivated is acted on)
    - PlayerInfo::Notification::Deactivated
    - PlayerInfo::DolbyNotification::Initialize
    - PlayerInfo::DolbyNotification::Deinitialize
    - PlayerInfo::DolbyNotification::AudioModeChanged
- plugin/PlayerInfo.cpp:
    - PlayerInfo::Initialize
    - PlayerInfo::Deinitialize
    - PlayerInfo::Information
    - PlayerInfo::Inbound
    - PlayerInfo::Process
    - PlayerInfo::Info
    - PlayerInfo::Deactivated
    - PlayerInfo::get_audiocodecs (RDK_SERVICE_L2_TEST)
    - PlayerInfo::get_videocodecs (RDK_SERVICE_L2_TEST)
- plugin/DeviceSettings/PlatformImplementation.cpp:
    - PlayerInfoImplementation::Configure
    - PlayerInfoImplementation::AudioCodecs
    - PlayerInfoImplementation::VideoCodecs
    - PlayerInfoImplementation::Resolution
    - PlayerInfoImplementation::IsAudioEquivalenceEnabled
    - PlayerInfoImplementation::Register
    - PlayerInfoImplementation::Unregister
    - PlayerInfoImplementation::Mode
    - PlayerInfoImplementation::AtmosMetadata
    - PlayerInfoImplementation::SoundMode
    - PlayerInfoImplementation::EnableAtmosOutput
    - PlayerInfoImplementation::OnDeviceSettingsActivated
    - PlayerInfoImplementation::OnDeviceSettingsDeactivated
    - PlayerInfoImplementation::OnDSAudioModeEvent
    - PlayerInfoImplementation::AudiomodeChanged
    - PlayerInfoImplementation::DsAudioModeToSoundMode
    - PlayerInfoImplementation::UpdateAudioCodecInfo
    - PlayerInfoImplementation::UpdateVideoCodecInfo
    - PlayerInfoImplementation::GstUtils::GstRegistryCheckElementsForMediaTypes
    - PlayerInfoImplementation::GstUtils::GstRegistryGetElementForMediaType
    - PlayerInfoImplementation::DSAudioNotification::OnAudioModeEvent
- plugin/GStreamer/PlatformImplementation.cpp:
    - PlayerInfoImplementation::AudioCodecs
    - PlayerInfoImplementation::VideoCodecs
    - PlayerInfoImplementation::Resolution
    - PlayerInfoImplementation::IsAudioEquivalenceEnabled
    - PlayerInfoImplementation::UpdateAudioCodecInfo
    - PlayerInfoImplementation::UpdateVideoCodecInfo
    - PlayerInfoImplementation::GstUtils::GstRegistryCheckElementsForMediaTypes
    - PlayerInfoImplementation::GstUtils::GstRegistryGetElementForMediaType
- plugin/Dolby/DolbyOutput.cpp:
    - DolbyOutputImplementation::Register
    - DolbyOutputImplementation::Unregister
    - DolbyOutputImplementation::AtmosMetadata
    - DolbyOutputImplementation::SoundMode
    - DolbyOutputImplementation::EnableAtmosOutput
    - DolbyOutputImplementation::Mode
- plugin/Dolby/include/Dolby.h:
    - set_audio_output_type
    - get_audio_output_type
- helpers/UtilsSearchRDKProfile.h:
    - searchRdkProfile
- plugin/CMakeLists.txt:
    - DOLBY_SUPPORT, USE_DEVICESETTINGS, PLUGIN_PLAYERINFO_AUTOSTART, PLUGIN_PLAYERINFO_STARTUPORDER, PLUGIN_PLAYERINFO_MODE
- plugin/PlayerInfo.config:
    - autostart, startuporder, root mode
- plugin/PlayerInfo.conf.in:
    - autostart, startuporder, root mode

---

## Open Queries
- Dolby unavailable: code comment says `dolby_*` endpoints return ERROR_UNAVAILABLE, but the plugin does not register them when Dolby output is absent. Which is intended?
- Method name casing: the generated bindings register `audiocodecs`, `videocodecs`, `resolution` and `isaudioequivalenceenabled` in lower case, while PlayerInfo.md documents camelCase names. Confirm that Thunder matches method names case-insensitively.
- Versioning: which of the four versions should clients rely on, and what compatibility guarantee applies to the JSON-RPC interface?
- Migration: no upgrade path beyond the 2.0.0 CHANGELOG entry is documented.
- Performance: no latency or throughput targets and no performance tests.
- Security: JSON-RPC access control is assumed to be enforced by Thunder; confirm and document. Mitigations other than the HTTP 400 case have no automated test.
- Test gaps: resolution, audio equivalence, sound mode, Atmos, Dolby mode, DeviceSettings and GStreamer implementations have no automated tests.

## References
- openspec/changes/add-playerinfo-spec/proposal.md
- PlayerInfo.md (generated API documentation)
- Tests/README.md

## Change History
- 2026-12-24 - openspec-templater - Restructured to match spec template.
- 2026-12-24 - openspec-coverage follow-up - Covered all orphaned methods; added architecture diagram and component map, interface table, HTTP field names, performance, security, versioning and test traceability content; added requirements "Version identification" and "Local and time-bounded dependency access".
- 2026-12-24 - openspec-coverage follow-up - Documented probed codecs per variant and read-only property behavior from the code and generated bindings; clarified the four version identities and change control; resolved related open queries.
