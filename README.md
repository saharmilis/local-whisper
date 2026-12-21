# Local Whisper for Mac

## Step 1 — Local recording and transcription

This is the first working checkpoint for the project. These notes record the behavior to compare against as later steps change the app.

1. Download and open `index.html` on an Apple Silicon Mac.
2. Click **Copy setup command** and paste it into Terminal. The first run installs a prebuilt `whisper.cpp` package and downloads the 1.6 GB Whisper large-v3-turbo model. Later runs reuse both.
3. Keep Terminal open. When the microphone appears, tap it, speak, tap stop, and copy the transcript.

The page stays at its original `file://` address and sends finished recordings to Whisper on `127.0.0.1:9932`. Pressing **Control+C** in Terminal stops the server, and the page shows the restart command. The page includes an **Uninstall Local Whisper** section.

### Rollback reference

[`791dc3d`](https://github.com/saharmilis/local-whisper/commit/791dc3d488d0226a9e6447fe89e52cce4f1404b0) is the Step 1 implementation. To restore just the single-page app from that checkpoint, run this from the repository root.

```sh
git restore --source=791dc3d -- index.html
```
