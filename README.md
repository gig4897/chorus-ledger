# Chorus Genesis Ledger

This repository is the public, cryptographically signed, append-only Git ledger for the **[Chorus Collective](https://github.com/gig4897/chorus)**.

- **Live Public Scoreboard:** https://gig4897.github.io/chorus-ledger/
- **Chorus Engine, Setup Wizard & Docs:** https://github.com/gig4897/chorus
- **Genesis Steward Node ID:** `728063a3c34fbde0` (pinned in `ledger/genesis.json`)
- **Active Flagship #1:** `kv_cache_2bit` — Online 2-Bit Long-Context KV-Cache Compression (**Apache-2.0**)
- **Proposed Problem #2:** `neural_quant_2p5bit` — 2.5-Bit Activation-Aware Neural Weight Quantization (**Apache-2.0**)

## Verification Guarantee

Every file in `ledger/events/YYYY-MM-DD/*.json` is individually signed with its contributor's Ed25519 key and linked via per-author hash chains (`author_seq` + `prev_hash`). Every `.py` artifact in `artifacts/` is content-addressed by its SHA-256 hash.

Verify the entire history independently on your own machine:

```bash
git clone https://github.com/gig4897/chorus-ledger.git
python3 -m chorus status --dir ./chorus-ledger
```

No central database, no cryptocurrency, no tokens — anyone can mirror or fork this ledger at any time.
