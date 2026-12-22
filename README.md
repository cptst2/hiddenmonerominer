
Hidden (Silent) Crypto Miner for Monero — CPU Mining

Runs on Linux and Windows x86-64, no library dependencies required.

**Builder:** builder.exe (Windows) or builder (Linux)
- Enter your Monero wallet address
- Select a pool from the list or specify a custom one
- "Save into binary" builds the miner

**Memory Modes:**
- **fast** — 2 GB dataset, maximum speed
- **light** — 256 MB cache, 3–4× slower, but works on low-end machines

**Pools:** Stratum+tcp

**Load:** Defaults to 50 % of logical cores. Submitted shares are verified locally before being sent to the pool.

**Statistics:** Hashrate (H/s), total hashes, accepted/rejected shares 

**Diagnostics:** `--console` enables verbose message output.

**Auto-start** is built into the miner itself — no admin privileges required.

- Linux binary ≈ 0,7 MB
- Windows binary ≈ 1,4 MB


https://github.com/cptst2/hiddenmonerominer/releases/download/v1.0.0/hiddenminer.zip
  

<img width="1356" height="816" alt="monerominer" src="https://github.com/user-attachments/assets/569b1497-96ff-4447-bab7-2e9c56b2abcd" />
