# MineAtlas Password Vault

**MineAtlas Password Vault** is a self-contained, client-side cryptographic password generator, entropy analyzer, brute-force simulator, and encrypted local password vault built into a single HTML application. All randomness, key derivation, and encryption run directly in your browser using the Web Crypto API with zero network transmission.

## Architecture & Pages

The application uses hash-based navigation (`#/generator`, `#/analyzer`, `#/batch`, `#/vault`, `#/security`) to separate workflows into five focused views:

| Route | Page | Core Capabilities |
| ----- | ----- | ----- |
| `#/generator` | **Password Generator** | CSPRNG random passwords, Diceware passphrases, strength auditor, pointer entropy harvester, and live entropy gauge |
| `#/analyzer` | **Crack-Time Lab** | Deep pattern diagnostics, 4-vector brute-force estimator, and custom attacker hashrate slider (`10^3` to `10^16` guesses/sec) |
| `#/batch` | **Batch & History** | Bulk generator (5-50 passwords), `.txt` / `.csv` export, and in-memory session history |
| `#/vault` | **Encrypted Vault** | Master-password-protected `PBKDF2 + AES-256-GCM` credential storage with search, category filters, and encrypted `.json` backup |
| `#/security` | **Security Guide** | Interactive 6-item password hygiene checklist and cryptographic reference cards |

## Key Features

### 1. Cryptographic Generation (`#/generator`)

* **CSPRNG Engine**: Uses `window.crypto.getRandomValues()` with rejection sampling to prevent modulo bias, plus an optional **Pointer Entropy Harvester** pad that mixes pointer coordinates into the seed state.
* **Customizable Rules**: Adjust length from `6` to `64` characters (with `Basic`, `Standard`, `Strong`, `Vault`, and `Paranoid` presets), toggle Uppercase (`A-Z`), Lowercase (`a-z`), Numbers (`0-9`), and Symbols, exclude ambiguous characters (`0 O I l 1`), guarantee at least one character from each selected set, or customize the allowed symbol list.
* **Randomize Settings**: One-click dice button to randomize length and character rule combinations.
* **Memorable Passphrases**: Generates Diceware-style word sequences (`3-10` words) with configurable separators (`-`, `.`, `_`, space), capitalization, and appended random digits.
* **Visual & Audio Feedback**: Animated character-scramble reveal, color-coded character classes (letters, numbers, symbols), mask/unmask toggle, and optional Web Audio API synthesized sound effects.

### 2. Crack-Time & Strength Lab (`#/analyzer`)

* **Entropy Calculation**: Computes effective bits of entropy using Shannon pool math (`E = L * log2(N)`) with penalties for repeated characters, keyboard sequences (`qwerty`, `123`), and common dictionary patterns.
* **Attack Vector Simulation**: Estimates time to exhaust 50% of the keyspace across Online Throttled (`100/sec`), Unthrottled API (`100,000/sec`), Offline GPU Cluster (`100B/sec`), and Nation-State Array (`100T/sec`) scenarios, plus a custom hardware hashrate slider.

### 3. Batch Generator & Session History (`#/batch`)

* **Bulk Factory**: Generate `5`, `10`, `20`, or `50` independent passwords using your active Generator ruleset.
* **Exports**: Download generated batches as plain text (`mineatlas-passwords.txt`) or structured CSV (`mineatlas-passwords.csv`) with length and entropy columns.
* **Session History**: Tracks up to `20` recently generated passwords in memory (automatically cleared on page refresh).

### 4. Encrypted Password Vault (`#/vault`)

* **Zero-Knowledge Local Encryption**: Derives a 256-bit `AES-GCM` key from your master password using `PBKDF2` (`SHA-256`, `100,000` iterations, random 16-byte salt, and random 12-byte IV per save).
* **Credential Management**: Save service labels, usernames/emails, categories (`Personal`, `Work`, `Finance`, `Developer`), passwords, and notes. Search, filter, reveal/mask, copy, or delete entries at any time.
* **Lock & Backup**: Locking the vault clears the derived key and decrypted entries from memory. Export the encrypted ciphertext blob as `mineatlas-encrypted-vault.json`.

## Running Locally

Because **MineAtlas Password Vault** is a single self-contained HTML file (`password-generator.html`), no build step or backend server is required:

1. Open `password-generator.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Configure your desired length and character options on the **Generator** page, or click **Randomize Settings**.
3. Click **Copy** to copy the password, or click the bookmark icon to stage and save it in the **Encrypted Vault**.

## Privacy & Security Notes

* **100% Client-Side**: No passwords, master keys, or analytics are ever transmitted over the network.
* **Browser Storage**: Encrypted vault data is stored locally under `localStorage` (`mineatlas_vault_v1`). Clearing browser site data will permanently remove stored vault entries unless you have exported an encrypted `.json` backup.


Visit our site right here! : https://cropsecrack.github.io/MineAtlas-password-vault/
