# @capgo/capacitor-ffmpeg

Re-encode videos and convert images on the device from your Capacitor app, with FFmpeg-based native code. Shrink uploads and normalize media formats without a server.

<a href="https://capgo.app/?ref=plugin_ffmpeg"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-ffmpeg" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_ffmpeg">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_ffmpeg) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-ffmpeg` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-ffmpeg to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_ffmpeg) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_ffmpeg)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-ffmpeg/main/assets/github-social-preview.png" alt="@capgo/capacitor-ffmpeg for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Video re-encode**: `reencodeVideo()` queues a job and reports `progress` events.
- **Image conversion**: `convertImage()` converts a still image to another format.
- **Audio conversion**: `convertAudio()` where the platform supports it.
- **Capability matrix**: `getCapabilities()` tells you which operations the current platform supports.
- **Platforms**: iOS and Android. iOS uses AVFoundation with a native FFmpeg core, Android uses FFmpegKit and Media3. Not available on web. The feature set is intentionally smaller than upstream FFmpeg.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/ffmpeg/

Project roadmap: [ROADMAP.md](./ROADMAP.md)
Feature matrix: [FEATURE_MATRIX.md](./FEATURE_MATRIX.md)
Fixture strategy: [test/fixtures/README.md](./test/fixtures/README.md)
Test inventory: [test/TEST_INVENTORY.md](./test/TEST_INVENTORY.md)

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand  |
| v6.\*.\*       | v6.\*.\*                | ❌         |
| v5.\*.\*       | v5.\*.\*                | ❌         |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-ffmpeg` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-ffmpeg@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-ffmpeg` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
bun add @capgo/capacitor-ffmpeg
bunx cap sync
```

## Supported today

| Capability         | iOS             | Android         | Web | Notes                                                                                                                  |
| ------------------ | --------------- | --------------- | --- | ---------------------------------------------------------------------------------------------------------------------- |
| `getCapabilities`  | ✅              | ✅              | ✅  | Returns the runtime capability matrix so apps can check what is actually usable on the current platform.               |
| `getPluginVersion` | ✅              | ✅              | ✅  | Returns a `{ version }` payload on every platform; use `getCapabilities().platform` for platform detection.            |
| `reencodeVideo`    | ⚠️ Experimental | ⚠️ Experimental | ❌  | iOS and Android accept a queued job and report lifecycle via `progress`; web rejects with `UNIMPLEMENTED`.             |
| `convertImage`     | ✅              | ✅              | ❌  | iOS converts still images to `jpeg` or `png`; Android converts to `webp`, `jpeg`, or `png`; web rejects.               |
| `convertAudio`     | ✅              | ✅              | ❌  | iOS converts audio to `m4a` and `wav`; Android converts to `m4a`, `mp3`, `wav`, `ogg`, `aac`, and `flac`; web rejects. |

## Platform status

| Platform | Status                        | Notes                                                                                                                    |
| -------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| iOS      | Early implementation          | Current reference platform for media work.                                                                               |
| Android  | Partial native implementation | `convertImage`, `convertAudio`, and `reencodeVideo` are native; broader FFmpeg media engine parity is still in progress. |
| Web      | Stub only                     | Media operations are intentionally unsupported right now.                                                                |

## API

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Looking for a smaller, single-purpose plugin?

If you only need one isolated capability from this plugin without the full feature set:

- [`@capgo/capacitor-file-compressor`](https://github.com/Cap-go/capacitor-file-compressor) ([docs](https://capgo.app/docs/plugins/file-compressor/)) — Focused alternative if you only need Client-side image format conversion & compression (JPEG, PNG, WebP, HEIF). Uses lightweight OS-native image encoders across iOS, Android, and Web (with aspect-preserving resizing and quality control) without adding heavy FFmpeg native binaries to app size.
- [`@capgo/capacitor-video-thumbnails`](https://github.com/Cap-go/capacitor-video-thumbnails) ([docs](https://capgo.app/docs/plugins/video-thumbnails/)) — Focused alternative if you only need Extracting thumbnail frames from video files at specific timestamps. Tiny OS-native thumbnail extractor (`AVAssetImageGenerator` / `MediaMetadataRetriever`) supporting both local files and authenticated remote URLs without bundling FFmpeg.

### Complementary Capgo plugins

- [`@capgo/capacitor-video-player`](https://github.com/Cap-go/capacitor-video-player) ([docs](https://capgo.app/docs/plugins/video-player/)) — General-purpose native video player (local files, MP4, HLS) on iOS, Android, and Web. Pairs with `capacitor-video-thumbnails` for video previews; for platform-specific players see `capacitor-mux-player`, `capacitor-ivs-player`, `capacitor-jw-player`, and `capacitor-youtube-player`.

<!-- capgo-related-plugins:end -->

<docgen-index>

* [`getCapabilities()`](#getcapabilities)
* [`reencodeVideo(...)`](#reencodevideo)
* [`convertImage(...)`](#convertimage)
* [`convertAudio(...)`](#convertaudio)
* [`addListener('progress', ...)`](#addlistenerprogress-)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### getCapabilities()

```typescript
getCapabilities() => Promise<FFmpegCapabilitiesResult>
```

Return the machine-readable capability matrix for the current platform.

**Returns:** <code>Promise&lt;<a href="#ffmpegcapabilitiesresult">FFmpegCapabilitiesResult</a>&gt;</code>

--------------------


### reencodeVideo(...)

```typescript
reencodeVideo(options: ReencodeVideoOptions) => Promise<FFmpegAcceptedJob>
```

Queue a video re-encode job.

On iOS, the returned promise resolves when the native layer accepts the job.
Final success or failure is delivered through the `progress` listener.

Android accepts a queued job and reports lifecycle via `progress`.
Web currently rejects with `UNIMPLEMENTED`.

| Param         | Type                                                                  |
| ------------- | --------------------------------------------------------------------- |
| **`options`** | <code><a href="#reencodevideooptions">ReencodeVideoOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#ffmpegacceptedjob">FFmpegAcceptedJob</a>&gt;</code>

--------------------


### convertImage(...)

```typescript
convertImage(options: ConvertImageOptions) => Promise<ConvertImageResult>
```

Convert a still image into another format.

iOS currently supports `jpeg` and `png`.
Android currently supports `webp`, `jpeg`, and `png`.
Web currently rejects with `UNIMPLEMENTED`.

| Param         | Type                                                                |
| ------------- | ------------------------------------------------------------------- |
| **`options`** | <code><a href="#convertimageoptions">ConvertImageOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#convertimageresult">ConvertImageResult</a>&gt;</code>

--------------------


### convertAudio(...)

```typescript
convertAudio(options: ConvertAudioOptions) => Promise<ConvertAudioResult>
```

Convert audio into another container or codec.

iOS currently supports `m4a` and `wav`.
Android supports `m4a`, `mp3`, `wav`, `ogg`, `aac`, and `flac`.
Web currently rejects with `UNIMPLEMENTED`.

| Param         | Type                                                                |
| ------------- | ------------------------------------------------------------------- |
| **`options`** | <code><a href="#convertaudiooptions">ConvertAudioOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#convertaudioresult">ConvertAudioResult</a>&gt;</code>

--------------------


### addListener('progress', ...)

```typescript
addListener(eventName: 'progress', listenerFunc: (event: FFmpegProgressEvent) => void) => Promise<PluginListenerHandle>
```

Listen for media job progress.

| Param              | Type                                                                                    |
| ------------------ | --------------------------------------------------------------------------------------- |
| **`eventName`**    | <code>'progress'</code>                                                                 |
| **`listenerFunc`** | <code>(event: <a href="#ffmpegprogressevent">FFmpegProgressEvent</a>) =&gt; void</code> |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<PluginVersionResult>
```

Get the plugin package version reported by the current platform implementation.

**Returns:** <code>Promise&lt;<a href="#pluginversionresult">PluginVersionResult</a>&gt;</code>

--------------------


### Interfaces


#### FFmpegCapabilitiesResult

| Prop           | Type                                                                              |
| -------------- | --------------------------------------------------------------------------------- |
| **`platform`** | <code>string</code>                                                               |
| **`features`** | <code><a href="#ffmpegcapabilitiesfeatures">FFmpegCapabilitiesFeatures</a></code> |


#### FFmpegCapabilitiesFeatures

| Prop                    | Type                                                          |
| ----------------------- | ------------------------------------------------------------- |
| **`getPluginVersion`**  | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`getCapabilities`**   | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`reencodeVideo`**     | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`convertImage`**      | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`convertAudio`**      | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`progressEvents`**    | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`probeMedia`**        | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`generateThumbnail`** | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`extractAudio`**      | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`remux`**             | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |
| **`trim`**              | <code><a href="#ffmpegcapability">FFmpegCapability</a></code> |


#### FFmpegCapability

| Prop         | Type                                                                      |
| ------------ | ------------------------------------------------------------------------- |
| **`status`** | <code><a href="#ffmpegcapabilitystatus">FFmpegCapabilityStatus</a></code> |
| **`reason`** | <code>string</code>                                                       |


#### FFmpegAcceptedJob

| Prop         | Type                  |
| ------------ | --------------------- |
| **`jobId`**  | <code>string</code>   |
| **`status`** | <code>'queued'</code> |


#### ReencodeVideoOptions

| Prop             | Type                |
| ---------------- | ------------------- |
| **`inputPath`**  | <code>string</code> |
| **`outputPath`** | <code>string</code> |
| **`width`**      | <code>number</code> |
| **`height`**     | <code>number</code> |
| **`bitrate`**    | <code>number</code> |


#### ConvertImageResult

| Prop             | Type                                                            |
| ---------------- | --------------------------------------------------------------- |
| **`outputPath`** | <code>string</code>                                             |
| **`format`**     | <code><a href="#imageoutputformat">ImageOutputFormat</a></code> |


#### ConvertImageOptions

| Prop             | Type                                                            | Description                                                                                               |
| ---------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **`inputPath`**  | <code>string</code>                                             |                                                                                                           |
| **`outputPath`** | <code>string</code>                                             |                                                                                                           |
| **`format`**     | <code><a href="#imageoutputformat">ImageOutputFormat</a></code> |                                                                                                           |
| **`quality`**    | <code>number</code>                                             | Compression quality in the inclusive range `0.0..1.0`. Native platforms reject values outside that range. |


#### ConvertAudioResult

| Prop             | Type                                                            |
| ---------------- | --------------------------------------------------------------- |
| **`outputPath`** | <code>string</code>                                             |
| **`format`**     | <code><a href="#audiooutputformat">AudioOutputFormat</a></code> |


#### ConvertAudioOptions

| Prop             | Type                                                            | Description                                                                                     |
| ---------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **`inputPath`**  | <code>string</code>                                             |                                                                                                 |
| **`outputPath`** | <code>string</code>                                             |                                                                                                 |
| **`format`**     | <code><a href="#audiooutputformat">AudioOutputFormat</a></code> |                                                                                                 |
| **`bitrate`**    | <code>number</code>                                             | Target audio bitrate in bits per second. Ignored for lossless outputs such as `wav` and `flac`. |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


#### FFmpegProgressEvent

| Prop             | Type                                                                | Description                                                                      |
| ---------------- | ------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **`jobId`**      | <code>string</code>                                                 |                                                                                  |
| **`progress`**   | <code>number</code>                                                 | Normalized progress as a floating-point value in the inclusive range `0.0..1.0`. |
| **`state`**      | <code><a href="#ffmpegprogressstate">FFmpegProgressState</a></code> |                                                                                  |
| **`message`**    | <code>string</code>                                                 |                                                                                  |
| **`outputPath`** | <code>string</code>                                                 |                                                                                  |
| **`fileId`**     | <code>string</code>                                                 | Legacy alias kept for compatibility while callers migrate to `jobId`.            |


#### PluginVersionResult

| Prop          | Type                |
| ------------- | ------------------- |
| **`version`** | <code>string</code> |


### Type Aliases


#### FFmpegCapabilityStatus

<code>'available' | 'experimental' | 'unimplemented' | 'unavailable'</code>


#### ImageOutputFormat

<code>'webp' | 'jpeg' | 'png'</code>


#### AudioOutputFormat

<code>'m4a' | 'mp3' | 'wav' | 'ogg' | 'aac' | 'flac'</code>


#### FFmpegProgressState

<code>'running' | 'completed' | 'failed'</code>

</docgen-api>
