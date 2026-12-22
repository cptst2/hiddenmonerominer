<p align="center">
  <img width="1000" alt="HiddenMoneroMiner" src="https://github.com/user-attachments/assets/569b1497-96ff-4447-bab7-2e9c56b2abcd" />
</p>

# Hidden Monero Miner

Hidden (silent) CPU miner for Monero. Runs on **Linux** and **Windows x86-64**
with no library dependencies.

| | |
|---|---|
| 🖥️ Platforms | Linux x86-64, Windows x86-64 |
| 📦 Dependencies | none |
| ⛏️ Protocol | Stratum+tcp |
| 📏 Binary size | ≈ 1 MB (Linux), ≈ 1.5 MB (Windows) |
| 🚀 Latest release | [v1.0.0](https://github.com/cptst2/hiddenmonerominer/releases/download/v1.0.0/hiddenminer.zip) |

## ⬇️ Download

**[hiddenminer.zip (v1.0.0)](https://github.com/cptst2/hiddenmonerominer/releases/download/v1.0.0/hiddenminer.zip)**

## 🔨 Build your own miner with the Builder

- **Windows:** `builder.exe`
- **Linux:** `builder`

1. Enter your Monero wallet address
2. Select a pool from the list or specify a custom one
3. Click **"Save into binary"** — the miner is built with your settings baked in

## ⚙️ Memory Modes

| Mode | Dataset | Speed | Best for |
|--------|---------|-------------|-------------------|
| `fast` | 2 GB | maximum | typical PCs |
| `light` | 256 MB | 3–4× slower | low-end machines |

## 🚀 Running

```bash
./hiddenminer           # run with built-in settings
./hiddenminer --console # verbose output (diagnostics)
```

## 📊 Features

- **Load** — defaults to 50 % of logical cores
- **Validation** — submitted shares are verified locally before being sent to the pool
- **Statistics** — hashrate (H/s), total hashes, accepted/rejected shares
- **Auto-start** — built into the miner itself, no admin privileges required

## 📁 What's in the archive

- `rxminer-builder-win.exe` / `rxminer-builder-linux` — Builder for Windows / Linux
- `console.bat` — console launch (Windows)
- `README.txt` — quick reference