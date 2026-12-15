# Gas Comparison Note: `terbitkanVersiRestorasi` (`240,503` vs `212,694`)

- **Generated & Verified Date:** `2026-12-15`
- **Hardhat Compiler Config (`contracts/hardhat.config.ts`):** Solidity `0.8.24`, optimizer enabled (`runs: 200`), EVM target `cancun`.

---

## 1. Observed Measurements (Both Measurements Are Real)

| Source | Method | Min | Max / Single Run | Avg | Input / Call Context |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`docs/evidence/receipts/local_receipts.json`** (`capture-local-receipts.ts`) | `terbitkanVersiRestorasi` | — | **`240,503`** | — | `uriSR = "ipfs://bafybeidraftsrx40002/metadata.json"` (**42 bytes**, `requestId=1`, `parentId=1`, `tokenId=2`) |
| **`contracts/reports/gas-report.txt`** (`REPORT_GAS=true npx hardhat test`) | `terbitkanVersiRestorasi` | `195,582` | **`212,694`** | `198,321` (`8` calls) | `uriRestorasi = "ipfs://QmRestoredPhotoSRx4_123"` (**30 bytes**) in `contracts/test/biaya-restorasi.test.ts` |
| **`docs/evidence/receipts/local_receipts.json`** | `terbitkanVersi` | — | `222,028` | — | `uriAsli = "ipfs://bafybeidraftasli0001/metadata.json"` (**39 bytes**, `parentId=0`, `tokenId=1`) |
| **`contracts/reports/gas-report.txt`** | `terbitkanVersi` | `177,095` | `226,983` | `197,700` (`31` calls) | Mix of short (`<= 31`-byte) and longer URIs across test suites |

---

## 2. Why Both Numbers Differ (Verified from Solidity Storage & Inputs)

1. **Short-String (`<= 31` bytes) vs Long-String (`>= 32` bytes) Storage Layout in `ERC721URIStorage._tokenURIs`:**
   - In `contracts/test/biaya-restorasi.test.ts`, `uriRestorasi` is **30 bytes** (`"ipfs://QmRestoredPhotoSRx4_123"`). In Solidity `string` storage layout, strings of length `<= 31` bytes pack inline inside a **single 32-byte slot** (1 `SSTORE` from zero to non-zero, no external array allocation).
   - In `contracts/scripts/capture-local-receipts.ts`, `uriSR` is **42 bytes** (`"ipfs://bafybeidraftsrx40002/metadata.json"`). Because `42 >= 32` bytes, Solidity cannot inline the string: it writes `2 * length + 1` in the base slot AND allocates + writes **2 extra 32-byte storage slots** from zero to non-zero at `keccak256(baseSlot)` (`0 -> non-zero` `SSTORE`s), plus slightly higher non-zero calldata cost for the 42-byte string. This accounts for the `+27,809` to `+44,921` gas overhead compared with `gas-report.txt`.
2. **State Refund / Non-Zero Transition on `danaTertahan` inside `biaya-restorasi.test.ts`:**
   - Within `gas-report.txt`, single-request calls (`danaTertahan`: `0.01 ETH -> 0`) receive EVM storage-clearing gas refunds when zeroing `danaTertahan`, yielding ~`195,582` gas, whereas in `Kasus 13` (`biaya-restorasi.test.ts` lines 211–213) where 2 requests are pending (`0.02 ETH -> 0.01 ETH`), `danaTertahan` stays non-zero (no zero-clear refund), hitting the `212,694` test maximum.

---

## 3. Conclusion on Which Number Is Accurate

- **Neither figure is an error — they measure different inputs:**
  - `240,503` gas is the exact receipt gas for **`capture-local-receipts.ts`** using a realistic 42-byte `ipfs://<CIDv1>/metadata.json` URI.
  - `195,582 – 212,694` gas (`avg 198,321`) is the exact range from **`contracts/reports/gas-report.txt`** (`35/35` Hardhat unit tests) using a 30-byte test URI (`uriRestorasi`).
- Manuscripts or reports citing `240,503` should explicitly tie it to **`capture-local-receipts.ts` (`local_receipts.json`, 42-byte URI)**, and when citing `gas-report.txt` should state **`max 212,694` (`min 195,582`, `avg 198,321`)**.
