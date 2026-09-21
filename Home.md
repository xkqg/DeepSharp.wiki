# DeepSharp

**Build and train neural networks in C#.** Stack the layers and let the library train them, or write the
forward pass yourself — either way you get the same model, trained by the same loop and saved to the same
file.

There is nothing native to install. The maths runs on your processor's own vector instructions, so a model
travels inside your application without extra binaries per platform and without Python anywhere. And a
training run draws its own loss curve, confusion matrix and learning-rate schedule from the numbers it
already keeps — no separate viewer to start.

## Version 0.1.0 — where this is

The first release is the foundation rather than the finished library. What is here works and is tested; the
rest is on the [[Roadmap]], and the
[changelog](https://github.com/xkqg/DeepSharp/blob/main/CHANGELOG.md) records what each release actually
added.

| | What it does |
|---|---|
| `Shape` | Says how big a tensor is — `2x3` is two rows of three. Refuses a size that cannot exist. |
| `Tensor` | The numbers themselves. Never changes once made, so it is safe to reuse. |
| `CpuBackend` | Does the arithmetic, on your processor's vector instructions. |
| `ITensorBackend` | The plug the arithmetic goes through, so it can happen elsewhere later. |

## Start here

| | |
|---|---|
| [[Getting Started]] | Install it, add two tensors, and see the two ideas the rest is built on. |
| [[Architecture]] | The design decisions, and what was deliberately left out. |
| [[Quality]] | What has to be true before anything is allowed in. |
| [[Security]] | What counts as a vulnerability here, and how to report one. |
| [[Roadmap]] | Gradients, layers, optimizers, the training loop, the charts. |

## Why not TorchSharp or TensorFlow.NET?

Those give you PyTorch's or TensorFlow's own interface, written in C#, with the original engine underneath.
That is the right choice when you need everything PyTorch can do and you do not mind shipping it — the
smallest build of that engine is 76 MB for every platform you support.

DeepSharp is for the other case: a model that ships inside your application, reads like C# instead of like
translated Python, and shows its progress without a second tool. If the work outgrows a processor, the same
model can hand its arithmetic to one of those engines — it will never have to.

Also: [Repository](https://github.com/xkqg/DeepSharp) ·
[Changelog](https://github.com/xkqg/DeepSharp/blob/main/CHANGELOG.md) ·
[Contributing](https://github.com/xkqg/DeepSharp/blob/main/CONTRIBUTING.md).
