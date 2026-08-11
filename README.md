# Feat2Pack — Realizable Adversarial Evasion of ML-Based NIDS at the IoT Edge

Reproducibility artifact for the paper *"Realizable Adversarial Evasion of
Machine-Learning-Based Network Intrusion Detection at the IoT Edge"*
(submitted to IEEE Internet of Things Journal). 

Feature-space adversarial attacks against ML-NIDS report evasion rates near
100%. This artifact reproduces our central result: **most of those
perturbations cannot be compiled into valid network packets**, and realizable
evasion is *bimodal* — an attack either translates almost perfectly or almost
not at all.

<img width="2816" height="1313" alt="fig_1_v1" src="https://github.com/user-attachments/assets/5546f49f-04d5-41da-8214-4c36c13657c1" />


---

## What this artifact provides

**`feat2pack`** — a classifier-directed feature-to-packet translation
operator. Given a malicious capture and a deployed detector, it searches the
space of protocol-valid packet edits for one that evades, and when it fails it
reports *which* condition of the realizability theorem was violated.

The operator is deliberately built so that **no surrogate model appears
anywhere in the loop**. Every candidate is compiled to real packets, gated by
`tshark`, re-extracted with the true feature extractor, and scored by the
deployed detector. No approximation can certify a false success, so the
"your gradients are approximate" objection cannot be raised.

A **random-edit baseline** is included and reported alongside every result.
Without it, a failure to evade is indistinguishable from a weak attacker.

---

## Repository layout

```
feat2pack/
  feat2pack.py            the operator: Jacobian, warm start, compass search,
                          validity gate, C1–C3 diagnosis
  argus_extract.py        Argus-based extractor (UNSW-NB15), invoked via WSL
scripts/
  run_feat2pack.py        end-to-end: build detector, run operator + baseline
  diagnose_pipeline.py    pre-flight checks on a capture before measuring
  build_edge_csv.py       build a labelled feature CSV from attack+benign pcaps
  edge_benchmark_v3.py    Raspberry Pi 5 detection benchmark, thermally gated
  feat2pack_timing.py     translation cost breakdown
tests/
  test_feat2pack.py       14 tests against known ground truth
  stub_env.py             synthetic pipeline used by the tests
results/                  JSON/CSV emitted by the scripts
figures/                  architecture diagram (SVG)
paper/
  main.tex                 manuscript source (IEEEtran, journal, two-column)
  refs.bib                 bibliography, 53 Q1-journal entries
```

`nids_pipeline.py` (the NFStream extractor, packet editor and validity gate)
is **not redistributed here**; it is the authors' pipeline and is available on
request. The three functions this artifact requires from it are `extract`,
`check_valid` and `_forward_map`.

---

Dataset acquisition, the attacker/victim addressing used to cut each
per-family capture, and how to build the feature CSVs are documented in
[`DATA.md`](DATA.md).

## Datasets

Three public datasets. None are redistributed here; download them from the
sources below under their own terms.

| Dataset | Source |
|---|---|
| CIC-IDS2017 | <https://www.unb.ca/cic/datasets/ids-2017.html> |
| UNSW-NB15 | <https://research.unsw.edu.au/projects/unsw-nb15-dataset> |
| Edge-IIoTset | IEEE DataPort (Ferrag et al., 2022) |

### Files each experiment consumes

| Family | Source capture (as downloaded) | Working pcap | Feature CSV |
|---|---|---|---|
| Botnet | `Friday-WorkingHours.pcap` | `bot_only.pcap` | `friday_botnet_features_am1.csv` |
| Port Scan | `Friday-WorkingHours.pcap` | `portscan_small.pcap` | `portscan_ds.csv` |
| DDoS | `Friday-WorkingHours.pcap` | `ddos_small.pcap`, `ddos_benign.pcap` | `ddos_feat2pack_ds.csv` † |
| VulnScan | `Vulnerability scanner attack.pcap` | `vs_small.pcap`; benign from `Normal traffic/` | `vs_ds.csv` † |
| Exploits | UNSW `17-2-2015/*.pcap` | `unsw_exploits.pcap` | `unsw_argus.csv` |
| Reconnaissance | UNSW `17-2-2015/*.pcap` | `recon_only.pcap` | `recon_ds.csv` † |

† built by `build_edge_csv.py`; the others are extractor output over the
corresponding capture.

### Preparing the working captures

The working pcaps are **per-attack slices** of the full day captures, not
files you download. Cut them with `slice_attack` from the authors' pipeline:

```python
from nids_pipeline import slice_attack
slice_attack("Friday-WorkingHours.pcap", "portscan_small.pcap",
             attacker_ip="172.16.0.1", victim_ip="192.168.10.50")
```

Attacker and victim addresses follow each dataset's published ground
truth and **differ per family**; there is no single CIC-IDS2017 attacker
address. Port Scan and DDoS originate from `172.16.0.1` against
`192.168.10.50`, while Botnet originates from `205.174.165.73`.
UNSW-NB15 attacks originate from the `175.45.176.0/24` subnet, which is
why the UNSW runs pass `--attacker-ip "175.45.176." --label-mode ip`.
The authoritative per-family table, including which capture pairs with
which CSV, is in [`DATA.md`](DATA.md).

### Building the labelled CSVs

```bash
python scripts/build_edge_csv.py \
    --attack vs_small.pcap \
    --benign "Normal traffic/Modbus/Modbus.pcap" \
    --benign "Normal traffic/Distance/Distance.pcap" \
    --label VulnScan --out vs_ds.csv
```

Attack flows come from the attack capture and benign flows from separate
benign captures of the same collection. Check the printed class balance: a
detector trained on one class will flag everything, and any "resistance"
measured against it is meaningless.

The Raspberry Pi 5 benchmark needs only `friday_botnet_features_am1.csv`;
no captures are required.

## Installation

```bash
python -m pip install -r requirements.txt
```

`tshark` must be on `PATH` (or set the `TSHARK` environment variable). The
artifact resolves it automatically on Linux, macOS and Windows.

For the UNSW-NB15 experiments only, Argus is required. On Windows it is
invoked through WSL:

```bash
wsl sudo apt update && wsl sudo apt install -y argus-server argus-clients
wsl bash -lc "command -v argus ra"      # must print two paths
```

---

## Compiling the manuscript

`paper/main.tex` is the submitted IEEEtran source (journal, two-column,
target $\le 14$ pages). To compile:

1. Upload `paper/main.tex` and `paper/refs.bib` to a LaTeX environment
   (Overleaf or a local TeX distribution). Compile with pdfLaTeX.
2. Place figures. New figures use `figs/…`
   (`figs/feat2pack_architecture.pdf`, `figs/ws_before.png`,
   `figs/ws_after.png`); five pre-existing figures are referenced bare
   (`fig_jacobian_norms.pdf`, `fig_realizability_gap.pdf`,
   `fig_transfer.pdf`, `fig_adaptive.pdf`, `fig_rddet.pdf`) and must sit
   in the project root unless you add `\graphicspath{{figs/}}` and strip
   the prefix from the new ones. This mismatch is the most likely cause
   of a first-build failure.
3. Compile pdfLaTeX → BibTeX → pdfLaTeX → pdfLaTeX (citations and
   cross-references need the repeated passes).

The architecture figure (`figures/feat2pack_architecture.svg`) needs
converting to PDF first, e.g. `inkscape feat2pack_architecture.svg
--export-type=pdf` or `rsvg-convert -f pdf -o
feat2pack_architecture.pdf feat2pack_architecture.svg`.

---

## Quick start

Verify the operator against known ground truth before touching real data:

```bash
python tests/test_feat2pack.py
```

This constructs synthetic pipelines whose Jacobians and decision boundaries
are known analytically, and checks that the operator recovers them and
diagnoses each resistance regime correctly. All 14 tests should pass.

Then run one attack family end to end:

```bash
python scripts/diagnose_pipeline.py --pcap portscan_small.pcap --csv portscan_ds.csv
python scripts/run_feat2pack.py     --pcap portscan_small.pcap --csv portscan_ds.csv \
                                    --detector NN --budget 20
```

Always run `diagnose_pipeline.py` first. It verifies that the capture parses
cleanly, that flow keys are unique, that the identity edit round-trips, and
that the detector actually flags the traffic. Skipping it is the most common
way to produce a meaningless result.

---

## Reproducing the paper

| Paper item | Command |
|---|---|
| Table: operator vs. random, six families | `run_feat2pack.py` once per family (below) |
| Table: Raspberry Pi 5 edge deployment | `edge_benchmark_v3.py --only {RF,XGB,LR,NN}` |
| Figure: Wireshark before/after | `tshark -r ps_pad.pcap -Y "_ws.malformed" -V` |
| Translation cost breakdown | printed by `run_feat2pack.py` |

Per family:

```bash
# CIC-IDS2017
run_feat2pack.py --pcap bot_only.pcap      --csv friday_botnet_features_am1.csv
run_feat2pack.py --pcap portscan_small.pcap --csv portscan_ds.csv
run_feat2pack.py --pcap ddos_small.pcap     --csv ddos_feat2pack_ds.csv

# Edge-IIoTset  (build the CSV first)
build_edge_csv.py --attack vs_small.pcap --benign Modbus.pcap --benign Distance.pcap \
                  --label VulnScan --out vs_ds.csv
run_feat2pack.py --pcap vs_small.pcap --csv vs_ds.csv

# UNSW-NB15  (Argus extractor)
run_feat2pack.py --pcap unsw_exploits.pcap --csv unsw_argus.csv \
                 --extractor argus --attacker-ip "175.45.176." --label-mode ip
run_feat2pack.py --pcap recon_only.pcap --csv recon_ds.csv --extractor argus
```

All runs use `--detector NN --budget 20`.

### Expected results

| Dataset | Family | Feat2Pack ASR | Random ASR | rank(J) | Blocked |
|---|---|---|---|---|---|
| CIC-IDS2017 | Botnet | 1.000 | 1.000 | 2 | — |
| Edge-IIoTset | VulnScan | 1.000 | 1.000 | 2 | — |
| CIC-IDS2017 | Port Scan | 0.000 | 0.000 | 1 | `pad` |
| CIC-IDS2017 | DDoS | 0.000 | 0.000 | 2 | — |
| UNSW-NB15 | Exploits | 0.004 | 0.003 | 1 | — |
| UNSW-NB15 | Reconnaissance | 0.002 | 0.000 | 2 | — |

Small deviations are expected: NFStream and Argus versions differ, and compass
search is deterministic only for a fixed capture and detector seed.

### Runtime

Each evaluation is a full compile → validate → re-extract cycle, so runs are
measured in **minutes to hours**, not seconds. On a workstation, 20 evaluations
took 24 min (7.8 MB capture) to 69 min (87 MB). Packet rewriting dominates at
73–92% of the cost; re-extraction is 4–22%.

---

## Design decisions worth knowing

**Differential validity gate.** An edit is invalid only if it introduces
malformed frames the *original* capture did not already have. This matters:
`unsw_exploits.pcap` contains 1021 malformed frames before any editing. An
absolute gate would reject every edit and manufacture a spurious
validity-bounded verdict.

**Logit-scale margins.** The decision normal `w` and margin `m` are computed on
the logit scale, not on probabilities. Probabilities saturate at confident
predictions, which flattens the search surface and drives the finite-difference
gradient to zero.

**Deterministic edits.** `apply_edit(θ, x)` is a function of θ. The random
padding used as a baseline is kept separate, because a stochastic edit map has
no well-defined Jacobian.

**Validity is diagnosed before geometry.** If a primitive's Jacobian probe is
rejected by the validity gate, its column of `J` is zero. Testing geometry
first would misreport that C3 failure as a C2 (direction) failure.

---

## Known limitations

Stated here as they are in the paper.

- **Naive padding.** Padding appends inert bytes. For scan traffic probing
  service ports, the result fails application-layer dissection — the frame is
  a valid IP/TCP datagram but not a valid DNS message. A protocol-aware
  adversary constructing well-formed payloads would not trip this gate.
- **First-order model.** The reachable set is treated as `col(J)`, a linear
  approximation over the whole valid edit box. Our DDoS case shows this bound
  is loose: it predicts an evasion the operator does not find.
- **Forward-only, single-flow adversary.** Multi-flow and stateful
  manipulation is out of scope and would enlarge the controllable feature set.
- **Extractor-specific.** Feature definitions shape `col(J)`. Quantitative gaps
  may differ under other extractors, though the qualitative structure does not.
- **Budget.** Results use 20 evaluations per family. A larger budget could
  find evasions the compass search missed; `--budget` is exposed for this.

---

## Citation

See `CITATION.cff`. Please cite the paper rather than this repository alone.

## License

MIT — see `LICENSE`. The datasets (CIC-IDS2017, UNSW-NB15, Edge-IIoTset) are
distributed by their respective owners under their own terms and are not
included here.
