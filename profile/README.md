# Born ML

**Production-Ready Machine Learning for Go**

<p align="center">
  <img src="https://raw.githubusercontent.com/born-ml/born/main/assets/born.png" alt="Born ML Framework" width="700">
</p>

<p align="center">
  <a href="https://pkg.go.dev/github.com/born-ml/born"><img src="https://pkg.go.dev/badge/github.com/born-ml/born.svg" alt="Go Reference"></a>
  <a href="https://github.com/born-ml/born/releases"><img src="https://img.shields.io/github/v/release/born-ml/born?label=release" alt="Latest release"></a>
  <a href="https://github.com/born-ml/born/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License: Apache 2.0"></a>
  <a href="https://github.com/born-ml/born/discussions"><img src="https://img.shields.io/github/discussions/born-ml/born?logo=github&label=discussions" alt="Discussions"></a>
  <a href="https://opencollective.com/born-ml"><img src="https://img.shields.io/opencollective/all/born-ml?label=sponsors" alt="Open Collective"></a>
</p>

> "Models are born production-ready"

## What is Born?

Born is a deep learning framework for Go, inspired by [Burn](https://github.com/tracel-ai/burn) (Rust). Training and inference live in one codebase: build ML models in pure Go, run them on CPU or GPU, and ship a single binary — no Python runtime, no CGO, no system libraries.

### Key Features

- **Pure Go** — zero CGO, trivial cross-compilation, WebAssembly support
- **GPU acceleration** — WebGPU backend built on [gogpu/wgpu](https://github.com/gogpu/wgpu) (pure Go): 38+ GPU operations and 123x MatMul speedup
- **Training and inference** — automatic differentiation via decorator composition, SGD and Adam optimizers, losses, `.born` checkpoints
- **Type safety** — generics-powered `Tensor[T, B]` API with compile-time guarantees
- **LLM ready** — transformers, Flash Attention 2, KV-cache, GQA, RoPE, SwiGLU, tokenizers, streaming text generation; LLaMA inference via `models/llama`
- **Model import and export** — ONNX (57 operators), GGUF (Q4_K, Q5_K, Q6_K, Q8_0), SafeTensors, and the native `.born` format

## Quick Start

**Requirements:** Go 1.27 or newer

```bash
go get github.com/born-ml/born@latest
```

```go
package main

import (
	"fmt"

	"github.com/born-ml/born/backend/cpu"
	"github.com/born-ml/born/tensor"
)

func main() {
	backend := cpu.New()

	a, err := tensor.FromSlice([]float32{1, 2, 3, 4}, tensor.Shape{2, 2}, backend)
	if err != nil {
		panic(err)
	}
	b, err := tensor.FromSlice([]float32{5, 6, 7, 8}, tensor.Shape{2, 2}, backend)
	if err != nil {
		panic(err)
	}

	fmt.Println(a.MatMul(b).Raw().AsFloat32()) // [19 22 43 50]
}
```

More examples: [MNIST MLP](https://github.com/born-ml/born/tree/main/examples/mnist), [MNIST CNN](https://github.com/born-ml/born/tree/main/examples/mnist-cnn), [GPU inference](https://github.com/born-ml/born/tree/main/examples/mnist-gpu), [GPU training](https://github.com/born-ml/born/tree/main/examples/gpu-training).

## Links

- [GitHub Repository](https://github.com/born-ml/born)
- [Documentation](https://pkg.go.dev/github.com/born-ml/born)
- [Releases](https://github.com/born-ml/born/releases)
- [Discussions](https://github.com/born-ml/born/discussions)
- [Issues](https://github.com/born-ml/born/issues)

## Contributing

We welcome contributions — bug fixes, new features, documentation, or feedback. Check out the [Contributing Guide](https://github.com/born-ml/born/blob/main/CONTRIBUTING.md).

**Looking for:**
- Testers with real ML workloads
- Contributors (Go, GPU, ML)
- Early adopters

## Support

Born ML is an independent open-source project. Development is sustained by contributors and sponsors — you can [sponsor the project on Open Collective](https://opencollective.com/born-ml).

---

*Made with the Go community*
