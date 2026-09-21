# DeepSharp

**Deep learning in C#.** You build a network the way you prefer — stack layers and fit them, or write the
forward pass yourself — and both reach the same model, train with the same loop and save the same
checkpoint. There is no native dependency: tensors and their arithmetic run on .NET's own SIMD primitives,
so a model travels inside an ordinary application without platform-specific binaries alongside it and
without Python anywhere. A training run draws its own loss curve, confusion matrix and learning-rate
schedule, from the metrics the loop already keeps.

## Where this is

This library is at its beginning. What exists works, is tested and is the ground everything else stands on;
what is described above is the direction. The [[Roadmap]] says what comes next and in what order, and the
[changelog](https://github.com/xkqg/DeepSharp/blob/main/CHANGELOG.md) says what each release actually added.

| Built | What it is |
|---|---|
| `Shape` | The axes of a tensor, as a value. Refuses a negative axis and a count that would overflow. |
| `Tensor` | A shape and the values that fill it — row-major, and never changing once it exists. |
| `ITensorBackend` | Where the arithmetic happens: the seam that keeps a model independent of it. |
| `CpuBackend` | The one that ships. .NET's vector registers, no native library, nothing to install. |

## Start here

| | |
|---|---|
| [[Getting Started]] | Install it, add two tensors, and understand why a backend is handed over rather than looked up. |
| [[Architecture]] | The decisions, and the things deliberately left out. |
| [[Quality]] | What has to be true before anything lands: a failing test first, zero warnings, a gate that fails. |
| [[Security]] | What counts as a vulnerability here, and how to report one. |
| [[Roadmap]] | Automatic differentiation, layers, optimizers, the training loop, the charts. |

## Why not TorchSharp or TensorFlow.NET

Both are bindings — the Python API in C# syntax, with a native engine underneath. That is the right answer
when you want everything PyTorch can do and you can carry its binaries; the CPU build alone is 76 MB per
platform. DeepSharp answers a different question: a model that ships with your application, reads like C#
rather than like transliterated Python, and shows you what it is doing without a second tool. For work that
outgrows a CPU the backend seam is how a native engine gets used — it never becomes required.

Also: [Repository](https://github.com/xkqg/DeepSharp) ·
[Changelog](https://github.com/xkqg/DeepSharp/blob/main/CHANGELOG.md) ·
[Contributing](https://github.com/xkqg/DeepSharp/blob/main/CONTRIBUTING.md).
