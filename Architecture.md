# Architecture

The decisions, and why each was taken. The version kept beside the code is
[`ARCHITECTURE.md`](https://github.com/xkqg/DeepSharp/blob/main/ARCHITECTURE.md); this page is the same
reasoning for a reader who has not cloned anything.

## PDD — pipeline-driven design

This fleet names a design by what drives it, and the forms it already has share one move: the whole
description is written down first, and everything afterwards reads it. Model-driven design, out of
domain-driven design, writes the entire entity-relationship model as one artefact before any database
context is opened — instead of the usual arrangement where the shape of the data exists only as attributes
scattered over the entities that happen to use it. Bus-driven design does the same for how processes reach
each other: the lanes are declared, not discovered.

Machine learning has a third driver of exactly that shape: **the pipeline**. Every piece of work follows one
sequence — collect the data, add the features, normalise, deal with the missing values, split into train,
validation and test, build the model, check it against data it has never seen. The sequence is not the
interesting part. What matters is the same move: it is **declared as a whole, in advance, and then
replayed**, instead of being assembled again at each stage by whoever writes that stage.

**The rule that gives it meaning: anything that learns from the data is fitted on the training split alone,
and then replayed unchanged.** A mean and a standard deviation, the value that fills a gap, the categories
an encoder knows — each is learned once and applied identically to validation, to test, and to data that
arrives in production months later.

Break it and nothing goes wrong loudly. A mean computed over the whole set gives a model that scores
beautifully in validation and disappoints the day it meets real data, because the validation rows had
already been allowed to influence what the model saw. The same fault wears a second costume at serving
time: a feature computed one way while training and another way live.

So the pipeline is the artefact — the ordered steps plus what they learned — and it is saved beside the
model, because a model without it cannot be used. The states in between are not named or stored: a
replayable pipeline produces any of them on demand, the same way every time.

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
assembles arrays to plot. The drawing lives in a separate, optional package, so a trainer on a headless
machine carries no renderer.

## Deliberately absent

- **A global backend, context or session.** Nothing reaches for a shared instance.
- **A graph that is not a model.** The declarative front door produces the same object the imperative one
  does. Two representations of one network means two engines to keep in step, and they diverge on the first
  unusual model.
- **A native dependency in the core package.** Optional, behind the seam, permanently.
