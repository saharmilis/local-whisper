# Local Whisper for Mac

## Step 1 — Local recording and transcription

This is the first working checkpoint for the project. These notes record the behavior to compare against as later steps change the app.

1. Open `index.html` on an Apple Silicon Mac, either from a downloaded file or an HTTPS website.
2. Click **Copy setup command** and paste it into Terminal. The first run installs a prebuilt `whisper.cpp` package and downloads the 1.6 GB Whisper large-v3-turbo model. Later runs reuse both.
3. Keep Terminal open. The page checks a short speech sample, then shows the microphone. Tap it, speak, tap stop, and copy the transcript.

The page stays at its original address and sends finished recordings to Whisper on `127.0.0.1:9932`. The browser may ask for access to local apps and services. Terminal shows download progress. Pressing **Control+C** in Terminal stops the server and returns the page to the restart command. An interrupted recording is discarded. The page includes an **Uninstall Local Whisper** section.

### Rollback reference

[`791dc3d`](https://github.com/saharmilis/local-whisper/commit/791dc3d488d0226a9e6447fe89e52cce4f1404b0) is the Step 1 implementation. To restore just the single-page app from that checkpoint, run this from the repository root.

```sh
git restore --source=791dc3d -- index.html
```
