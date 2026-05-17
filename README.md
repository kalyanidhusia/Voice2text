# Koshish — Local Text-to-Speech Pipeline

> A privacy-first, offline text-to-audio pipeline. Built for audiobook-length
> narration on an ordinary laptop. No accounts, no API keys, no uploads.

Powered by [Piper TTS](https://github.com/rhasspy/piper) — fast neural speech
synthesis that runs on CPU with high-quality voices.

**What you get:**
- 🎙️ Convert any text file to natural-sounding audio (WAV / MP3 / OGG)
- 🌐 A simple browser UI for quick snippets
- ⚙️ A CLI for long-form work (audiobooks, batch jobs)
- 🔒 Fully offline — nothing leaves your machine
- 🆓 Free, open-source, no usage limits

---

## Table of Contents

- [What's in this repo](#whats-in-this-repo)
- [Quick start — macOS / Linux](#quick-start--macos--linux)
- [Quick start — Windows](#quick-start--windows)
- [Using the web UI](#using-the-web-ui)
- [Using the CLI (for audiobooks)](#using-the-cli-for-audiobooks)
- [Adding more voices](#adding-more-voices)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [Extending the pipeline](#extending-the-pipeline)
- [Credits](#credits)

---

## What's in this repo

Two zip files, same project, different launchers:

| File | For |
|---|---|
| `tts-pipeline.zip` | macOS and Linux (includes `start-tts.sh`) |
| `tts-pipeline_window.zip` | Windows (includes `Start-TTS.bat`) |

Both contain the same Python pipeline. The launchers just save you from
typing setup commands manually.

> **Tip:** If you're on Windows, grab `tts-pipeline_window.zip`. On macOS or
> Linux, grab `tts-pipeline.zip`. If you grabbed the wrong one, the other
> launcher script is missing but everything else works — you can run setup
> manually (instructions below).

---

## Quick start — macOS / Linux

### Prerequisites (one-time)

**1. Python 3.10 or 3.11** (3.12 also works; **avoid 3.13+** until Piper publishes wheels for it)

Check your version:
```bash
python3 --version
```

If you need to install Python:
- **macOS:** `brew install python@3.11` (install Homebrew from <https://brew.sh> first if needed)
- **Linux (Debian/Ubuntu):** `sudo apt install python3.11 python3.11-venv`
- **Linux (Fedora):** `sudo dnf install python3.11`

**2. ffmpeg** (required for MP3 / OGG output; not needed for WAV)

```bash
# macOS
brew install ffmpeg

# Debian / Ubuntu
sudo apt install ffmpeg

# Fedora
sudo dnf install ffmpeg
```

### Set up and launch

```bash
# 1. Unzip and enter the project
unzip ~/Downloads/tts-pipeline.zip -d ~/
cd ~/tts-pipeline

# 2. Make the launcher executable (only needed once)
chmod +x start-tts.sh

# 3. Launch — handles everything else automatically
./start-tts.sh
```

What the launcher does on first run (takes ~3 minutes):
1. Creates a Python virtual environment in `.venv/`
2. Installs dependencies (Piper, Flask, NumPy, etc.)
3. Downloads a default voice (`en_US-lessac-medium`, ~60MB) to `~/tts-voices/`
4. Starts the web server and opens your browser to <http://localhost:5000>

Subsequent runs skip steps 1–3 and start in ~2 seconds.

To stop the server: press **Ctrl+C** in the terminal.

---

## Quick start — Windows

> **Important:** Use **Python 3.10 or 3.11**, not 3.13 or 3.14. Piper doesn't
> publish wheels for the very latest Python versions yet, and you'll get
> cryptic install errors. Stick with 3.11 for the smoothest experience.

### Prerequisites (one-time)

**1. Install Python 3.11**

- Download from <https://www.python.org/downloads/release/python-3119/>
- Choose **Windows installer (64-bit)**
- ⚠️ On the first installer screen, **check "Add python.exe to PATH"**
- Click "Install Now"
- Verify in a **new** PowerShell or Command Prompt window:
  ```powershell
  python --version
  ```
  Should print `Python 3.11.9`.

**2. Install ffmpeg** (needed for MP3 / OGG output; not for WAV)

In PowerShell:
```powershell
winget install ffmpeg
```

Close and reopen PowerShell after install so PATH refreshes. Verify with:
```powershell
ffmpeg -version
```

If `winget` isn't available on your machine, download a build from
<https://www.gyan.dev/ffmpeg/builds/> ("release essentials" zip), extract it,
and add the `bin` folder to your PATH manually via Settings → Environment Variables.

**3. ⚠️ Avoid usernames with apostrophes or spaces in your project path**

If your Windows username contains an apostrophe (e.g. `Zac's PC`) or unusual
characters, many Python tools struggle with the resulting paths. The simplest
workaround is to put the project at the root of `C:`:

```powershell
# Recommended location (avoids username path issues entirely):
C:\narration\
C:\tts-voices\
```

### Set up and launch

**Option A — PowerShell (recommended)**

```powershell
# 1. Unzip into C:\narration
Expand-Archive -Path "$HOME\Downloads\tts-pipeline_window.zip" -DestinationPath "C:\"
Rename-Item "C:\tts-pipeline" "C:\narration"

# 2. Launch — double-click Start-TTS.bat in File Explorer
#    OR from PowerShell:
cd C:\narration
.\Start-TTS.bat
```

**Option B — Command Prompt (cmd)**

Same as above, but use `cd` and run the .bat directly. The launcher is a
standard batch file that works in either shell.

What the launcher does on first run (takes ~3 minutes):
1. Creates a Python virtual environment in `.venv\`
2. Installs dependencies (Piper, Flask, NumPy, etc.)
3. Downloads a default voice (`en_US-lessac-medium`, ~60MB) to `%USERPROFILE%\tts-voices\`
4. Starts the web server and opens your browser to <http://localhost:5000>

To stop the server: close the black terminal window.

### If you put `tts-voices` in a non-default location

By default, the launcher looks for voices in `%USERPROFILE%\tts-voices`. If
you moved them to `C:\tts-voices` (recommended if your username has special
characters), edit `Start-TTS.bat` in Notepad and change these two lines:

```bat
set "VOICES_DIR=%USERPROFILE%\tts-voices"
```
to:
```bat
set "VOICES_DIR=C:\tts-voices"
```

And near the bottom, add this line **before** the `python -m tts_pipeline.server` call:
```bat
set TTS_VOICES_DIR=C:\tts-voices
```

Save and double-click again. From now on, one click does everything.

---

## Using the web UI

After the launcher finishes, your browser opens to <http://localhost:5000>.

1. **Paste text** into the textbox (works well up to ~5,000 characters per session)
2. **Pick a voice** from the dropdown
3. **Choose a format** — MP3 (small, recommended), WAV (lossless), or OGG
4. Click **Synthesize**
5. Audio plays in the browser, and a download link appears

For longer text (chapters, full books), use the CLI instead — see next section.

---

## Using the CLI (for audiobooks)

For full-length content or batch jobs, the command-line entry point is the
right tool. It streams chunks with a progress bar and writes directly to disk.

### macOS / Linux

```bash
cd ~/tts-pipeline
source .venv/bin/activate
python -m tts_pipeline.pipeline examples/sample.txt out.mp3 \
    --voice ~/tts-voices/en_US-lessac-medium.onnx
```

### Windows — Command Prompt (cmd)

```cmd
cd C:\narration
.venv\Scripts\activate.bat
python -m tts_pipeline.pipeline examples\sample.txt out.mp3 --voice C:\tts-voices\en_US-lessac-medium.onnx
```

### Windows — PowerShell

```powershell
cd C:\narration
.\.venv\Scripts\Activate.ps1
python -m tts_pipeline.pipeline examples\sample.txt out.mp3 --voice C:\tts-voices\en_US-lessac-medium.onnx
```

> If PowerShell blocks the activation script, run this once and accept:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

### Speed expectations

Roughly **5–10× realtime on a modern laptop CPU**. A 10-hour audiobook renders
in 1–2 hours. Run overnight for novels. No GPU required — this is the whole
point of choosing Piper.

---

## Adding more voices

Browse and listen to all available voices: <https://rhasspy.github.io/piper-samples/>

Each voice is two files that must sit together in your voices folder:
- `<voice-name>.onnx` (~60–110MB)
- `<voice-name>.onnx.json` (~5KB)

### Easiest: use the downloader

With your venv activated:

```bash
# macOS / Linux
cd ~/tts-voices
python -m piper.download_voices en_US-amy-medium en_GB-alan-medium en_US-ryan-high
```

```cmd
:: Windows cmd
cd C:\tts-voices
python -m piper.download_voices en_US-amy-medium en_GB-alan-medium en_US-ryan-high
```

You can list as many voices as you want, space-separated.

### Manual download

If you'd rather download by hand, go to:
<https://huggingface.co/rhasspy/piper-voices/tree/main>

Navigate to the voice's folder (e.g. `en/en_US/amy/medium/`) and download
**both** the `.onnx` and `.onnx.json` files into your voices folder. Don't
grab `MODEL_CARD` or other files.

### Recommended voices for narration

| Voice | Notes |
|---|---|
| `en_US-amy-medium` | Warm female, very popular for audiobooks |
| `en_US-ryan-high` | Clear male, high quality |
| `en_GB-alan-medium` | Calm male British |
| `en_GB-jenny_dioco-medium` | Expressive female British |
| `en_US-libritts_r-medium` | Trained on audiobook data specifically |

After adding voices: refresh the web page. The dropdown updates automatically
— no code changes or restarts needed.

---

## Troubleshooting

<details>
<summary><strong>"Python is not recognized" or "command not found"</strong></summary>

Python isn't on your PATH.
- **Windows:** Reinstall Python and check "Add python.exe to PATH" on the first installer screen.
- **macOS/Linux:** Try `python3` instead of `python`. If neither works, install Python via Homebrew or your package manager.
</details>

<details>
<summary><strong>Pip install fails with errors mentioning onnxruntime / numpy / piper-tts</strong></summary>

You're almost certainly on Python 3.13 or 3.14, which Piper doesn't have
wheels for yet. Install **Python 3.11** and use that instead. You don't have
to uninstall the newer Python — just make sure 3.11 is on PATH first, or
invoke it explicitly with `py -3.11` on Windows.
</details>

<details>
<summary><strong>MP3 export fails / pydub errors / "Couldn't find ffprobe"</strong></summary>

ffmpeg isn't on your PATH. Install it (see Prerequisites above) and reopen
your terminal. WAV output works without ffmpeg if you need a quick test.
</details>

<details>
<summary><strong>Web UI loads but voice dropdown is empty</strong></summary>

The server can't find your voices folder. Check:

1. Start the server manually and read the "Voices folder:" line in its output.
2. Confirm that path actually exists and contains `.onnx` files (with their `.onnx.json` companions).
3. On Windows, if you relocated voices to `C:\tts-voices`, set the env var before launching:
   ```cmd
   set TTS_VOICES_DIR=C:\tts-voices
   python -m tts_pipeline.server
   ```
4. A voice without its matching `.onnx.json` config file gets silently skipped. Verify both files are present for each voice.
</details>

<details>
<summary><strong>"No module named tts_pipeline"</strong></summary>

You're running the command from the wrong folder. Make sure you're in the
project root (the folder that *contains* `tts_pipeline/`, not inside it).
Run `ls` (Unix) or `dir` (Windows) — you should see `tts_pipeline`, `web`,
`examples`, `README.md`, etc.
</details>

<details>
<summary><strong>"No module named flask" when running the server</strong></summary>

Your venv was built before Flask was added to dependencies. Reinstall:
```bash
# venv must be activated
pip install -r requirements.txt
```
</details>

<details>
<summary><strong>Moved the project and now nothing works</strong></summary>

Virtual environments hard-code their absolute path. After moving the project
folder, rebuild the venv:
```bash
# from inside the project folder
deactivate  # if a venv is currently active
rm -rf .venv          # macOS/Linux
rmdir /s /q .venv     # Windows cmd
python -m venv .venv
# activate, then:
pip install -r requirements.txt
```
</details>

<details>
<summary><strong>PowerShell blocks .ps1 scripts</strong></summary>

Run this once and accept the prompt:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```
This affects only your user, not the whole system.
</details>

<details>
<summary><strong>Port 5000 already in use</strong></summary>

Another app is using port 5000. Edit `tts_pipeline/server.py` near the bottom
and change `port=5000` to `port=5050` (or any free port). Then visit
`http://localhost:5050` instead.
</details>

---

## Project structure

```
tts-pipeline/
├── Start-TTS.bat            # one-click launcher (Windows zip only)
├── start-tts.sh             # one-click launcher (macOS/Linux zip only)
├── requirements.txt         # Python dependencies
├── environment.yml          # alternative: conda environment file
├── README.md
├── web/
│   └── index.html           # browser UI
├── tts_pipeline/
│   ├── preprocess.py        # text cleaning + sentence-aware chunking
│   ├── synth.py             # TTSBackend interface + PiperBackend
│   ├── postprocess.py       # stitch chunks with paragraph pauses + export
│   ├── pipeline.py          # CLI entry point for batch / long-form work
│   └── server.py            # Flask web server for the browser UI
└── examples/
    └── sample.txt
```

The four pipeline stages — **preprocess → synth → postprocess → export** —
are independent modules. Each does one thing well, and any of them can be
swapped without touching the others.

---

## Extending the pipeline

### Swap the TTS engine

`synth.py` defines a `TTSBackend` Protocol with a single method:
```python
def synthesize(self, text: str) -> np.ndarray: ...
```

To use Coqui XTTS, ElevenLabs, pyttsx3, or any other engine, write a new
class that implements that method and returns a mono float32 audio array.
Nothing else changes.

### Add EPUB input

```bash
pip install ebooklib beautifulsoup4
```

Then extract the EPUB's text into a `.txt` before running the pipeline.
~30 lines of code.

### Split by chapter

Detect `Chapter \d+` lines in `preprocess.py` and emit one audio file per
chapter so audiobook apps can navigate.

### Expand abbreviations

"Dr. Smith" currently reads as "D R Smith". Add a regex pass for `Mr.`,
`Mrs.`, `Dr.`, `St.`, etc. in `preprocess.clean_text()`.

---

## Credits

- [Piper TTS](https://github.com/rhasspy/piper) by Michael Hansen — the heart of this pipeline
- Voice models contributed by many wonderful people; see <https://github.com/rhasspy/piper/blob/master/VOICES.md>
- Built for the **Koshish** newsletter to make accessible local AI tooling easy to set up

## License

MIT — do what you want, attribution appreciated.
