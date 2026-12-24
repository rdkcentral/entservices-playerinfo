# Spec Delta

## Purpose

The PlayerInfo Thunder plugin (callsign `org.rdk.PlayerInfo`) reports the media playback capabilities of the device (supported audio/video codecs, current playback resolution, audio equivalence) and exposes Dolby audio output information and controls to JSON-RPC and HTTP clients.

## ADDED Requirements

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
