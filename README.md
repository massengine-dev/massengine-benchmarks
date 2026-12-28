# MassEngine Reproducible Benchmarks (`massengine-benchmarks`)

Reproducible benchmark plugins, automated cluster installers, evaluation runners, and unmodified raw JSON telemetry for [MassEngine](https://massengine.com) (`v2.0.4` GA; archived `v0.11.2`–`v0.11.55` & `v0.9.x`).

- **5-Minute Technical Walkthrough Video (MassEngine vs. HNSW, ES 9.5, OS FAISS, Qdrant & Milvus)**: [https://www.youtube.com/watch?v=fnZiKAPpn-A](https://www.youtube.com/watch?v=fnZiKAPpn-A)
- **8-Core 21-Day Free Evaluation & Benchmark Guide**: [https://massengine.com/docs-eval](https://massengine.com/docs-eval)
- **Interactive Live 20M Wikipedia Demo (Zero Signup)**: [https://massengine.com/demo](https://massengine.com/demo)
- **ES 9.5.6 & OpenSearch 3.9 FAISS (`Cohere-10M`) 3-Way Report**: [https://massengine.com/benchmarks-es-faiss](https://massengine.com/benchmarks-es-faiss)
- **Full Cohere-10M & 144.1M AWS EC2 Report**: [https://massengine.com/benchmarks-144m](https://massengine.com/benchmarks-144m)
- **Multimodal & CLIP Visual Embeddings (`CLIP ViT-B/32` & `Deep-Image-96` 10M)**: [https://massengine.com/benchmarks-multimodal](https://massengine.com/benchmarks-multimodal)
- **OpenSearch 3.9 (`Lucene 10.5.1`) Selectivity Study**: [https://massengine.com/benchmarks](https://massengine.com/benchmarks)

---

## Quickstart: 8-Core 21-Day Free Evaluation Benchmark (`ME-EVAL-LAUNCH-21-DAYS`)

Redeem promo code **`ME-EVAL-LAUNCH-21-DAYS`** in [massengine.com/console](https://massengine.com/console) for a free 21-day, 8-core floating license key (`meli_...`), then benchmark either a **Single 8-vCPU Node** or a **2-Node × 4-vCPU HA Cluster (`RF=2`)** (see [massengine.com/docs-eval](https://massengine.com/docs-eval) for AWS CloudFormation, GCP Terraform, Docker Compose, and bare-metal walkthroughs):

### 1A. Option A — Single-Node 8-vCPU Setup (e.g., `c6id.2xlarge` / `m6id.2xlarge` / `c3d-standard-8`)
```bash
git clone https://github.com/massengine-dev/massengine-benchmarks.git
cd massengine-benchmarks

MASSENGINE_LICENSE_KEY="meli_your_8core_eval_key" \
MASSENGINE_API_KEY="meadm_change_me_bench_token" \
DIM=1024 DATA_DIR=/var/lib/massengine \
./vectordbbench/install_server_node.sh
```

### 1B. Option B — 2-Node HA Setup (`2 × 4 vCPU` = 8 Cores, `RF=2` + Free Coordinator)
```bash
NODE_SECRET="$(openssl rand -hex 32)"

# On Data Node 0 (10.0.0.11, 4 vCPUs):
ROLE=node NODE_ID=0 NODES=2 RF=2 DIM=1024 NODE_SECRET="${NODE_SECRET}" \
MASSENGINE_LICENSE_KEY="meli_your_8core_eval_key" \
./vectordbbench/install_server_node.sh

# On Data Node 1 (10.0.0.12, 4 vCPUs):
ROLE=node NODE_ID=1 NODES=2 RF=2 DIM=1024 NODE_SECRET="${NODE_SECRET}" \
MASSENGINE_LICENSE_KEY="meli_your_8core_eval_key" \
./vectordbbench/install_server_node.sh

# On Stateless Coordinator Host (consumes 0 licensed cores):
ROLE=server NODES=2 RF=2 DIM=1024 NODE_SECRET="${NODE_SECRET}" \
NODE_ADDRS="10.0.0.11:9410,10.0.0.12:9410" \
MASSENGINE_LICENSE_KEY="meli_your_8core_eval_key" \
MASSENGINE_API_KEY="meadm_change_me_bench_token" \
./vectordbbench/install_server_node.sh
```

### 2. Run the Self-Contained 3-Minute Benchmark (+ Live HA Drain Test)
```bash
# Quick 100K-vector ingest, Recall@10, unfiltered / 1%-filtered / hybrid-BM25 sweep (+ HA drain check):
python3 ./eval-8core/bench_eval_cluster.py \
  --url http://127.0.0.1:8080 \
  --api-key "meadm_change_me_bench_token" \
  --vectors 100000 \
  --verify-ha-drain \
  --out eval_report_100k.json

# Or run official upstream VectorDBBench (Cohere-1M 768-d; restart with DIM=768 first):
MASSENGINE_URL="http://<GATEWAY_HOST>:8080" \
MASSENGINE_API_KEY="meadm_change_me_bench_token" \
./vectordbbench/run_cohere_1m_8core.sh
```

---

## 0. AWS EC2 3-Way Head-to-Head (`Cohere-10M`: MassEngine `v2.0.4` vs. Elasticsearch `9.5.6` vs. OpenSearch `3.9.0` + FAISS)

10 dedicated single-node AWS EC2 evaluations (`c6id.4xlarge` `16c/32g` and `m6id.4xlarge` `16c/64g`, driven from `c6id.8xlarge` `32c/64g`) across all 7 official Zilliz `Cohere-10M` (`10,000,000 × 768-d`) exact ground-truth sets, running MassEngine `v2.0.4` zero-config defaults:

| Tier & Configuration | Build + Optimize (`1` seg/shard) | Process RSS | NVMe Disk | Live Write `p99` (`1K/s`) | Live `1%` Filtered QPS (`p95`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`16c32g` MassEngine `v2.0.4` (Zero-Config)** | **`3.3 min`** (`50,173/s`) | **`1.81 GiB` heap** (`7.79 GiB` mapped) | **`6.09 GiB`** | **`15.7 ms`** | **`5,166.0 QPS` (`5.32 ms`)** |
| `16c32g` ES `9.5.6` (`bbq_hnsw`) | `31.2 min` (`5,346/s`) | `11.35 GiB` | `30.58 GiB` | `88.4 ms` | `629.9 QPS` (`39.17 ms`) |
| `16c32g` ES `9.5.6` (`int8_hnsw`) | `52.3 min` (`3,189/s`) | `17.40 GiB` | `36.75 GiB` | `106.1 ms` | `867.4 QPS` (`29.97 ms`) |
| `16c32g` OS `3.9.0` (`faiss_on_disk` `32x`) | `50.0 min` (`3,336/s`) | `29.05 GiB` | `31.44 GiB` | `272.6 ms` | `162.2 QPS` (`147.48 ms`) |
| `16c32g` OS `3.9.0` (`faiss_fp16`, `mem_opt`) | `64.6 min` (`2,578/s`) | `12.93 GiB` | `44.70 GiB` | `225.7 ms` | `9.8 QPS` (`2,051.81 ms`) |
| **`16c64g` MassEngine `v2.0.4` (Zero-Config)** | **`3.5 min`** (`47,676/s`) | **`2.58 GiB` heap** (`8.57 GiB` mapped) | **`6.09 GiB`** | **`14.8 ms`** | **`5,131.3 QPS` (`5.28 ms`)** |
| `16c64g` ES `9.5.6` (`bbq_hnsw`) | `32.5 min` (`5,127/s`) | `19.89 GiB` | `30.58 GiB` | `91.5 ms` | `570.3 QPS` (`42.42 ms`) |
| `16c64g` ES `9.5.6` (`int8_hnsw`) | `48.8 min` (`3,416/s`) | `26.21 GiB` | `36.75 GiB` | `99.9 ms` | `840.0 QPS` (`30.21 ms`) |
| `16c64g` OS `3.9.0` (`faiss_on_disk` `32x`) | `39.5 min` (`4,214/s`) | `48.41 GiB` | `31.44 GiB` | `277.7 ms` | `162.2 QPS` (`150.55 ms`) |
| `16c64g` OS `3.9.0` (`faiss_fp16`, Full In-RAM) | `67.2 min` (`2,480/s`) | `38.96 GiB` | `44.70 GiB` | `262.4 ms` | `933.1 QPS` (`34.60 ms`) |

- Reproducible 4-phase driver & dataset stager: [`es-opensearch-10m/`](./es-opensearch-10m/)
- All 10 raw JSON telemetry files & auto-generated summary tables: [`results/cohere-10m-es-os-faiss/`](./results/cohere-10m-es-os-faiss/) ([`SUMMARY.md`](./results/cohere-10m-es-os-faiss/SUMMARY.md))

---

## 1. Official Zilliz `VectorDBBench` (`Cohere-10M`, `10,000,000 × 768-d`, `COSINE`, `RF=1`, `v2.0.4`)

Executed with unmodified upstream [`zilliztech/VectorDBBench`](https://github.com/zilliztech/VectorDBBench) (`install_massengine_plugin.py` verifies via `git status --porcelain` that zero upstream runner, dataset, or metric files are modified) against a single 16-vCPU AWS EC2 node (`8` local shards, `RF=1`, `us-east-1`):

- **Full-RAM Node (`16c64g`)**: `1 × m6id.4xlarge` (`16 vCPUs`, `64 GiB RAM`, local NVMe)
- **Lean-RAM Node (`16c32g`)**: `1 × c6id.4xlarge` (`16 vCPUs`, `32 GiB RAM` — **half the RAM**, unified adaptive storage)

| Official `VectorDBBench` Case | `16c64g` Full-RAM (`m6id.4xlarge`) | `16c32g` Lean-RAM (`c6id.4xlarge`) | Serial Latency (`p99` / `p95`) | `Recall@100` | 10M Load + Index Time |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Performance768D10M`** (Unfiltered) | **`444.7 QPS`** | **`415.6 QPS`** | `7.10 ms` / `6.50 ms` (RAM)<br>`7.10 ms` / `6.70 ms` (NVMe) | `0.9731` (RAM)<br>`0.9742` (NVMe) | **`580.6s` (`9.7m` NVMe)**<br>**`582.9s` (`9.7m` RAM)** |
| **`Performance768D10M1P`** (Int Filter 1% • 99% Match) | **`325.7 QPS`** | **`306.6 QPS`** | `9.10 ms` / `8.40 ms` (RAM)<br>`9.50 ms` / `9.00 ms` (NVMe) | `0.9749` (RAM)<br>`0.9765` (NVMe) | Reused 10M index |
| **`Performance768D10M99P`** (Int Filter 99% • 1% Match) | **`3,712.0 QPS`** | **`3,431.2 QPS`** | **`1.70 ms` / `1.60 ms` (NVMe)**<br>**`2.00 ms` / `2.00 ms` (RAM)** | `0.9757` (NVMe)<br>`0.9735` (RAM) | Reused 10M index |
| **`LabelFilterPerformanceCase`** (1.0% Scalar Label) | **`4,033.2 QPS`** | **`3,687.9 QPS`** | **`1.70 ms` / `1.40 ms` (NVMe)**<br>**`1.90 ms` / `1.80 ms` (RAM)** | `0.9779` (NVMe)<br>`0.9795` (RAM) | **`587.8s` (`9.8m` RAM)**<br>**`596.4s` (`9.9m` NVMe)** |
| **`StreamingPerformanceCase`** (100K @ `1,000 writes/s`) | **`1,271.8 QPS` (live)**<br>**`4,611.8 QPS` (post)** | **`1,449.0 QPS` (live)**<br>**`5,141.4 QPS` (post)** | `2.30 ms` live / `1.70 ms` post (NVMe)<br>`2.40 ms` live / `1.80 ms` post (RAM) | `1.0000` (live)<br>`0.9751–0.9767` (post) | Zero-config streaming |

Raw unmodified `VectorDBBench` output JSONs: [`results/vectordbbench-cohere-10m/v2.0.4/`](./results/vectordbbench-cohere-10m/v2.0.4/) (archived: [`v0.11.55/`](./results/vectordbbench-cohere-10m/v0.11.55/), [`v0.11.2/`](./results/vectordbbench-cohere-10m/v0.11.2/), [`v0.9.19/`](./results/vectordbbench-cohere-10m/v0.9.19/)).

---

## 2. 144.1M Multilingual Wikipedia AWS Scale Benchmark (`1024-d`, `RF=2`, `v2.0.4`)

Full 21-language [`Upstash/wikipedia-2024-06-bge-m3`](https://huggingface.co/datasets/Upstash/wikipedia-2024-06-bge-m3) corpus (`144,137,311` unique `1024-d` vectors • `288,274,622` total replicated vectors across `16` shards at `RF=2` • `1.18 TB` raw float32):

| AWS EC2 Topology | Total vCPUs & RAM | Measured Cluster Heap RSS | Total Cluster NVMe Disk | Unfiltered `k=10` / `k=100` | Filtered Search (`1.42%` / `2.05M` Matches) | AWS On-Demand (`us-east-1`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1 In-Memory (`4 × r6id.8xlarge`)** | `128 vCPUs` • `1,024 GiB` | **`57.0 GiB` (`0.40 GiB/M`)** | **`233.1 GiB` (`1.62 GiB/M`)** | **`644.7 QPS`** / **`640.1 QPS`** | **`16,343.4 QPS`** (`0.92 ms` p50 @ `c=1`, `3.50 ms` @ `c=64`, `R@10=0.9100`) | `$9.285 / hr` |
| **Tier 2 Direct NVMe (`4 × c6id.4xlarge`)** | `64 vCPUs` • `128 GiB` | **`55.4 GiB` (`0.38 GiB/M`)** | **`234.5 GiB` (`1.63 GiB/M`)** | **`481.4 QPS`** / **`467.1 QPS`** | **`9,194.3 QPS`** (`1.00 ms` p50 @ `c=1`, `2.93 ms` @ `c=32`, `R@10=0.9270`) | **`$2.851 / hr` (`$2,053/mo`)** |

Additional `v2.0.4` highlights: `100.000%` RF=2 node-kill chaos availability on both tiers (`12,023/12,023` ok on Tier 1 with `13.73s` cold restart; `4,571/4,571` ok on Tier 2 with `20.90s` cold restart); cold-cache Direct-NVMe reads **`150.8 QPS` (`5.92 ms` p50) @ `c=1`** and **`472.8 QPS` (`32.32 ms` p50) @ `c=16`** (`R@10=0.9653–0.9667`); simultaneous mixed writes **`65,403 docs/s`** (Tier 1) and **`89,176 docs/s`** (Tier 2).

Raw JSON telemetry reports: [`results/wikipedia-144m-aws/`](./results/wikipedia-144m-aws/) (archived `v0.9.8`: [`results/wikipedia-144m-aws/v0.9.8/`](./results/wikipedia-144m-aws/v0.9.8/)).

---

## 3. Multimodal & Visual Embeddings (`CLIP ViT-B/32` In-Dist / OOD & `Deep-Image-96` 10M, `v2.0.4`)

Evaluated via the concurrent HTTP endpoint on AWS EC2 (`c6id.4xlarge` `16 vCPUs`) across 1.28M ImageNet CLIP (`512-d`), 1.00M out-of-distribution text-to-image LAION-400M CLIP (`512-d`), and 9.99M `deep-image-96-angular` CNN descriptors (`96-d`), covering both in-memory and memory-capped Direct-NVMe modes:

| Dataset (`N × Dim`) | Mode | Effective Load Rate | Process RSS / Disk | `fast` Peak QPS (`R@10` / `p50`) | `1%` Filtered Peak QPS (`R@10` / `p50`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`imagenet-clip-512`** (`1.28M × 512-d`) | In-Memory | `85,297/s` (`15.0s`) | `2.44 GiB` / `0.92 GiB` | **`13,112 QPS`** (`0.9466` / `0.68 ms`) | **`17,364 QPS`** (`0.9868` / `0.61 ms`) |
| **`imagenet-clip-512`** (`1.28M × 512-d`) | Direct-NVMe | `79,774/s` (`16.1s`) | `2.61 GiB` / `0.92 GiB` | **`10,519 QPS`** (`0.9461` / `0.72 ms`) | **`13,079 QPS`** (`0.9860` / `0.71 ms`) |
| **`laion-clip-512` (OOD)** (`1.00M × 512-d`) | In-Memory | `71,975/s` (`13.9s`) | `2.57 GiB` / `0.72 GiB` | **`12,756 QPS`** (`0.7555` / `0.69 ms`) | **`16,646 QPS`** (`0.9369` / `0.58 ms`) |
| **`laion-clip-512` (OOD)** (`1.00M × 512-d`) | Direct-NVMe | `76,663/s` (`13.1s`) | `2.38 GiB` / `0.72 GiB` | **`10,269 QPS`** (`0.7379` / `0.74 ms`) | **`14,982 QPS`** (`0.9367` / `0.64 ms`) |
| **`deep-image-96-angular`** (`9.99M × 96-d`) | In-Memory | **`316,540/s` (`31.6s`)** | **`2.19 GiB` / `3.27 GiB`** | **`5,781 QPS`** (`0.8892` / `1.16 ms`) | **`11,728 QPS`** (`0.9608` / `0.84 ms`) |
| **`deep-image-96-angular`** (`9.99M × 96-d`) | Direct-NVMe | **`311,895/s` (`32.0s`)** | **`2.17 GiB` / `3.27 GiB`** | **`4,915 QPS`** (`0.8846` / `1.16 ms`) | **`8,418 QPS`** (`0.9607` / `0.87 ms`) |

- Reproduction scripts: [`multimodal-image/stage_hdf5.py`](./multimodal-image/stage_hdf5.py) & [`multimodal-image/bench_multimodal_http.py`](./multimodal-image/bench_multimodal_http.py)
- Unmodified raw JSON results: [`results/multimodal-image/`](./results/multimodal-image/)

---

## 4. Reproducing `Cohere-10M` (`VectorDBBench`) in Your Own VPC

### Step 0: Get a Multi-Core Evaluation License Key
MassEngine includes a **1-Core Free Forever** tier (`≤ 1M` vectors) out of the box, and pins OS CPU affinity to the licensed vCPU count:
- **Self-Serve 8-Core Multi-Node Trial (21 Days, No Credit Card)**: Sign up at [https://massengine.com/console](https://massengine.com/console), click **+ Add New License**, and enter promo code **`ME-EVAL-LAUNCH-21-DAYS`** (ideal for `1 × c6id.2xlarge` or `2 × c6id.xlarge`).
- **16+ Core `VectorDBBench` Reproduction (`m6id.4xlarge` / `c6id.4xlarge`)**: Email `eng@massengine.com` from your work address to receive a complimentary 16-core or 64-core benchmark key so all 16 vCPUs are unlocked.

### Step 1: Start MassEngine on the Database Host (`m6id.4xlarge` or `c6id.4xlarge`)
```bash
git clone https://github.com/massengine-dev/massengine-benchmarks.git
cd massengine-benchmarks

# Identical flags run on both 64 GiB m6id.4xlarge and 32 GiB c6id.4xlarge
# (MassEngine auto-adapts RAM/NVMe residency and GOMEMLIMIT to host RAM)
MASSENGINE_LICENSE_KEY="meli_your_eval_key" \
MASSENGINE_API_KEY="change-me-bench-token" \
DATA_DIR=/mnt/nvme/massengine \
./vectordbbench/install_server_node.sh
```

### Step 2: Run Unmodified `zilliztech/VectorDBBench` from the Driver Host
Run from a separate driver instance in the same VPC/AZ (recommended so Python Parquet/Arrow readers do not contend for CPU cores with the database under test):
```bash
git clone https://github.com/massengine-dev/massengine-benchmarks.git
cd massengine-benchmarks

MASSENGINE_URL="http://<DB_PRIVATE_IP>:8080" \
MASSENGINE_API_KEY="change-me-bench-token" \
DB_LABEL="16c32g-nvme-c6id.4xlarge" \
./vectordbbench/run_cohere_10m.sh
```
*(For an 8-core evaluation cluster, run `./vectordbbench/run_cohere_1m_8core.sh` or pass `LOAD_CONCURRENCY=8 CONCURRENCY_LIST=1,4,8,16,32` to `run_cohere_10m.sh`.)*

## License

Apache License 2.0 — see [LICENSE](./LICENSE).
