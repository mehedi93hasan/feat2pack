# Datasets

Three public datasets are required. **None are redistributed here** — each is
released by its owners under their own terms and must be downloaded directly.

| Dataset | Source |
|---|---|
| CIC-IDS2017 | https://www.unb.ca/cic/datasets/ids-2017.html |
| UNSW-NB15 | https://research.unsw.edu.au/projects/unsw-nb15-dataset |
| Edge-IIoTset | https://ieee-dataport.org/documents/edge-iiotset-new-comprehensive-realistic-cyber-security-dataset-iot-and-iiot-applications |

---

## What you need, per result

Each row of the paper's operator-vs-random table needs one **capture** and one
**feature CSV**. The capture is what gets edited; the CSV trains the detector.
They must describe the same attack, or the detector will flag nothing.

| # | Dataset | Capture | Feature CSV | Extractor |
|---|---|---|---|---|
| 1 | CIC-IDS2017 | `bot_only.pcap` | `friday_botnet_features_am1.csv` | NFStream |
| 2 | CIC-IDS2017 | `portscan_small.pcap` | `portscan_ds.csv` | NFStream |
| 3 | CIC-IDS2017 | `ddos_small.pcap` | `ddos_feat2pack_ds.csv` | NFStream |
| 4 | Edge-IIoTset | `vs_small.pcap` | `vs_ds.csv` | NFStream |
| 5 | UNSW-NB15 | `unsw_exploits.pcap` | `unsw_argus.csv` | Argus |
| 6 | UNSW-NB15 | `recon_only.pcap` | `recon_ds.csv` | Argus |

Rows 1–4 use NFStream; rows 5–6 use Argus via WSL (`--extractor argus`),
because the UNSW detectors were trained on Argus records and re-extracting
those captures with a different extractor would produce features the detector
has never seen.

---

## Producing the derived captures

The published datasets ship whole-day captures. Per-family captures are cut
from them with `nids_pipeline.slice_attack(src, out, attacker_ip, victim_ip)`,
which keeps only flows between the attacker and victim.

### CIC-IDS2017

Source capture: `Friday-WorkingHours.pcap` (botnet, port scan and DDoS all
occur on the Friday capture).

| Family | Attacker | Victim |
|---|---|---|
| Botnet | `205.174.165.73` | internal `192.168.10.0/24` hosts |
| Port Scan | `172.16.0.1` | `192.168.10.50` |
| DDoS | `172.16.0.1` | `192.168.10.50` |

A benign counterpart is also needed for the DDoS feature CSV
(`ddos_benign.pcap`, cut from the same capture excluding attacker traffic).

### UNSW-NB15

Source captures: the numbered pcaps under `Pcap Files/17-2-2015/` and
`22-2-2015/`.

- Attack subnet: `175.45.176.0/24`
- Victim subnet: `149.171.126.0/24`

Label by attacker prefix, not by exact address — the attack traffic uses
several source addresses in that /24. This is why the scripts accept
`--attacker-ip "175.45.176." --label-mode ip`.

Note that `recon_labelled_argus.csv` contains **attacker traffic only**; its
`Label` column separates attack *types*, not attack from benign. The benign
pool for `recon_ds.csv` is therefore taken from the non-attacker rows of
`unsw_argus.csv` (same collection day).

### Edge-IIoTset

- Attack: `Attack traffic/Attack Traffic Pcap/Vulnerability scanner attack.pcap`
- Benign: `Normal traffic/Modbus/Modbus.pcap`,
  `Normal traffic/Distance/Distance.pcap`

---

## Producing the feature CSVs

Where the dataset does not already ship a matching NFStream CSV, build one:

```bash
python scripts/build_edge_csv.py \
    --attack vs_small.pcap \
    --benign Modbus.pcap --benign Distance.pcap \
    --label VulnScan \
    --out vs_ds.csv
```

The same script works for any dataset — it simply extracts each capture with
the project's own extractor, labels the rows, and concatenates. Using the
project extractor rather than the dataset's published CSV matters: the
operator re-extracts during the search, and the training features must come
from the same pipeline.

For UNSW's Recon set, pool the attack and benign rows as described above:

```python
import pandas as pd
from feat2pack import argus_extract as A

atk = A.normalize_argus_columns(pd.read_csv("recon_labelled_argus.csv", low_memory=False))
atk["Label"] = "Reconnaissance"
allf = A.normalize_argus_columns(pd.read_csv("unsw_argus.csv", low_memory=False))
ben = allf[~(allf["src_ip"].astype(str).str.startswith("175.45.176.") |
             allf["dst_ip"].astype(str).str.startswith("175.45.176."))].copy()
ben["Label"] = "BENIGN"
cols = [c for c in atk.columns if c in ben.columns]
pd.concat([atk[cols], ben[cols]], ignore_index=True).to_csv("recon_ds.csv", index=False)
```

---

## Sanity checks before measuring

Run `scripts/diagnose_pipeline.py` on every capture before running the
operator. It reports four things that silently invalidate results:

1. **Malformed frames in the original capture.** `unsw_exploits.pcap` has 1021.
   The differential validity gate handles this; an absolute gate would not.
2. **Duplicate flow keys.** Rows sharing a 5-tuple are dropped, so a capture
   with many duplicates loses flows.
3. **Identity round-trip.** Editing with θ=0 must reproduce the original flow
   keys. If it does not, the editor and extractor disagree.
4. **Detector coverage.** If the detector flags 0 flows, the CSV and the
   capture do not describe the same attack. If it flags 100% *and* the training
   set is overwhelmingly attack, check the class balance before trusting any
   "resistance" result.

---

## Edge-hardware measurements

The Raspberry Pi 5 benchmark needs only a feature CSV, not a capture:

```bash
for D in RF XGB LR NN; do python scripts/edge_benchmark_v3.py --only "$D"; done
```

It refuses to measure while the SoC is above the cooldown threshold, because
thermal throttling silently inflates latency. Use active cooling.
