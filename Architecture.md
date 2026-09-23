# Architecture

The decisions, and why each was taken. The version kept beside the code is
[`ARCHITECTURE.md`](https://github.com/xkqg/DeepSharp/blob/main/ARCHITECTURE.md); this page is the same
reasoning for a reader who has not cloned anything.

## PDD — pipeline-driven design

The idea this library is built around: the course from raw data to a validated model is **declared in
advance as one artefact and then replayed**, rather than performed again at each stage. The rule that gives
it teeth is that anything which learns from the data — a mean, the value that fills a gap, the categories an
encoder knows — is fitted on the training split alone and replayed unchanged everywhere after.

[[PDD]] has the whole of it: the sequence, what the artefact holds, what it deliberately does not, and the
mistake it removes.

## The shape of it

```
Src/DeepSharp/
  Tensors/     Shape, Tensor, ITensorBackend, CpuBackend
Tst/DeepSharp/ the tests, mirroring those folders
```

## A tensor knows nothing about arithmetic

`Tensor` is a shape and the values that fill it. Everything done to one is done by an `ITensorBackend`.

The alternative reads better for exactly one line — `a.Add(b)` — and then decides the architecture. The
tensor would have to know where its arithmetic happens, so it would have to hold a backend, so either every
tensor carries one or there is a shared one somewhere. A shared one is a global that any code in the process
can reach and replace, and then two halves of one program can disagree about where their work runs.

So the backend is handed to what needs it, and the model stays independent of it. The seam exists from the
first line rather than being retrofitted, because retrofitting means touching every operation written
without it.

## A tensor never changes

Handing the same tensor to two layers is safe, and `Tensor.From` copies what it is given so a caller reusing
a scratch buffer cannot rewrite a tensor they have already passed on. An in-place variant arrives when a
measurement shows the copying costs something that matters — not before.

## A shape has no meaningless default

A struct can always be brought into existence without running a constructor: `default(Shape)`, an array of
them, a field nobody assigned. So that state means something sensible — no axes, which is a single value,
which is what a loss is. `Count` is read rather than stored for that reason alone.

The product of the axes is accumulated as a `long` and refused above `int.MaxValue`. An `int` product wraps
around in silence and buys a buffer far too small for what is about to be written into it, which surfaces as
memory corruption thousands of operations later, nowhere near the shape that caused it.

## The CPU backend uses .NET's own primitives

`System.Numerics.Tensors` gives vectorised element-wise arithmetic with nothing native behind it. That is
the promise: a model that travels inside an ordinary application. For comparison, the smallest native Torch
runtime is 76 MB per platform, before any GPU build.

A native engine can be added behind the same seam for work that outgrows a CPU. It never becomes required.

## Charts come from the loop, not from the caller

When the training loop exists, the charts are drawn from the metrics it already keeps — the caller never
assembles arrays to plot. The drawing is done by **MatPlotLibNet**, in a separate optional package, so a
trainer on a headless machine carries no renderer.

## Deliberately absent

- **A global backend, context or session.** Nothing reaches for a shared instance.
- **A graph that is not a model.** The declarative front door produces the same object the imperative one
  does. Two representations of one network means two engines to keep in step, and they diverge on the first
  unusual model.
- **A native dependency in the core package.** Optional, behind the seam, permanently.
