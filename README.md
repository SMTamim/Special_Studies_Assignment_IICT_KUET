# Assignment 3: Zero-Knowledge Proofs & Oblivious Transfer in Federated Learning
**MIT-BIH arrhythmia beats · 1D-CNN · 10 hospitals** (extends Assignment 2)

This repository contains a federated-learning prototype for 5-class ECG beat classification (AAMI N/S/V/F/Q). It adds two building blocks to FedAvg:

1. **A zero-knowledge norm-bound proof.** Each hospital proves that its model update is bounded, `‖Δ‖₂ ≲ C`, and the server never sees the update to check it. Boosted, noisy, forged, replayed or impersonated updates are rejected **before** aggregation.
2. **1-out-of-N oblivious transfer.** Each hospital uses OT to privately fetch a zero-sum aggregation mask. The server then sees only masked updates and learns nothing but their **sum**.

Every cryptographic primitive is implemented from scratch in Python over a 2048-bit Schnorr group, with `gmpy2` used for modular exponentiation when it is available. The code is written to be read, not deployed: it is a prototype and has not been audited.

## Repository layout
```
Assignment_3_ZKP_OT_FL_MITBIH.ipynb   # the whole pipeline: data → Phase A (ZKP) → Phase B (OT) → Phase C (FL) → results
README.md
results/                              # created by the notebook: CSV tables, summary.json, README_tables.md
  figures/                            # A1…A2 (ZKP), B1…B2 (OT), C1…C5 (FL) plots
```

## Reproduction (Google Colab)
1. Open the notebook in Colab and select **Runtime → Change runtime type → T4 GPU**.
2. Run **Runtime → Run all**. The first cell installs `wfdb` and `gmpy2` if they are missing. The MIT-BIH database (~100 MB) downloads automatically from PhysioNet.
3. Expect roughly **35–45 min** on a free T4. Most of that is Phase C: 6 federated runs × 25 rounds, with single-threaded big-integer cryptography.
4. The last cell writes the metrics tables to `results/README_tables.md` and bundles all figures and CSVs into `results.zip`.

For a 5-minute smoke test, set `quick=True` in the configuration cell (3 rounds, 1 local epoch). Every number in the notebook depends on the `CFG` dict, and the seed is fixed (`seed=42`).

## Protocol design

### Phase A: zero-knowledge norm-bound proof (commit → challenge → prove)
| Step | Hospital *k* | Server |
|---|---|---|
| 1 | Trains locally and clips `‖Δ‖ ≤ C` (honest hospitals). Quantises `u = round(2¹⁶Δ)` and sends `h_k = H(upload)`. | Collects every `h_k`. |
| 2 | | Publishes seed `σ = H(round ‖ model ‖ h_1..h_K)` and expands it into a Rademacher matrix `A ∈ {±1}^{64×d}`. |
| 3 | Computes the sketch `y = A·u` (Johnson–Lindenstrauss: `E‖y‖² = 64‖u‖²`). Sends Pedersen commitments `Cy_j = g^{y_j}h^{r_j}` and `Cs_j = g^{y_j²}h^{t_j}`, plus a NIZK proof. | |
| 4 | | Verifies the Schnorr signature, the hash, the proof and the sketch binding, then aggregates the accepted uploads. |

**The proof** is made non-interactive with Fiat–Shamir. Its context includes the round, the hospital, `h_k` and `σ`, so a proof cannot be replayed in another round or by another hospital. It combines:
* **Square proofs**, one Σ-protocol per coordinate, showing `Cs_j = Cy_j^{y_j} h^{t_j − r_j y_j}`.
* **A range proof** that `T − Σy_j² ∈ [0, 2^L)`, where `T = γ·k·(C·2¹⁶)²` and `γ = 2`. It works by bit decomposition: bit commitments `B_i` satisfy `∏B_i^{2^i} = g^T/∏Cs_j`, and each bit carries a CDS OR-proof that it is 0 or 1.
* **A Schnorr signature** under the hospital's registered key, which gives authenticity.

**Binding the sketch to the real update:**
* **FedAvg + ZKP.** The hospital reveals its openings `r_j`, and the server checks `Cy_j = g^{(Au)_j}h^{r_j}` for each hospital individually.
* **FedAvg + ZKP + OT.** The check runs homomorphically on the aggregate: `∏_k Cy_{k,j}^{n_k} = g^{(AΣn_k u_k)_j} h^{Σn_k r_{k,j}}`. The randomness sums are masked as well.

**Cost:** about 0.3 s to prove, about 0.3 s to verify, and a proof of about 52 KB, compared with 472 KB for the float32 update. The timings are from a desktop CPU with gmpy2, so expect Colab to be somewhat slower. The full proof would need about 10⁵ product proofs; the sketch reduces this to **O(k)** public-key operations.

### Phase B: 1-out-of-N OT (Chou–Orlandi "simplest OT", generalised)
| | |
|---|---|
| S → R | `A = g^a` |
| R → S | `B = g^b·A^c` (c = secret choice) |
| S → R | `E_i = Enc_{k_i}(m_i)` with `k_i = H(A, B, i, (B·A^{-i})^a)`, for i = 0…N−1 |
| R | `k_c = H(A, B, c, A^b)` decrypts `E_c` only |

* **Receiver privacy is information-theoretic.** `B` is uniform for every `c`. The notebook shows that one transcript is consistent with all N choices, and that a curious-sender classifier scores at chance.
* **Sender privacy rests on CDH in the random-oracle model.** The receiver decrypts only `E_c`. HMAC tags reject the other items, and their XOR "decryptions" differ from the true items in about 50 % of their bits.

**OT-delivered zero-sum masks (secure aggregation):**
* Each round, a non-colluding *mask dealer* draws seeds `s_0..s_{K−1}`. Slot `j = (s_j, s_{j+1})` gets the mask `m_j = PRG(s_j) − PRG(s_{j+1})`, so the masks telescope: `Σ_j m_j = 0`.
* Hospital *k* fetches slot `π(k)` through OT. The permutation `π` comes from a key that only the hospitals share.
* The server receives `n_k·u_k + m_{π(k)}`, which is uniform in ℤ₂⁶⁴. The masks cancel in the sum.
* If a hospital's proof is rejected, its slot is revealed and the dealer supplies that mask, so the server can still unmask the sum of the accepted uploads.

### Phase C: the three systems
| | Plain FedAvg | FedAvg + ZKP | FedAvg + ZKP + OT |
|---|---|---|---|
| Server sees individual updates | yes | yes | **no** (sum only) |
| Validity check | none | signature + hash + ZK proof + per-hospital binding | signature + hash + ZK proof + aggregate binding |
| Rejected update | n/a | dropped | dropped; its mask is cancelled via the dealer |

**Threat model in the experiments.** Hospitals 2, 3 and 8, holding about 29 % of the data, are Byzantine:
* **boost**: the update ×10, a model-replacement attack.
* **signflip**: the update × −5.
* **noise**: Gaussian noise with norm 10·C.

Section C.5 also tests protocol-level cheating: tampered proofs, impersonation, replay, fake squares, non-binary bits and sketch lies.

`C` is the median honest update norm measured in the clean Plain-FedAvg pilot run. It is public and fixed before the secure runs.

## Security assumptions
* **Cryptographic hardness.** DL and CDH are hard in the 2048-bit Schnorr group, whose 256-bit prime-order subgroup gives about 112-bit security. The parameters are derived from a public seed, and `h` is hashed into the group, so nobody knows `log_g h`. SHA-512 and SHAKE-256 are modelled as random oracles.
* **Parties.** The aggregation server and the mask dealer are **honest-but-curious and do not collude**. Hospitals may be **Byzantine** with respect to integrity, but are honest-but-curious with respect to privacy. Public keys and sample counts `n_k` are registered out of band.
* **What is proven.** The proof covers the **norm bound only**, up to a JL slack of about √γ. It says nothing about the correctness of training. A malicious update that stays inside the bound (for example, a small sign-flip) is accepted, but its influence is capped.
* **Accountability gap in ZKP+OT mode.** A sketch lie is detected in the aggregate and the round is **aborted**, but the liar cannot be named without unmasking. ZKP-only mode attributes cheaters, at the price of the server seeing every update.

## Results
Setup: 10 hospitals with a Dirichlet split (α = 0.5), 25 rounds × 2 local epochs, run on a Google Colab T4. The final global model is evaluated on the held-out 20 % test set. In the attack runs, hospitals 2, 3 and 8 are Byzantine (boost / signflip / noise).

### Classification metrics (global test set, final model)

| System | Acc | Bal. Acc | Prec (macro) | Rec (macro) | F1 (macro) | Prec (wtd) | Rec (wtd) | F1 (wtd) | ROC-AUC |
|---|---|---|---|---|---|---|---|---|---|
| Plain FedAvg (clean) | 0.9865 | 0.8775 | 0.9647 | 0.8775 | 0.9161 | 0.9863 | 0.9865 | 0.9859 | 0.9937 |
| Plain FedAvg (attack) | 0.9760 | 0.7494 | 0.9652 | 0.7494 | 0.8151 | 0.9758 | 0.9760 | 0.9731 | 0.9808 |
| FedAvg+ZKP (attack) | 0.9835 | 0.8502 | 0.9663 | 0.8502 | 0.8977 | 0.9832 | 0.9835 | 0.9824 | 0.9916 |
| FedAvg+ZKP+OT (attack) | 0.9825 | 0.8359 | 0.9742 | 0.8359 | 0.8895 | 0.9824 | 0.9825 | 0.9810 | 0.9907 |
| FedAvg+ZKP (clean) | 0.9854 | 0.8680 | 0.9622 | 0.8680 | 0.9087 | 0.9851 | 0.9854 | 0.9847 | 0.9942 |
| FedAvg+ZKP+OT (clean) | 0.9848 | 0.8556 | 0.9688 | 0.8556 | 0.9024 | 0.9847 | 0.9848 | 0.9839 | 0.9942 |

### Overhead and robustness

| System | ZKP prove (s/hospital/round) | ZKP verify (s/round, server) | OT + mask (ms/hospital/round) | OT transfer (KB/hospital/round) | Upload (MB/hospital/round) | Malicious rejection | Honest false rejection | Aborted rounds |
|---|---|---|---|---|---|---|---|---|
| Plain FedAvg (clean) | – | – | – | – | 0.472 | – | 0.0 % | 0 |
| Plain FedAvg (attack) | – | – | – | – | 0.472 | 0.0 % | 0.0 % | 0 |
| FedAvg+ZKP (attack) | 0.316 | 3.259 | – | – | 1.001 | 100.0 % | 0.0 % | 0 |
| FedAvg+ZKP+OT (attack) | 0.343 | 3.010 | 28.6 | 1.44 | 1.001 | 100.0 % | 0.0 % | 0 |
| FedAvg+ZKP (clean) | 0.284 | 3.403 | – | – | 1.001 | – | 0.0 % | 0 |
| FedAvg+ZKP+OT (clean) | 0.312 | 2.999 | 27.8 | 1.44 | 1.001 | – | 0.0 % | 0 |

### Protocol-level attacks

| Attack | FedAvg+ZKP | FedAvg+ZKP+OT |
|---|---|---|
| honest (baseline) | accepted ✔ | accepted ✔ |
| tampered proof response | rejected (ZKP: Σ-protocol check failed) | rejected (ZKP: Σ-protocol check failed) |
| impersonation (wrong key) | rejected (signature) | rejected (signature) |
| replayed proof from round r-1 | rejected (signature) | rejected (signature) |
| fake squares (Σ-lie) | rejected (ZKP: Σ-protocol check failed) | rejected (ZKP: Σ-protocol check failed) |
| non-binary bit (range-lie) | rejected (ZKP: Σ-protocol check failed) | rejected (ZKP: Σ-protocol check failed) |
| sketch lie + boosted ×20 upload | rejected (binding: sketch ≠ A·u) | round aborted (aggregate binding check) |

### Key findings
* **The attack hurts the minority classes the most.** Under attack, Plain FedAvg loses 0.101 macro-F1 (0.9161 → 0.8151) and 0.128 macro-recall. Accuracy drops only 1 point (0.9865 → 0.9760), because the majority N class still dominates.
* **The ZKP rejected every malicious update and no honest one.** Over 75 malicious and 175 honest submissions per attacked run, the rejection rate was 100 % and the false-rejection rate 0 %, with no aborted rounds. FedAvg+ZKP recovers macro-F1 to 0.8977, and FedAvg+ZKP+OT to 0.8895.
* **Some performance is still lost under attack, because rejecting the three Byzantine hospitals also removes their (about 29 %) share of the training data.** Compared with the matching clean run, the attacked runs score 0.011 (ZKP) and 0.013 (ZKP+OT) lower in macro-F1.
* **The defence costs little accuracy without attackers.** Honest clipping to *C* and 16-bit fixed-point quantisation cost 0.007 (ZKP) and 0.014 (ZKP+OT) macro-F1 against Plain FedAvg. Weighted F1 stays within 0.002, and ROC-AUC is slightly higher (0.9942 vs 0.9937).
* **Hiding the updates costs very little.** OT and mask expansion add about 28 ms and 1.44 KB per hospital per round, against about 0.3 s of proving per hospital.
  * In the ZKP+OT runs, the server verifies a round in 3.0 s, compared with 3.3–3.4 s for ZKP-only, because it no longer recomputes each hospital's sketch.
  * Uploads grow from 0.47 MB to 1.0 MB per hospital per round. That comes from the int64 quantised or masked update plus a proof of about 52 KB.
* **Protocol-level cheating is always caught.** Tampered proofs, impersonation, replay, fake squares and non-binary bits are all rejected in both modes. A sketch lie is attributed to its sender in ZKP mode. In ZKP+OT mode it aborts the round: the lie is detected and nothing poisoned is aggregated, but the cheater cannot be named.

**Figures (`results/figures/`):**
* `A1_zkp_acceptance_curve.png`: acceptance rate vs. update norm, and the JL sketch scatter.
* `A2_zkp_cost_vs_k.png`: proof time and size vs. sketch size.
* `B1_ot_sender_privacy.png`: decryption matrix.
* `B2_ot_cost_vs_N.png`: OT cost vs. N.
* `C1_learning_curves.png`
* `C2_confusion_matrices.png`
* `C3_rejection_map.png`
* `C4_overhead.png`
* `C5_final_comparison.png`

## Limitations and future work
* Pure-Python big-integer cryptography is slow. Moving to Ristretto255 elliptic curves with Bulletproofs would shrink proofs to a few KB and cut proof and verification time by 10–100×.
* A norm bound caps an attacker's influence but cannot tell an honest update from a malicious one of the same size. Robust aggregation over masked data, or zk-proofs of correct training, would close that gap.
* The test split is intra-patient (as in Assignment 2), so absolute scores are optimistic. All results come from a single seed.
