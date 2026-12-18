# ResNet · `resnet18-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `resnet18`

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
| Latency (median) | **1.223 ms** (rounds: 1.223, 1.220, 1.223 ms, 50 inferences per round) |
| Equivalent rate | **817.96 FPS** |
| Probe latency | 1.227 ms |
| NPU memory | 11.7 MiB (weights 11.2 MiB, internal 0.3 MiB, I/O 0.2 MiB) |
| Stability | 4031 inferences in 5.00 s, 0 failures |
| Model UID | `0x702b5dd6` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 64.0 / 81.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 64.0 / 82.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/resnet18-c1200/`, compiled from [`conversion/configs/c1200/resnet18-c1200/classify.yaml`](../../../conversion/configs/c1200/resnet18-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `resnet18.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `resnet18.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `resnet18.meta` | 1,543 | `89997ee4f885317c78ee6e9528931e4d5219b8b64323f5610ffb7aa34efea392` |
| `resnet18.sdag.bin` | 6,912 | `c55097c351873f95c5a61529856ebde828bd976c206f29b0525a18d99cccba7d` |
| `weights.bin` | 11,770,112 | `d59313deaba4ab3e327a29bd5529df8cd100a7b715cb886722f2f3acb2144e2a` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 resnet18
sh tools/benchmark.sh resnet18 --chip c1200
```
