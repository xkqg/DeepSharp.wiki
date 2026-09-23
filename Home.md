# DeepSharp

**The best of both worlds: TensorFlow's way of describing a network, PyTorch's way of running it.**

Build and train neural networks in C#. Stack the layers and let the library train them, or write the forward
pass yourself — either way you get the same model, trained by the same loop and saved to the same file.

DeepSharp is the C# layer over the engines that already exist. The arithmetic runs on whichever one suits
the job — .NET's own vector maths out of the box, libtorch through TorchSharp when the work gets bigger —
and swapping between them does not change a line of your model.

What DeepSharp adds is everything around the engine: getting your data in, the layers, the training loop,
the checkpoints, and the pictures. An engine gives you fast arithmetic; it does not give you a way to
describe a network in C#, feed it real data, watch it learn and save the result.

## Version 0.3.0 — where this is

The first release was the tensors, the second the data half; this one makes the data half strict and gives it
a notebook to look at the data in. What is here works and is tested; the rest is on the [[Roadmap]], and the
[changelog](https://github.com/xkqg/DeepSharp/blob/main/CHANGELOG.md) records what each release actually
added.

| | What it does |
|---|---|
| `Shape` | Says how big a tensor is — `2x3` is two rows of three. Refuses a size that cannot exist. |
| `Tensor` | The numbers themselves. Never changes once made, so it is safe to reuse. |
| `ITensorBackend` | Which engine does the arithmetic. Your model is written against this, not against an engine. |
| `CpuBackend` | The engine that needs no installing: the processor's vector instructions, through .NET's own maths. |
| `DeepSharp.Pipelines` | The data half: say where the rows come from, what the columns are, which features are worked out, where the split falls, how gaps are filled and how the numbers are scaled — then save all of it as a file and read it back unchanged. |
| `DeepSharp.Pipelines.DataFrame` | One reader for the long tail: anything that can fill a `DataFrame` — a CSV, a database query, rows already in hand — comes in through it. It reaches the frame through MatPlotLibNet.DataFrame, the same door the indicators use. |
| `DeepSharp.Pipelines.Indicators` | Indicators over a series, borrowed from the published MatPlotLibNet packages rather than written again. |
| `DeepSharp.Notebooks.Verso` | The same pipeline written as a Verso notebook, one block per step, with the data, a profile and a heatmap at any block. |

[[Pipeline]] has the verbs, in the order you write them.

## Start here

| | |
|---|---|
| [[Getting Started]] | Install it, add two tensors, and see the two ideas the rest is built on. |
| [[PDD]] | Pipeline-driven design — the idea this library is built around, and the mistake it removes. |
| [[Pipeline]] | The verbs in the order you write them: readers, the order, features, the split, gaps, scales, evidence, the handover, the file. |
| [[Notebook]] | A pipeline written block by block in Verso, with the data, a profile and a heatmap at any block. |
| [[Architecture]] | The design decisions, and what was deliberately left out. |
| [[Quality]] | What has to be true before anything is allowed in. |
| [[Security]] | What counts as a vulnerability here, and how to report one. |
| [[Roadmap]] | Gradients, layers, optimizers, the training loop, the charts. |

## How this sits next to TorchSharp and TensorFlow.NET

Those are bindings: PyTorch's or TensorFlow's own interface, written in C#, with the original engine
underneath. They are excellent at being that, and DeepSharp is happy to use one.

What they do not give you is a library that reads like C#, a way to pour your data in, a training loop you
did not write yourself, or a picture of what happened. DeepSharp sits on top and provides those — and
because your model talks to a backend rather than to an engine, the choice of engine stays a choice.

The small print on that choice: the default backend needs nothing installed and travels inside your
application, while libtorch is 76 MB for every platform you ship to. You pick per project, not per library.

Also: [Repository](https://github.com/xkqg/DeepSharp) ·
[Changelog](https://github.com/xkqg/DeepSharp/blob/main/CHANGELOG.md) ·
[Contributing](https://github.com/xkqg/DeepSharp/blob/main/CONTRIBUTING.md).
