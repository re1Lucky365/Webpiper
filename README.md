47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
# 🗣️ Webpiper a simple TTS web-service

A simple, containerized web API for real-time text-to-speech (TTS) synthesis using [Piper](https://github.com/rhasspy/piper), powered by FastAPI.

## 🚀 Features

* 📥 Accepts text input and returns a synthesized speech `.wav` file
* 🧹 Automatically deletes audio files older than 1 hour
* 🎙️ Supports multiple languages and voice models (`.onnx`)
* 🪄 Apply custom audio effects via JSON-defined **effect chains**
* 🎛️ Effects include: `pitch_shift`, `normalize`, `flanger`, `random_semitone_sawtooth_wave` — with full parameter control
* 💾 Optionally convert output to **portable WAV format**:
  * Mono (1 channel)
  * 16-bit sample width
  * 48,000 Hz sample rate
* 🔐 Optional API key protection with HTTP Basic Auth (via `API_KEY` env variable)
* 📡 `/api/healthcheck` endpoint is always public for container monitoring
* 🐳 Built to run easily in Docker with configurable ports and bind-mounted output
* ⚡ Fast, lightweight, production-ready thanks to **FastAPI + Piper TTS**


---

## 📦 API Endpoints

### `POST /api/v1/synthesize`

Synthesize speech from text with optional effects.

#### Request Body (JSON):

```json
{
  "text": "Hello, world!",
  "local": "fr_FR",                    // Optional - default: "fr_FR"
  "voice": "siwis-medium",             // Optional - default: "siwis-medium"
  "silence": 1,                        // Optional - sentence silence (seconds)
  "speed": 1.0,                        // Optional - speech speed factor
  "noise_w": 0.8,                      // Optional - noise weight
  "effects": [                         // Optional - list of effect steps to apply
    {
      "name": "pitch_shift",
      "params": { "pitch_change": 10 }
    },
    {
      "name": "random_semitone_sawtooth_wave",
      "params": { "min_freq": 170, "max_semitones": 6, "pitch_duration": 0.4, "wet": 0.3 }
    },
    {
      "name": "normalize",
      "params": {}
    }
  ],
  "lite_file": true                    // Optional - convert to 16-bit mono WAV
}
```

#### Success Response (200):

```json
{
  "filename": "abcd1234.wav",
  "url": "/api/v1/synthesize/abcd1234.wav"
}
```

---

### `GET /api/v1/synthesize/<filename>`

Download a previously synthesized `.wav` file.

---

### `GET /api/healthcheck`

Simple healthcheck for the server.

---

## 🔐 Authentication (Optional)

You can protect your API with **Basic HTTP Authentication** by setting the `API_KEY` environment variable.

### ✅ Behavior

* If `API_KEY` is **not set** (default): all `/api/*` endpoints are publicly accessible.
* If `API_KEY` **is set**, then:

  * All `/api/*` routes **require Basic Auth**:

    * **Username**: `piper`
    * **Password**: your `API_KEY` value
  * The `/api/healthcheck` endpoint remains **public** for monitoring purposes.

### 🔧 Example

Set the environment variable when running the server:

```bash
export API_KEY=mysecurekey
uvicorn piper_tts_server:app --host 0.0.0.0 --port 8000
```

Then access the API like this:

```bash
curl -u piper:mysecurekey -X POST http://localhost:8000/api/v1/synthesize \
  -H "Content-Type: application/json" \
  -d '{ "text": "Bonjour !", "lite_file": true }'
```

If authentication fails, you'll receive:

```json
{
  "detail": "Unauthorized"
}
```

---


## 🐳 Running with Docker

### Use with Docker compose

```yaml
services:
  piper-tts:
    image: arkdevuk/webpiper:latest
    container_name: piper-tts
    ports:
      - "8080:8080" # exposed port : container port, you can change the exposed port if needed
    volumes:
      - ./output:/output         # Mount output directory to access generated audio
    restart: unless-stopped
    environment:
      - API_KEY: mysecurekey # Optional - set API key for authentication
```

The API will be available at: [http://localhost:8080](http://localhost:8080)

---

## 🎨 Available Effects

You can chain multiple effects in the `effects` parameter.
Each effect has a `name` and optional `params` field.

| Effect Name                     | Description                                               | Parameters                                                             |
|---------------------------------|-----------------------------------------------------------| ---------------------------------------------------------------------- |
| `flanger`                       | Metallic flanger modulation                               | `rate`, `min_delay`, `max_delay`, `feedback`, `t_offset`, `dry`, `wet` |
| `pitch_shift`                   | Shifts the pitch up/down                                  | `pitch_change` (-100 to +100)                                          |
| `random_semitone_sawtooth_wave` | Applies a sawtooth modulation with random semitone shifts | `min_freq`, `max_semitones`, `pitch_duration`, `wet`                   |
| `normalize`                     | Removes DC offset & normalizes peak amplitude             | No parameters                                                          |
| `speed_change`                  | Changes the playback speed                                | `speed`                                                                  |

Example:

```json
{
  "effects": [
    { "name": "pitch_shift", "params": { "pitch_change": 10 } },
    { "name": "normalize", "params": {} }
  ]
}
```

## 🎨 Effects parameters

You can define a list of effects using the `effects` parameter in the request body.
Each effect should have a `name` and an optional `params` dictionary.

### 🔁 `flanger`

Applies a metallic-sounding flanger modulation.

**Parameters:**
* `rate` (float): LFO rate in Hz. Controls how fast the pitch shifts. Default: `0.15`
* `min_delay` (float): Minimum delay in seconds. Sets the starting point for the flanging. Default: `0.0025`
* `max_delay` (float): Maximum delay in seconds. Sets the depth of the flanging. Default: `0.0035`
* `feedback` (float): Amount of feedback (0 to 1). Higher values produce more intense echoes. Default: `0.9`
* `t_offset` (float): Static time offset for the modulation phase. Default: `0`
* `dry` (float): Dry (original) signal level. Range: `0` to `1`. Default: `0.5`
* `wet` (float): Wet (effected) signal level. Range: `0` to `1`. Default: `0.5`

---

### 🎚️ `normalize`

Removes DC offset and scales the audio to maximum amplitude.

**Parameters:**
* *(none)*

Note: Automatically centers the waveform and scales it to full 16-bit range.

---

### 🎼 `pitch_shift`

Changes the pitch of the audio without altering its duration.

**Parameters:**
* `pitch_change` (int): Pitch shift amount in semitone percent. Range: `-100` (one octave down) to `+100` (one octave up). Default: `0`

---

### 🎛️ `random_semitone_sawtooth_wave`

Applies amplitude modulation using a sawtooth wave with random semitone-based frequency changes.

**Parameters:**
* `min_freq` (float): Minimum frequency of the base sawtooth wave in Hz. Example: `170.0`
* `max_semitones` (int): Max number of semitones to shift up from `min_freq`. Higher = more variation.
* `pitch_duration` (float): Duration (in seconds) of each pitch modulation segment.
* `wet` (float): Strength of the effect (0 = no effect, 1 = full modulated signal). Default: `0.5`

---

### ⏩ speed_change

Changes the playback speed of the audio by resampling.

**Parameters:**
* `speed` (float): Speed adjustment factor. 
  * 0.0 = no change
  * Positive values speed up the audio (0.25 = 25% faster)
  * Negative values slow it down (-0.25 = 25% slower)
  * Range: around -0.9 to +1.0 is typical for experimental use

⚠️ This effect does alter the duration of the audio. It’s a simple and accurate time-domain resampling.

---

## 🎤 Voice Models

Piper voice files (`.onnx`) are stored in `/voices`.

You can find voice models here:
👉 [https://github.com/rhasspy/piper/blob/master/VOICES.md](https://github.com/rhasspy/piper/blob/master/VOICES.md)

Download and place them inside the `voices/` folder.
They should be named like: `fr_FR-siwis-medium.onnx`.

---

## 🛠️ Requirements

* Python 3.10
* FastAPI
* Uvicorn
* Piper TTS Engine

Install with:

```bash
pip install -r requirements.txt
```

---

## 📃 License

MIT License

---

## 🙌 Acknowledgements

* [Piper](https://github.com/rhasspy/piper) - Lightweight, fast TTS engine
* [FastAPI](https://fastapi.tiangolo.com/) - High performance web framework
* [Voicebox](https://voicebox.readthedocs.io/en/stable/index.html) - Inspiration to build the effects feature

