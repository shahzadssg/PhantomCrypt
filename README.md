# PhantomCrypt

Research code for the paper *PhantomCrypt: Content Deniability, Existence Deniability, and Hidden Secrets under a Post-Quantum Envelope* (under submission). The notebook contains the construction and every experiment in Section 8 of the paper.

PhantomCrypt protects a message against an adversary who watches the channel and later coerces the user into handing over every key on the device. It targets three properties (paper Section 3):

- **Content deniability (CD, Definition 2).** The true message `m*` and `ℓ` decoys sit in one container with `ℓ+1` record keys. A coercer holding every key cannot tell which opening is true.
- **Existence deniability (ED, Definition 3).** The transmitted object is one ML-KEM-768 ciphertext plus one AES-256-GCM frame of fixed length. It is indistinguishable from standard hybrid encryption of a uniform payload of the same length.
- **Secret-existence hiding (SEH, Definition 4).** The coerced view (ciphertext plus every key) is indistinguishable from the view of a plain-mode user who holds no deniable secret. A coercer who demands "one more key" has no evidence that one exists. SEH implies CD (Proposition 1).

The field is `p = 2^256 − 2^32 − 977`. All oracles use SHA3-256 with distinct domain labels. The IE threshold is `k = 5` throughout.

---

## Construction in one paragraph

Theorem 4 composes three parts: a symmetric container, a designation channel that looks uniform without its secret, and a KEM/AEAD envelope. PhantomCrypt instantiates them as follows (paper Section 5). A **slot-randomised False-Bottom Encryption (FBE)** container stores every message as a record in a uniformly random free slot of a fixed array. The array holds a shared pool of 5 elements, `ℓ_max + 1 = 11` exclusive slots, and one reserved slot. A **masked Invisible Encryption (IE)** channel derives a field element `v` from the unmodified cover text and a seed `x0`. The constant term is masked as `P(0) = m* + H_mask(x0)`. The channel writes `v` into the reserved slot. In the plain mode the reserved slot stays uniform. One AES-256-GCM frame under ML-KEM-768 carries the whole array.

| Object                 | Lives where                      | Under coercion                                            |
| ---------------------- | -------------------------------- | --------------------------------------------------------- |
| `sk_den = (x0, k)`     | memorised or kept off the device | never on the device, and no evidence that it exists (SEH) |
| `dk_i = (sk_kem, κ_i)` | on the device, `ℓ+1` of them     | all surrendered                                           |

`dec(C, key)` is the single decryption algorithm (paper Section 2.1). It has one key slot and one arity. A key holds either the seed or one record key, and the call looks the same either way.

---

## Changes from the earlier prototype

| Change | Reason |
| --- | --- |
| Records go into uniformly random free slots of a fixed container | The earlier container appended each record at the end and inserted `m*` first. Picking the key with the lowest fresh index found the true key in 100% of trials (paper Section 8.5). Notebook Section 6.1 reproduces the attack and the fix. |
| Mask on the IE constant term | Makes the seed-to-message map an exactly uniform random function in the random oracle model (Lemma 6). Removes the need for the earlier cover-frequency condition. |
| One AEAD frame, IE share in a reserved slot | A separate frame for the share is a component that no surrendered key explains, which breaks SEH (paper Sections 8.2 and 9.3). |
| Plain mode `encrypt_plain` | The innocent baseline for SEH. |
| Default seed of `256 + 130 = 386` bits | Statistical tier for 64-bit security against any adversary who knows the whole hash function, quantum ones included (Theorem 7, Table 2). A 256-bit seed gives the computational tier only. |

---

## Files

| File | Contents |
| --- | --- |
| `PhantomCrypt_implementation.ipynb` | Construction and all experiments in paper Section 8. |
| `build_corpus.ipynb` | Fetches the nine Wikipedia articles into `corpus.pkl`. |
| `corpus.pkl` | The corpus used in the paper (public Wikipedia text, CC BY-SA). |
| `fig_threshold.png` | Figure 4, as written by notebook Section 6.5. |
| `LICENSE` | License text. |

The corpus consists of these English Wikipedia articles, fetched as plain text through the MediaWiki API and used without edits: Cryptography, Quantum mechanics, Climate change, Roman Empire, Photosynthesis, Artificial intelligence, World War II, Albert Einstein, History of the Internet.

---

## Requirements

Python 3.10 or later:

```bash
pip install numpy matplotlib pycryptodome kyber-py jupyter
```

`kyber-py` provides a pure-Python ML-KEM-768 and `pycryptodome` provides AES-256-GCM. The small-field experiments run without them. The envelope cells skip themselves if either is missing.

The paper's numbers come from Python 3.12 on an Intel Core i5-1135G7.

---

## Running

```bash
jupyter notebook PhantomCrypt_implementation.ipynb
```

Run the cells top to bottom. Or run everything headless:

```bash
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=3000 PhantomCrypt_implementation.ipynb --output executed.ipynb
```

Notebook Sections 6.3 (exact enumeration) and 6.5 (threshold) take several minutes each on a laptop.

### What each section reproduces

| Notebook section | Paper item | Expected result |
| --- | --- | --- |
| 5.1 | Correctness (Section 5.4, Appendix A) | assertions pass for all 6 decoy orders and for the plain mode |
| 6.1 | Layout attack (Section 8.5) | legacy container 1.000, slot-randomized 0.248 at `ℓ = 3`, 2,000 trials (baseline 0.25, standard error 0.010) |
| 6.2 | SEH object shape (Definition 4) | real and plain views have the same shape, and no key references the reserved slot |
| 6.3 | Table 6 (Section 8.4) | 0.078, 0.061, 0.013, 0.007 at `m = 0` |
| 6.4 | Lemma 6 | masked distance at the sampling-noise floor |
| 6.5 | Table 7 and Figure 4 (Section 8.6) | advantage 0.57, 0.33, 0.26, 0.18, 0.16, 0.04 for `s = −3, −1, 0, 1, 3, 4` at `p = 251`, `k = 3`, `ℓ = 2`, 150 trials per row |
| 6.6 | Proposition 9 | mean of 249 trials to find a fake seed at `p = 251` (expected about `p`) |
| 6.7 | Table 4 (fixed layout), Table 5 (measured row), Section 8.2 | 1660 bytes for `ℓ = 1, 3, 5, 10`, and overlapping byte-histogram χ² values for real and reference ciphertexts around 255 |
| 6.8 | Table 3 (Section 8.1) | machine-dependent timings, see below |
| 6.9 | Covers (Section 8.7) | 103,191 tokens, every non-overlapping window of 50 to 2000 words admissible at `k = 5` |

The small prime `p = 251` in notebook Sections 6.3 to 6.6 lets the code enumerate every seed. At 256 bits that is impossible, which is the point of the threshold theorem.

### Wire length

The wire length is `1088 + 12 + 16 + 17 · 32 = 1660` bytes for every `ℓ ≤ 10`: the ML-KEM-768 ciphertext, the GCM nonce, the GCM tag, and 17 field elements (5 pool, 11 exclusive, 1 reserved). In general it is `1088 + 28 + 32(ℓ_max + 7)`. The notebook measures the `ℓ_max = 10` row. The other rows of Table 5 (the AES-only and hybrid baselines, and `ℓ_max = 15, 31, 63`) follow from this accounting. Changing `ELL_MAX` in notebook Section 5 changes the container size accordingly.

The "two frames" row of Table 4 comes from an earlier prototype that carried the IE share in its own frame. That prototype is not part of this artifact, and the notebook does not reproduce that row.

### Timings

Table 3 reports the best of five runs at `k = 5` and `ℓ = 3` on the machine above:

| Operation | time (ms) |
| --- | --- |
| Baseline hybrid encryption (32-byte payload) | 6.69 |
| PhantomCrypt encryption | 8.57 |
| Decryption with `sk_den` | 9.59 |
| Decryption with a decoy key | 7.77 |

Expect different absolute numbers on other machines. The pure-Python ML-KEM dominates every row.

---

## Reproducibility notes

- Wikipedia articles change. A fresh `build_corpus.ipynb` run reproduces the result, not the exact token and window counts. The bundled `corpus.pkl` is the one the paper uses.
- Wire sizes assume a 96-bit GCM nonce and a 16-byte tag.
- Randomised experiments use fixed seeds where the paper reports a number. Timings and χ² values vary from run to run.

---

## Limitations

- **Research prototype.** Not constant-time, not optimised, not audited, not hardened.
- **No efficient faking of the seed.** Finding a fake seed costs about `p` hash evaluations (Proposition 9). The scheme answers a demand for the seed through SEH, not through faking. The one-time-pad baseline of paper Section 4.1 does allow faking but is not implemented here.
- **Document layer not implemented.** Each opening is one 256-bit field element. For larger payloads the paper describes standard KEM-DEM use, where each opening is a document key. The artefact implements the 256-bit openings only.
- **ED scope.** ED covers the transmitted object only. It does not resist traffic analysis, and it assumes the cover text looks unremarkable.
- **CD hides designation, not content.** The coercer sees every opening, `m*` included. The scheme helps only when `m*` is a plausible member of the decoy set.
- **SEH needs plain-mode users.** If only people with something to hide run the software, its presence is evidence by itself.
- **Seed reuse leaks message differences** (Lemma 10). Ratchet the seed per message, `x0' = H(x0 || C)`. The notebook does not implement the ratchet.

---

## Security disclaimer

PhantomCrypt is provided for research and evaluation only. Do not rely on it to protect anyone in a real coercion or high-risk situation. Deniable encryption can fail for reasons outside the cryptography, such as operational mistakes, device forensics, implausible decoys, or legal regimes that punish suspected deniability.

---

## License

MIT. See `LICENSE`.
