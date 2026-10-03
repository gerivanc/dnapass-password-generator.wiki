Welcome to the dnapass-password-generator wiki!
# 🧬 DNAPass Password Generator — Wiki

**Written in modern C++, inspired by DNA nucleotide sequences · v0.1.5 (2026-10-02)**

![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-0288D1?style=for-the-badge&logo=cmake&logoColor=white)
[![CI](https://github.com/gerivanc/dnapass-password-generator/actions/workflows/cpp-build.yml/badge.svg)](https://github.com/gerivanc/dnapass-password-generator/actions/workflows/cpp-build.yml)
[![CMake on a single platform](https://github.com/gerivanc/dnapass-password-generator/actions/workflows/cmake-single-platform.yml/badge.svg)](https://github.com/gerivanc/dnapass-password-generator/actions/workflows/cmake-single-platform.yml)
![License](https://img.shields.io/badge/license-MIT-green)

Just like every DNA sequence is unique to each living being, **🧬 DNAPass** creates digitally exclusive passwords — unpredictable and packed with high entropy. It builds each password from DNA-inspired sequences, resolves IUPAC ambiguity codes, enforces character diversity and shuffles the result, using the operating system's cryptographically secure random source at every step.

| | |
|---|---|
| 🌍 **Web generator (PWA)** | [dnapass.gerivan.me/dnapass.html](https://dnapass.gerivan.me/dnapass.html) |
| 📚 **Interactive readme** | [dnapass.gerivan.me](https://dnapass.gerivan.me/) |
| 📦 **Releases** | [GitHub Releases](https://github.com/gerivanc/dnapass-password-generator/releases) |
| 📅 **Changelog** | [CHANGELOG.md](https://github.com/gerivanc/dnapass-password-generator/blob/main/CHANGELOG.md) |
| 📢 **Issues** | [New issue](https://github.com/gerivanc/dnapass-password-generator/issues/new/choose) |

---

## 📚 Contents

- [What's new in v0.1.5](#-whats-new-in-v015)
- [Features](#-features)
- [Quick start](#-quick-start)
- [Command-line interface](#-command-line-interface)
- [Sample output](#-sample-output)
- [How a password is built](#-how-a-password-is-built)
- [Entropy: what the number means](#-entropy-what-the-number-means)
- [Web version and PWA](#-web-version-and-pwa)
- [Project structure](#-project-structure)
- [Tests and CI/CD](#-tests-and-cicd)
- [Security](#️-security)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Contributing, license and contact](#-contributing-license-and-contact)

---

## ✨ What's new in v0.1.5

- **CSPRNG in the CLI** — `std::mt19937` was removed; every random decision now reads from the OS (`BCryptGenRandom` on Windows, `getentropy()` on Linux/macOS/BSD), with bias-free rejection sampling. The generator fails closed instead of falling back to a weak source.
- **Same options as the web version** — `--length`, `--no-uppercase`, `--no-lowercase`, `--no-digits`, `--no-special`, `--quiet`, `--help`, `--version`.
- **Same rules as the web version** — minimums are guaranteed by reserving unique positions, never overwritten by a later step.
- **Entropy estimate in the CLI**, with an explicit note that it is an upper bound.
- **Automated tests** — 19,360 passwords validated per `ctest` run.
- **Installable web app (PWA)** with offline support and a bilingual (EN / PT-BR) install banner.

Full details: [RELEASE.md](https://github.com/gerivanc/dnapass-password-generator/blob/main/RELEASE.md).

---

## 🧩 Features

- Password length from **8 to 128** characters.
- Uppercase, lowercase, digits and special characters — each one can be turned off.
- Guaranteed composition for every enabled type:
  - at least **4** special characters (from a set of 28 symbols);
  - **2** digits below 50 characters, **3** at 50 or more;
  - at least **10%** uppercase (minimum 1);
  - at least **1** lowercase.
- Primary (90%) and secondary (10%) DNA sequence sets.
- IUPAC ambiguity resolution (`N`, `R`, `Y`, …).
- Fisher-Yates shuffle driven by the secure random source.
- Interactive, piped or option-driven usage.
- No external dependencies — C++17 standard library plus the OS random source.

---

## 🚀 Quick start

### Requirements (Debian / Ubuntu / Kali / Parrot)

```bash
sudo apt update
sudo apt install git cmake g++ clang
```

### Build

```bash
git clone https://github.com/gerivanc/dnapass-password-generator.git
cd dnapass-password-generator
mkdir build && cd build
cmake ..
cmake --build .
ctest --output-on-failure   # optional: run the test suite
```

### Run

```bash
./dnapass_generator --length 20
```

After the first build there is nothing to reinstall: just `cd dnapass-password-generator/build` and run the generator.

---

## 🛠 Command-line interface

DNAPass accepts three ways of choosing the length:

| Method | Command | When to use |
|---|---|---|
| 1. Interactive | `./dnapass_generator` | The program asks for the length (8–128). |
| 2. Piped | `echo "45" \| ./dnapass_generator` | Automation and quick one-liners. |
| 3. Options | `./dnapass_generator -l 45 --no-special` | Full control, same toggles as the web version. |

### Options

| Option | Description |
|---|---|
| `-l`, `--length N` | Password length (8 to 128). A positional `LENGTH` also works. If omitted, it is read from standard input. |
| `--no-uppercase` | Exclude uppercase letters |
| `--no-lowercase` | Exclude lowercase letters |
| `--no-digits` | Exclude digits |
| `--no-special` | Exclude special characters |
| `-q`, `--quiet` | Print only the password (recommended for scripts) |
| `-h`, `--help` | Show help and exit |
| `-v`, `--version` | Show version and exit |

### Examples

```bash
./dnapass_generator --length 45                    # all character types
./dnapass_generator -l 32 --no-special             # no special characters
./dnapass_generator 20 --no-uppercase --no-digits  # positional length
./dnapass_generator -l 64 --quiet                  # password only
```

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Invalid input (e.g. length `7`, `129` or `12abc`) |
| `2` | Unexpected error |

Errors are written to standard error, so scripts can detect failures. Disabling uppercase **and** lowercase together falls back to lowercase letters.

---

## 📸 Sample output

```text
$ ./dnapass_generator --length 16 --no-special

Generated password: Ct3caCcaGtta9cgt
----------

Settings:
  Include uppercase: YES
  Include lowercase: YES
  Include digits: YES
  Include special characters: NO

Used words: TCTAGA, GGTACC, CCGTAG
Ambiguity resolution log:
  TCTAGA -> TCTAGA
  GGTACC -> GGTACC
  CCRTAG -> CCGTAG

Password analysis:
  Length: 16
  Uppercase: 3
  Lowercase: 11
  Digits: 2
  Special characters: 0
  Entropy (estimated): 95.27 bits
```

> 🔐 **Tip:** use `--quiet` when you only need the password. It avoids leaving the sequences used to build it in your terminal scrollback.

---

## 🧬 How a password is built

1. **Sequence selection** — random sequences are drawn from the **primary set** (253 entries, 244 unique, with probability 90%) or the **secondary set** (8 sequences using only A/T/C/G, probability 10%) and concatenated until the target length is reached, then trimmed.
2. **Ambiguity resolution** — IUPAC codes are replaced at random: `N` → A/T/C/G, `R` → A/G, `Y` → C/T, and so on.
3. **Case and diversity** — about 85% of letters go to lowercase; disabled cases are normalized away; digits, special characters and forced uppercase letters are placed on **unique positions reserved from a shared pool**, so no rule can overwrite another.
4. **Shuffle** — a Fisher-Yates shuffle driven by the CSPRNG removes any positional pattern.

Worked example (12 characters):

```text
GCAANNGTCTCN   select sequence
GCAATTGTCTCA   resolve ambiguities
gcaatTgtctca   ~85% lowercase
gc5atTgtc8ca   reserve 2 digit positions
g#5a@Tg!c8c%   reserve 4 special positions
c8%g!aT#g5@c   Fisher-Yates shuffle
```

Full methodology: [DNAPASSCALCULATION.md](https://github.com/gerivanc/dnapass-password-generator/blob/main/DNAPASSCALCULATION.md).

---

## 📈 Entropy: what the number means

The **"Entropy (estimated)"** value is a charset-based Shannon estimate:

```text
entropy = length × log2(charset size)
charset = 26 upper + 26 lower + 10 digits + 28 special = 90
```

| Length | Estimate (all types on) |
|---|---|
| 12 | ≈ 77.9 bits |
| 16 | ≈ 103.9 bits |
| 20 | ≈ 129.8 bits |

⚠️ This is an **upper bound**, not the real guessing entropy. DNAPass builds passwords from a fixed, public set of sequences, letters come only from A/T/C/G before the case changes, and the minimum-count rules shape the composition. An attacker who knows the algorithm faces fewer possibilities than with a uniformly random password of the same length.

**Recommendation:** 16+ characters for important accounts, **20+** for high-security ones.

---

## 🌐 Web version and PWA

The web generator runs entirely in the browser using the Web Crypto API (`crypto.getRandomValues()`). Passwords are **never sent over the network** and are never stored in the offline cache.

**Install as an app:**

| Platform | How |
|---|---|
| Chrome, Edge, Opera, Brave, Samsung Internet | Click **INSTALL · INSTALAR** on the banner |
| iPhone / iPad | **Share → Add to Home Screen** |
| Safari on macOS | **File → Add to Dock** |
| Other browsers | Browser menu → **Install app** / **Add to Home screen** |

Once installed, DNAPass opens in its own window and works offline.

---

## 🗂 Project structure

```text
dnapass-password-generator/
├── dnapass_password_generator/
│   ├── main.cpp                 # CLI: argument parsing, output, exit codes
│   ├── dnapass_generator.hpp    # public API, GeneratorOptions, policy helpers
│   ├── dnapass_generator.cpp    # sequences, ambiguity map, generation rules
│   ├── secure_random.hpp        # CSPRNG interface
│   └── secure_random.cpp        # BCryptGenRandom / getentropy / rejection sampling
├── tests/
│   └── test_generator.cpp       # CTest suite
├── docs/                        # web generator, interactive readme, PWA files
├── .github/workflows/           # CI and release pipelines
├── CMakeLists.txt
├── DNAPASSCALCULATION.md
├── CHANGELOG.md · RELEASE.md · SECURITY.md · CONTRIBUTING.md · LICENSE.md
└── README.md
```

---

## 🧪 Tests and CI/CD

### Test suite

`ctest` runs the following tests:

| Test | What it checks |
|---|---|
| `generator_policy` | 19,360 passwords (16 toggle combinations × every length 8–128 × 10 runs) against the policy, plus range and chi-square checks on the CSPRNG helpers |
| `cli_version` | `--version` works |
| `cli_length_quiet` | `--length 12 --quiet` works |
| `cli_all_toggles` | `-l 64 --no-uppercase --no-digits` works |
| `cli_rejects_short_length` | `--length 7` is rejected (expected failure) |

To build without tests: `cmake .. -DDNAPASS_BUILD_TESTS=OFF`.

### GitHub Actions workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `cpp-build.yml` — *DNAPass Password Generator CI* | Push / PR to `main` | Builds and tests on Ubuntu, macOS and Windows with GCC and Clang |
| `cmake-single-platform.yml` — *CMake on a single platform* | Push / PR to `main`, manual | Quick hardened build + `ctest` on Ubuntu (read-only token, concurrency, timeout) |
| `cpp-release.yml` — *Publish DNAPass to GitHub Releases* | Tag `v*` (e.g. `v0.1.5`) | Builds on the three platforms and publishes the release |

The `main` branch is protected by a ruleset that requires the `build` check to pass before merging.

---

## 🛡️ Security

- All randomness comes from a CSPRNG: the OS source in the CLI (since **v0.1.5**) and the Web Crypto API on the web (since **v0.1.4**).
- Report vulnerabilities **privately**, following [SECURITY.md](https://github.com/gerivanc/dnapass-password-generator/blob/main/SECURITY.md) — do not open a public issue.

### Supported versions

| Version | Supported |
|---|---|
| 0.1.5 | ✅ |
| 0.1.4 | ✅ web only — upgrade the CLI to 0.1.5 |
| < 0.1.4 | ❌ (non-cryptographic PRNG) |

### Best practices

- **Don't memorize generated passwords** — store them in a password manager such as [Bitwarden](https://bitwarden.com/).
- Memorize only your vault's master password.
- Enable **2FA** (ideally a FIDO2 security key) on critical accounts.
- Never reuse passwords across services.

---

## 🔧 Troubleshooting

| Problem | Fix |
|---|---|
| `cmake: command not found` | `sudo apt install cmake` |
| `g++: command not found` | `sudo apt install g++` |
| `./dnapass_generator: No such file or directory` | Make sure you are in `build/` and the build finished; run `ls`, then repeat `cmake ..` and `cmake --build .` |
| `Permission denied` | `chmod +x dnapass_generator` |
| Program exits with code `1` | The length is outside 8–128 or not a whole number |

---

## ❓ FAQ

**Is the password generated from my DNA?**
No. The sequences are DNA-*inspired* motifs from a fixed list in the source code. No biological or personal data is used.

**Is the web version safe to use?**
Yes. Generation happens locally in your browser with `crypto.getRandomValues()`; nothing is sent to a server.

**Why does the entropy shown seem so high?**
It is a theoretical upper bound based on the character set. See [Entropy: what the number means](#-entropy-what-the-number-means).

**Which length should I choose?**
16 characters or more for important accounts, 20+ for high-security ones.

---

## 🤝 Contributing, license and contact

- **Contributing:** see [CONTRIBUTING.md](https://github.com/gerivanc/dnapass-password-generator/blob/main/CONTRIBUTING.md). Bugs go through the [bug report template](https://github.com/gerivanc/dnapass-password-generator/issues/new/choose).
- **License:** [MIT License](https://github.com/gerivanc/dnapass-password-generator/blob/main/LICENSE.md).
- **Contact:** [ask@gerivan.me](mailto:ask@gerivan.me)

---

<sub>Copyright © 2025-2026 Gerivan Costa dos Santos · 🧬 DNAPass Password Generator</sub>
