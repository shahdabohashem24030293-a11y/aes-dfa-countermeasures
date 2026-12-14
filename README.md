# DFA Countermeasures for T-box AES (Hamming and Parity Signatures)

CS311 Individual Final Project - Phase 2

## Paper
F. E. Potestad-Ordonez, E. Tena-Sanchez, A. J. Acosta-Jimenez, C. J. Jimenez-Fernandez, R. Chaves,
"Design and Evaluation of Countermeasures Against Fault Injection Attacks and Power Side-Channel Leakage Exploration for AES Block Cipher",
IEEE Access, vol. 10, pp. 65548-65561, 2022.
DOI: https://doi.org/10.1109/ACCESS.2022.3183764

## What this project does
Implements the paper's four fault-detection schemes for T-box AES-128 (Hamming, Par_sig, Hamming_Total, Par_sig_Total),
injects random faults, and measures how many faults each scheme detects (fault coverage).

## How to run
1. Open `AES_DFA_Countermeasures.ipynb` in Google Colab (File > Upload notebook, or open it from GitHub).
2. Click Runtime > Run all (about 20 seconds).
3. The last cell runs 8 unit tests and should print `OK`.

No external libraries are needed (Python 3.9+), so there is no requirements.txt.

## Sample output
- FIPS-197 test vector: key `2b7e151628aed2a6abf7158809cf4f3c`, plaintext `3243f6a8885a308d313198a2e0370734`
  gives ciphertext `3925841d02dc09fbdc118597196a0b32` in all schemes.
- Coverage (seed 1, 2000 faults per type): Hamming 30.8%, Par_sig 25.9%, Hamming_Total 87.0%, Par_sig_Total 84.5%.
- Single-bit faults on the T-box output are detected 100% by all four schemes.

## Tests
8 unit tests inside the notebook: S-box values, FIPS-197 vectors with no false alarms, signature properties,
all single-bit T-box faults detected, the paper's undetected Hamming fault (0xE00000), and campaign ordering.

## Differences from the paper
- No hardware: FPGA area/frequency, the ChipWhisperer glitch experiment and the TVLA power analysis are not reproduced.
- The paper does not publish its fault set, so I used my own fault model (T-box output, state matrix, AddRoundKey).
  My overall coverage is lower than the paper's 98.5-100%. Results are reported as measured.
- Only AES-128 encryption is implemented.
- Written from the paper's equations and FIPS-197; no existing implementation was copied.
