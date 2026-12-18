# ResNet · `resnet34-cifar10-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `resnet34-cifar10`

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
| Latency (median) | **1.872 ms** (rounds: 1.872, 1.872, 1.868 ms, 50 inferences per round) |
| Equivalent rate | **534.13 FPS** |
| Probe latency | 1.921 ms |
| NPU memory | 21.2 MiB (weights 20.4 MiB, internal 0.6 MiB, I/O 0.2 MiB) |
| Stability | 2650 inferences in 5.00 s, 0 failures |
| Model UID | `0xdee46e9b` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 (%) 90.7 on CIFAR-10 test (first 1000 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 (%) 90.9 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/c1200/resnet34-cifar10-c1200/`, compiled from [`conversion/configs/c1200/resnet34-cifar10-c1200/classify.yaml`](../../../conversion/configs/c1200/resnet34-cifar10-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `resnet34.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `resnet34.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `resnet34.meta` | 1,539 | `b7767ab968cd4a1343de36ee86bbcf182fa6c65cbb4fd97cbbec958fc11ca2b9` |
| `resnet34.sdag.bin` | 9,728 | `997ed8e9dbdf800aa4b486cb968c94e7f4e4548cb583334429c2ca84b412786a` |
| `weights.bin` | 21,396,864 | `5231e75ed784f732160b728074d8700d7dc8eca584bf72dfabea327a60fbd176` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 resnet34-cifar10
sh tools/benchmark.sh resnet34-cifar10 --chip c1200
```
