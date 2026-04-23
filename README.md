# transformer.cpp

A high-performance, native C++ ecosystem for building, converting, loading, and running Transformer-based large language models. Designed for practitioners and researchers who demand speed, control, and modularity without the overhead of managed runtimes or Python-based inference stacks.

---

## Overview

transformer.cpp is a self-contained C++ framework that covers the full lifecycle of Transformer models, from loading pretrained weights to performing efficient inference and further training. It is designed to be a foundation for working with modern large language models at the systems level, providing direct access to computation without abstraction layers that introduce latency or hide implementation details.

The framework targets three primary use cases:

- **Inference**: Deploy pretrained large language models with minimal overhead and maximum throughput on CPU and GPU hardware.
- **Model Conversion and Loading**: Convert weights from popular model formats (such as Hugging Face safetensors, PyTorch checkpoints, and GGUF) into a native format optimized for this runtime.
- **Continued Training**: Perform Continual Pretraining, Supervised Fine-Tuning (SFT), Preference Optimization (e.g., DPO, RLHF), and other post-training procedures directly within the C++ ecosystem.

---

## Planned Features

- Full Transformer architecture implementation in standard C++, including multi-head attention, rotary positional embeddings, grouped query attention, and feed-forward variants
- Support for loading and converting pretrained model weights from major open-source formats
- Quantization support (INT8, INT4, and mixed-precision) for efficient inference on commodity hardware
- Autoregressive text generation with sampling strategies including greedy decoding, top-k, top-p (nucleus), and temperature scaling
- Batched inference with KV cache management
- Training loop implementation supporting Continual Pretraining, SFT, and Preference Tuning workflows
- Custom tokenizer support with BPE and SentencePiece compatibility
- Portable, dependency-light build system using CMake
- Optional CUDA and Metal backends for GPU acceleration

---

## Motivation

Most LLM inference and training frameworks are written in Python and rely on large dependency trees. This introduces startup overhead, memory inefficiencies, and limited control over low-level execution. transformer.cpp addresses this by operating natively in C++, giving users direct control over memory layout, threading, kernel dispatch, and numerical precision.

This framework is intended for scenarios where runtime performance, binary portability, or compute efficiency is a critical constraint, such as on-device deployment, edge inference, or high-throughput serving.

---

## Advantages

**Performance**
- Eliminates Python interpreter overhead entirely. Inference and training run directly in compiled native code.
- Fine-grained control over memory allocation and buffer reuse, reducing fragmentation and peak memory usage.
- Straightforward integration with hardware-specific acceleration libraries (BLAS, cuBLAS, oneDNN) without framework intermediaries.
- Low startup latency, making it suitable for latency-sensitive or embedded deployment scenarios.

**Control and Transparency**
- Every component of the Transformer forward and backward pass is implemented explicitly, making it straightforward to audit, modify, or extend.
- No hidden graph compilation or deferred execution. The execution path is fully deterministic and inspectable.
- Allows precise control over quantization schemes, data layouts, and numerical formats at each layer.

**Portability**
- A C++ codebase with minimal dependencies compiles on a wide range of platforms, including Linux, macOS, and Windows, with or without GPU support.
- Suitable for deployment environments where Python is unavailable or undesirable.

**Training Flexibility**
- Supports the full spectrum of modern training workflows, including pretraining from scratch, continual pretraining on new data, instruction tuning, and preference-based alignment.

---

## Limitations and Trade-offs

**Development Overhead**
- C++ requires significantly more development effort than Python-based frameworks. Debugging, prototyping, and iteration cycles are longer.
- Memory management is manual. Incorrect buffer handling can cause subtle bugs that are difficult to reproduce in dynamic workloads.

**Ecosystem Maturity**
- The broader ML ecosystem, including model hubs, tooling, and research libraries, is predominantly Python-centric. Integrating with these resources requires explicit conversion steps or bridging layers.
- Community support and pre-built integrations are more limited compared to frameworks such as PyTorch or Hugging Face Transformers.

**Hardware Coverage**
- Supporting multiple hardware backends (NVIDIA CUDA, AMD ROCm, Apple Metal, CPU SIMD) requires maintaining separate kernel implementations or relying on vendor libraries for each target.
- Achieving performance parity with highly optimized frameworks such as vLLM or TensorRT on all hardware configurations is a long-term engineering effort.

**Debugging and Observability**
- Native C++ does not offer the same interactive inspection tools as Python notebooks or PyTorch's eager mode. Reproducing numerical issues across hardware targets requires careful instrumentation.

---

## Getting Started

> Build instructions, dependency requirements, and usage examples will be documented here as the project reaches its initial release milestone.

---

## Roadmap

The project is in active development. Contributions, feedback, and architectural discussions are welcome.

| Milestone | Status |
|---|---|
| Core Transformer forward pass (CPU) | Planned |
| Weight loading from common formats | Planned |
| Autoregressive inference with KV cache | Planned |
| Quantization (INT8, INT4) | Planned |
| GPU backend (CUDA) | Planned |
| SFT and Continual Pretraining loop | Planned |
| Preference Tuning (DPO) | Planned |
| Tokenizer support | Planned |

---

## License

This project is licensed under the terms of the [GNU General Public License v3.0](LICENSE).

---

## Contributing

Contributions are welcome. If you intend to contribute a significant feature or architectural change, please open an issue first to discuss the design direction before submitting a pull request.
