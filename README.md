# Frontier Audio

An Android prototype for listening for speech, identifying an enrolled speaker and streaming selected audio for transcription.

## Audio path

1. AudioRecord captures 16 kHz mono PCM in 512-sample frames (32 ms).
2. Silero detects speech. The segment assembler retains a short pre-roll so the first syllable survives the transition.
3. Picovoice Eagle checks the enrolled voice. Cartesia handles cloud transcription when configured.

The project targets API 34 and supports API 26 and up. The original test device was a Samsung Galaxy Tab S6 Lite. The idle CPU goal is below 2%. Device measurements depend on the hardware, Android version and service configuration.

## Build a local debug APK

Use JDK 17, Android SDK 34 and the included Gradle wrapper. Set ANDROID_HOME or configure sdk.dir in local.properties. Supply PICOVOICE_ACCESS_KEY in your **user-level** Gradle properties (typically ~/.gradle/gradle.properties). CARTESIA_API_KEY is optional for local testing. The Gradle environment variables ORG_GRADLE_PROJECT_PICOVOICE_ACCESS_KEY and ORG_GRADLE_PROJECT_CARTESIA_API_KEY also work.

Run `./gradlew :app:assembleDebug`, then `./gradlew :app:installDebug` on an authorized test device. Open the app and grant the microphone and notification permissions when prompted.

## Privacy and limitations

Use test keys only. BuildConfig values can be recovered from an APK. Keep builds containing credentials private. Cloud transcription sends audio to a provider. Test with consenting speakers and keep recordings, traces and logs out of version control.

## Runtime Behavior

- `HeartbeatService` runs as a foreground service (`START_STICKY`) with no explicit wake locks—the FGS notification is the only keep-alive signal.
- Audio is captured via `AudioRecord` (`16 kHz`, mono, `PCM_16BIT`) using `VOICE_RECOGNITION` and a single reusable frame buffer.
- Stage 1 VAD (Silero `Mode.NORMAL`, speech=80 ms, silence=300 ms) gates Stage 2 speaker verification and Stage 3 cloud streaming; only the first speech transition logs `VAD: Speech Detected`.
- `BootCompletedReceiver` relaunches the service after device reboots.

## Profiling & Validation

Stage 1 success criteria: sustained **< 2% CPU** with memory flat during the idle listening state. Always capture benchmarks before moving on to Stage 2 (speaker verification) and Stage 3 (cloud streaming).

### Android Studio Profiler

1. Deploy the app, grant microphone + notification permissions, and confirm the foreground notification is present.
2. Open **Run ▸ Profiler**, select the `Heartbeat` process, then start a **Sampled** CPU recording (lowest overhead).
3. Allow at least 2 minutes of idle capture to observe steady-state CPU and memory.
4. Note:
   - Average CPU % (target < 1–2%).
   - Java/Kotlin heap + native heap (ONNX Runtime) stability.
5. Export the trace for regression tracking.

### Battery Historian

1. Collect a bugreport after an extended idle run (e.g., 8-hour battery test mentioned in the PoC).
2. Load the report into [Battery Historian](https://developer.android.com/studio/profile/battery-historian) and inspect:
   - Foreground service uptime (should match the test window).
   - Partial wake locks (should be **zero** since the FGS replaces wakelocks).
   - CPU frequency residency / top consumers.
3. Use these insights to validate that the Stage 1 gate keeps downstream stages off most of the time.

### TFLite / ONNX Runtime Benchmarks

Silero runs through ONNX Runtime. To isolate the model cost:

```bash
adb shell am force-stop com.frontieraudio.heartbeat
adb shell am start-foreground-service com.frontieraudio.heartbeat/.HeartbeatService
adb shell am profile start com.frontieraudio.heartbeat global
```

Alternatively, use ONNX Runtime’s `ort_benchmark` (if flashed onto the device) to replay the Silero `.onnx` asset under the same CPU affinity and thread count. Target < 2% CPU combined for the service loop plus VAD inference.

Use @benchmark_vad.sh to benchmark as well.

Document each profiling run (date, device build, CPU %, memory MB, Historian observations) in `docs/FullAnalysis.md` to track regressions before Stage 2 integration.

