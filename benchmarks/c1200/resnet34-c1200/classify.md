# ResNet · `resnet34-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `resnet34`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **1.921 ms** (rounds: 1.921, 1.915, 1.924 ms, 50 inferences per round) |
| Equivalent rate | **520.59 FPS** |
| Probe latency | 1.952 ms |
| NPU memory | 21.7 MiB (weights 20.9 MiB, internal 0.6 MiB, I/O 0.2 MiB) |
| Stability | 2576 inferences in 5.00 s, 0 failures |
| Model UID | `0x7af31e69` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 65.0 / 84.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 64.0 / 86.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/resnet34-c1200/`, compiled from [`conversion/configs/c1200/resnet34-c1200/classify.yaml`](../../../conversion/configs/c1200/resnet34-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `resnet34.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `resnet34.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `resnet34.meta` | 1,543 | `a00cecf6953ae691c2cce1590941a20c845f5178908e3c8eb507c40519dbd3fc` |
| `resnet34.sdag.bin` | 9,728 | `89aa08c47f008dba0119ebba5b471cb37a0068359d9cfc605928a66175d4e902` |
| `weights.bin` | 21,912,832 | `c8f3f490078d1d5a07052f570b1470c6409133ba0d318f37b414b66466bd0483` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 resnet34
sh tools/benchmark.sh resnet34 --chip c1200
```
