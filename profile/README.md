# Born ML

**Production-Ready Machine Learning for Go**

<p align="center">
  <img src="https://raw.githubusercontent.com/born-ml/born/main/assets/born.png" alt="Born ML Framework" width="700">
</p>

> "Models are born production-ready"

## What is Born?

Born is a modern deep learning framework for Go, inspired by [Burn](https://github.com/tracel-ai/burn) (Rust). Build ML models in pure Go and deploy as single binaries — no Python runtime, no complex dependencies.

### Key Features

- **Pure Go** — No CGO, trivial cross-compilation
- **GPU Acceleration** — WebGPU backend with 123x speedup
- **Type Safety** — Generics-powered API with compile-time guarantees
- **Single Binary** — Deploy models as one executable
- **LLM Ready** — Transformers, Attention, KV-Cache, GQA, SwiGLU

## Quick Start

```bash
go get github.com/born-ml/born@latest
```

```go
import "github.com/born-ml/born"

model := born.Load("model.born")
prediction := model.Predict(image)

// That's it. No Python. No containers. Just Go.
```

## Links

- [GitHub Repository](https://github.com/born-ml/born)
- [Documentation](https://pkg.go.dev/github.com/born-ml/born)
- [Discussions](https://github.com/born-ml/born/discussions)
- [Issues](https://github.com/born-ml/born/issues)

## Contributing

We welcome contributions! Whether it's bug fixes, new features, documentation, or feedback — check out our [Contributing Guide](https://github.com/born-ml/born/blob/main/CONTRIBUTING.md).

**Looking for:**
- Testers with real ML workloads
- Contributors (Go, GPU, ML)
- Early adopters

---

*Made with the Go community*
