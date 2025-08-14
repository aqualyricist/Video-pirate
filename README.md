```
      ____      _ _        _     _          
     |  _ \ ___| (_) ___  | |__ (_)_ __ ___ 
     | |_) / _ \ | |/ _ \ | '_ \| | '__/ _ \
     |  __/  __/ | |  __/ | |_) | | | |  __/
     |_|   \___|_|_|\___| |_.__/|_|_|  \___|
         🏴‍☠️  V I D E O  P I R A T E  🏴‍☠️
```

# 🏴‍☠️ VideoPirate — Python CLI & Native macOS App (with GitHub Actions)

Ahoy! This be a dual treasure:
- **python/** — lean Python CLI wrapper ’round yt-dlp + ffmpeg.
- **native/** — Swift AppKit app with pirate speak, pulsin’ skull eyes, launch **fade-in**, and bundled tools.
- **.github/workflows/macos-build.yml** — builds the prebuilt macOS zip on GitHub when you push a tag like `v0.1.0`.

> ⚠️ **Code o’ Conduct:** Only plunder content ye own or be licensed t’ fetch.  
> Obey the laws o’ yer land n’ the site’s code o’ rules.

---

## 🧭 Quick Start (Python)
```bash
cd python
python3 -m pip install -e .
videopirate "https://YOUR-AUTHORIZED-LINK"
```
Requires `ffmpeg` and either `yt-dlp` (module or binary) on PATH.

---

## ⚓ Native macOS App (Prebuilt Zip)
```bash
cd native
./Make_Prebuilt_VideoPirate_AdHoc_Fade.command
```
Builds `VideoPirateNative.app`, **ad-hoc signs** it (no paid account), and zips it:  
`VideoPirateNative_Prebuilt_AdHoc.zip`  

First run on another Mac: **Right-click → Open** once (normal for non-notarized apps).

---

## 🤖 CI Build on GitHub
1. Commit & push your repo to GitHub.
2. Create a tag:  
   ```bash
   git tag v0.1.0
   git push --tags
   ```
3. GitHub Actions will build on **macos-latest** and attach the zip to the release.

---

## 🧪 Verify Archives
```bash
python3 scripts/verify_archive.py native/VideoPirateNative_Prebuilt_AdHoc.zip
```

---

## 🧹 Repo Hygiene
- Big binaries (`ffmpeg`, `yt-dlp`, `.app`, `.zip`) aren’t committed—scripts fetch/build ’em.
- If ye must store large files, consider Git LFS.

---

## ⚖️ License
MIT — see `LICENSE`.
