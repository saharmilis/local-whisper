# Local Whisper for Mac

Record, transcribe, and play back speech on an Apple Silicon Mac. Audio is processed on your Mac by `whisper.cpp`.

1. Open the downloaded `index.html` or visit it on an HTTPS website.
2. Click **Copy setup command**, paste it into Terminal, and press Return. The first run downloads Whisper and its 1.6 GB model. Later runs reuse them.
3. Keep Terminal open. After the page passes its speech check, tap the mic to record and tap again to stop. Play the recording or copy the transcript from the result.

Terminal shows download progress. Allow microphone and local network access if prompted. Press **Control+C** in Terminal to stop Whisper. The page will show the restart command. To remove the engine and model, use **Uninstall Local Whisper** on the setup screen.

### Step 1 checkpoint

The first working version of `index.html` is in [commit `791dc3d`](https://github.com/saharmilis/local-whisper/commit/791dc3d488d0226a9e6447fe89e52cce4f1404b0).
