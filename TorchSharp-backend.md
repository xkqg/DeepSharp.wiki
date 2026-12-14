# TorchSharp backend

## In short

`DeepSharp.Backends.TorchSharp` runs a network's arithmetic on libtorch, the engine under PyTorch, through
[TorchSharp](https://github.com/dotnet/TorchSharp): on the processor, or on an NVIDIA graphics card. The model does not
change a line: every layer, loss, optimizer and gradient is the one DeepSharp runs on its light engine, held to the same
contract operation by operation. The rule to remember: the engine is a choice handed in where the arithmetic is asked for, never a
dependency of the model — so nothing about a network or its file says which engine it ran on.

| You want to… | Write |
|---|---|
| Add the engine | `dotnet add package DeepSharp.Backends.TorchSharp`, plus one libtorch package |
| An engine on the processor | `TorchBackend.OnCpu()` |
| An engine on the first graphics card | `TorchBackend.OnGpu(0)` |
| Keep its work in half the width | `TorchBackend.OnGpu(0, Precision.BFloat16)`, or `Precision.Half` with a loss scale |
| Scale the loss so small gradients survive | `new FitOptions(seed: 42) { LossScale = LossScale.Dynamic() }` |
| Work layers out again to fit a larger batch | `new FitOptions(seed: 42) { Recompute = Recompute.Layers("encoder") }` |
| Train a run on it | `new FitOptions(seed: 42) { Backend = TorchBackend.OnCpu() }` |
| Say in a declared network which engine it runs on | `.On("torch")` |
| Give that name an engine when you train | `pipeline.Train(new Engines().Use("torch", TorchBackend.OnCpu()))` |
| Serve a trained network on a card | `trained.Predict(rows, TorchBackend.OnGpu(0))` |
| Evaluate a network on an engine | `network.Predict(features, loss, engine)` |
| Let an engine of your own name its version and device | implement `INamesItsVersionAndDevice` |

The rest of this page explains installing it, choosing it, what it is held to, and when it is the faster.

## Installing it

```
dotnet add package DeepSharp.Backends.TorchSharp
dotnet add package libtorch-cpu-win-x64 --version 2.10.0
```

### Your application brings libtorch

The package brings TorchSharp 0.107.0 and nothing native. A package that brought libtorch would bring every platform's
to every application, and a card's gigabytes to one that only ever runs on the processor. So the application brings
the one it runs on:

| package | what it brings |
|---|---|
| `libtorch-cpu-win-x64`, `libtorch-cpu-linux-x64` or `libtorch-cpu-osx-arm64`, 2.10.0 | The processor's, for one platform. |
| `TorchSharp-cpu` 0.107.0 | The processor's, for all three. |
| `TorchSharp-cuda-windows` or `TorchSharp-cuda-linux` 0.107.0 | An NVIDIA card's, in place of the processor's. |

The processor's libtorch is this large:

| platform | to download | installed |
|---|---|---|
| Windows | 79.9 MB | 267.9 MB |
| Linux | 128.2 MB | 498.0 MB |
| macOS on Apple's processors | 56.9 MB | 245.1 MB |

A build for a card on Windows came to 4.2 GB.

### When libtorch is missing

- **No libtorch at all.** Made where there is no libtorch, the engine is refused with the names of the packages that
  bring one.
- **No card.** Made on a card where libtorch finds none — the libtorch brought is the processor's, or the machine has
  no NVIDIA card with its driver — it says so, naming the packages that bring a card's.

## Choosing it

`TorchBackend.OnCpu()` is an engine on the processor and `TorchBackend.OnGpu(0)` one on the first graphics card. The
device is the engine's, given when it is made. It is handed in where the arithmetic is asked for, as any engine is:

- **To a run**, `new FitOptions(seed: 42) { Backend = TorchBackend.OnCpu() }`. This trains the network on it, judges it
  by the validation rows on it, and takes the pipeline's report's measures on it, since the report is part of the run.
  Options hold the light engine unless they name another.
- **To a run a pipeline declares**, by the name that declaration uses. A declared network says which engine it runs on
  — `light` unless the chain says `.On("torch")` — and the application gives that name an engine before the run,
  `pipeline.Train(new Engines().Use("torch", TorchBackend.OnCpu()))`.
- **To a trained network as it serves**, `trained.Predict(rows, TorchBackend.OnGpu(0))`, for that call alone.
  `trained.Predict(rows)` serves on a light engine of its own.
- **To a network**, `network.Predict(features, loss, engine)`, the one evaluation every door answers rows through.

A declared name means one declared model runs on the light engine where nothing is installed and on libtorch where
libtorch is there, without a word of its file changing. A name nothing was given is refused by name, rather than
answered by an engine that would quietly give other numbers.

### Nothing keeps the engine

The network holds none and its file names none. So a network trained on libtorch is read back and served on the light
engine, and one trained on the light engine is served on libtorch. A trained network's file is the same whichever
engine did its arithmetic.

The report and a served network ask an engine for a chunk of rows at a time:

- the report, the run's own batch size;
- rows served, thirty-two, Keras's own default.

No answer depends on which rows share its pass.

## What it is held to

An engine is held to the light engine operation by operation. The tests that hold it are written once and run on every
engine:

- the light one;
- an engine of the tests' own, whose every value lives in memory allocated outside .NET and whose totals are single
  precision;
- this one, on the processor and on a card.

### Operation by operation

- **A total** — a product's inner sum, a column's sum, a mean, what folding adds onto one place — lies within three
  roundings of the size of the terms it adds up: three times a float's unit roundoff, 2⁻²⁴, times the sum of the terms'
  sizes, since two engines add the same terms in their own order. On libtorch on the processor a product came to 2.24
  roundings at most, a column's sum to 0.28, a mean to 0.094 and a fold to 1.21, or 0.97 padded as 'same'.
- **A value worked out value by value** lies within PyTorch's own float tolerance, a relative 1.3e−6 and an absolute
  1e−5. What only moves values moves them exactly.
- **One Titanic training step**, as the loop takes it, is held the same way: its outputs, its loss and its gradients
  within three roundings, its parameters after Adam within the float tolerance.

On an RTX 5070 Ti, with libtorch built for CUDA 12.8, every contract held as well.

### The options added in 0.10.0

The options a network can be told since 0.10.0 are held to the light engine by contracts written once and run on each
engine, libtorch on the processor among them, and on a card wherever libtorch finds one. They are:

- how a layer begins, and a layer without a bias;
- a padding filled from the example;
- a penalty, a bound and a hold;
- the optimizer's options;
- the clip of each value, the window of batches and the average of a run.

None of them added an operation to the seam, so nothing new is asked of the engine: they are made of the operations it
already has.

### Per step, not per run

The promise is per step, not per run. Two engines that add up in another order drift apart over many steps, as any two
float engines do. On one engine a run is the same run again, bit for bit.

What that drift looks like on the networks sample's Titanic run:

- **On libtorch's processor build** the run went the same way as on the light engine — forty-six epochs, the
  thirty-sixth kept, 0.815 of the test passengers right — and ended with its weights up to 0.08 apart. The sample's
  first passenger, a man of twenty-two in third class, got 0.1655 where the light engine gives 0.1638.
- **On the card** it went the same way again, and ended 2.4e−7 from the light engine's weights. Served on the card and
  on the light engine, the network it trained answered the 135 test passengers within 1.2e−7 of itself.

### Threads and random draws

The engine never sets how many threads libtorch works with — that is the application's to say, for the whole process.
It never draws from libtorch's random generator either: every draw a run makes is DeepSharp's own, counted from its
seed. Two hundred Titanic steps came to the same bits at 1, 4, 16 and 32 threads. One engine may be handed to several
trainings at once, each on a thread of its own: each comes to the bits it comes to alone.

## Keeping the work in half the width

`TorchBackend.OnGpu(0, Precision.BFloat16)` keeps what the engine works out in sixteen bits: the products, and everything that
follows a product — the row a layer adds, the rectified, the sigmoid. The numbers a network learns stay in thirty-two bits, taken
in at sixteen where a product reads them, and the step of an optimizer moves the thirty-two. What must not lose its digits — the
exponent, the logarithm, a root, a quotient, a mean, a total — is worked out in thirty-two bits, and so is a sum of gradients.

| | `Precision.BFloat16` | `Precision.Half` |
|---|---|---|
| Bits | 16: the exponent of a single number, three digits | 16: five bits of exponent, more digits |
| Needs a loss scale | No: it holds as small a number as a single number does | Yes: below 0.00006 it is coarse, above 65504 lost |
| On the processor | As fast as the processor makes it | Refused, naming what it costs: about six hundred times as long for a product, unless the processor has AVX512-FP16 or AVX-NE-CONVERT |
| On a card | Faster than full width | Faster than full width |

A checkpoint of such a run names the width beside the engine, and a run goes on from it only on an engine made the same way; an
engine at full width names itself as it always did. The width is the engine's and never the network's or its file's, so a network
trained at one width is read back and served at another.

### What it buys

Measured on an RTX 5070 Ti, a stack of dense layers 2048 wide:

| | full width | `BFloat16` | `Half` |
|---|---|---|---|
| The largest batch of eight layers that fits, in rows | 41984 | 80896 | 80896 |
| A step of three layers, batches of 2048 and 4096, against full width | 1 | 1.08, 0.94 | 1.08, 0.90 |
| A step of eight layers, batches of 2048 and 4096, against full width | 1 | 0.77, 0.55 | 0.80, 0.59 |
| The validation loss of the passengers' network, 30 epochs, three seeds, against full width | 0.4128 | +0.19 per cent | −1.20 per cent (−0.27 with the loss scale) |

Each step time is the median of 11 runs taken in turn, one process to a run.

### Scaling the loss

`new FitOptions(seed) { LossScale = LossScale.Dynamic() }` is PyTorch's gradient scaler, and in a declaration it is
`.LossScale(65536)`. Every gradient is worked back from a seed that is a power of two, so scaling and scaling down again costs not a
digit. A step whose gradients are not numbers is skipped — nothing moves — the scale is halved and `Epoch.Skipped` counts it; after
2000 clean steps in a row the scale doubles. `LossScale.Fixed(scale)` stays where it is. A run that scales is the run that does not,
to the bit, wherever nothing overflows; `BFloat16` with a scale gave the same numbers to the digit as without one. A checkpoint records
the scale and where it had got to, and a run going on from it under another scale, or none, is refused.

### Working layers out again

`new FitOptions(seed) { Recompute = Recompute.Layers("encoder") }`, or `.Recompute()` in a declaration, throws a layer's workings away
after its forward pass and works them out again when the way back reaches it: one more forward pass of that layer, the same run to the
bit, and a larger batch in the same memory. It pays most for a layer whose workings are larger than what it makes — attention, a
recurrent layer, an encoder block. Four encoder blocks of 128 channels over 128 steps fit 384 series kept and 1344 worked out again;
a stack of eight dense layers fits 41984 rows kept and 48128 worked out again, at a step 1.2 to 1.3 times as long.

### A full card is asked again

What libtorch holds is let go of by the .NET collector, which runs when it is told of enough memory and not when the card is full.
An allocation that fails for want of room while the card holds garbage the collector has not reached is asked for again, once,
after a collection. The largest batch of the eight-layer stack that fits at full width went from 21504 rows to 41984.

## Gradients

Gradients are worked out on libtorch as on every engine: by the recording DeepSharp writes as a pass runs, from one
rulebook of how each operation sends a gradient back. Each rule is checked by nudging its inputs and watching the loss.

libtorch keeps a history of its own, but it is never switched on. It works only for tensors marked, before the pass, as
wanting a gradient, and only while a mode is switched on for the thread that runs it. That would mean a mark on a tensor
the network, its best epoch and its checkpoints share, and a switch that is a shared instance by another name.

The way back is worked out only towards the tensors asked for, as libtorch's own records only what wants a gradient: a
training step asks for no gradient of its own rows.

A tensor libtorch made stays where libtorch keeps it between operations. An engine that keeps its tensors so takes two
in a Titanic step — the batch's rows and their answers — and copies one out, the loss. An engine that copied every
tensor in and out of every operation copied 256, as measured on the tests' own engine on memory outside .NET.

## Memory

What the engine makes stays in libtorch's memory, on the processor or the card, and is let go of once nothing holds it.

### Dispose scopes do not end what a run holds

TorchSharp ends every tensor with whatever dispose scope was open on the thread that made it. The engine takes each
tensor out of any such scope the moment it exists. So a scope of yours around a run ends without touching the
network's slots, what its optimizer remembers, the best epoch or a checkpoint you keep.

Nothing but the collector ends a tensor. Since the collector cannot see libtorch's memory, each tensor tells it how
many bytes it holds: of five hundred tensors of four megabytes made and dropped one after another, at most eleven were
alive at once, where told nothing all five hundred were.

Nothing is let go of sooner, at the end of a step, because what a step made may be held by code of yours — a layer
written as code can keep a tensor of its pass.

### What a run keeps

What a run keeps is what something holds:

- the network's slots;
- what the optimizer remembers of each;
- the best epoch's slots, when the run is to end holding them;
- each checkpoint you keep, which holds its own epoch's slots, the optimizer's memory and the best epoch's slots as they
  stood when it was taken — on a card, in the card's memory.

Two thousand steps of a small convolution on the card left its memory where the first thirty had. libtorch's context
and cache took 283 MiB of it, and the most the run held besides was 12 MiB more, as much in the first thousand steps
as in the second.

## Checkpoints

A checkpoint records the engine its run was on:

- `torch`;
- the libtorch it runs on, as TorchSharp states it — 2.10.0.0 for TorchSharp 0.107.0;
- its device, `cpu` or `cuda:0`.

A run goes on from it only on an engine made the same way, on the same device with the same libtorch. Handed another,
it is refused, naming both, before anything is put back.

Why: gone on from on another engine, after its first, fifth, tenth or twentieth epoch alike, the networks sample's
Titanic run kept the same epoch and ended with weights up to 3.0e−7 from the run it was taken of — another run, under
the same seed, with nothing to tell the two apart.

An engine of your own names its version and its device by implementing `INamesItsVersionAndDevice`. One that does not
is recorded by its name alone.

## When it is the faster

It depends on the size of the work. Measured side by side on one machine, an AMD Ryzen 9 9950X3D, in a harness that
hands every step fresh copies of its rows:

| | light engine | libtorch, processor | RTX 5070 Ti |
|---|---|---|---|
| a Titanic training step: 32 rows of 14 features, a dense layer of 16 | 38.8 µs | 336 µs on one thread, 365 on sixteen | 1.2 ms |
| a convolution's step: 32 images of 28 by 28, eight filters of 3 by 3 | 12.1 ms | 3.5 ms on one thread, 2.2 on sixteen | 1.8 ms |
| the same over 256 images with 32 filters | 345 ms | 27.5 ms | 5.0 ms |

- **At Titanic's size** the light engine is the faster. libtorch spends longer handing each small operation over than
  the operation takes, and a card longer still, each operation handed across to it and the loss read back.
- **At a convolution's size** libtorch is the faster, and a card pays at a larger size still.
- **At attention's size** libtorch is the faster by far: it multiplies a batch of series block by block with its own batched
  product, so 32 series of 128 steps and 128 channels over 8 heads take about 45 milliseconds a training step where the light
  engine takes about 500.

These are one machine's numbers, not a promise about another's.

## How it is checked

The engine's tests are a suite of their own, `Tst/DeepSharp.Backends.TorchSharp`, because they carry libtorch, which
the library's own suite never does.

- They run every engine contract on libtorch on Windows and on Linux, on .NET 10.
- Built with `-p:Libtorch=cuda`, they bring a card's libtorch instead, and the tests that need a card run where there
  is one.

And before a package leaves a run of the workflows, an application that references the engine's package just made, and
nothing of DeepSharp's source, is started twice:

- brought no libtorch, it is refused, naming every package that brings one;
- brought the processor's, it fits a step of the networks sample's Titanic pipeline.

```
dotnet pack DeepSharp.slnx -c Release -o nupkgs
bash tools/torch/check.sh nupkgs
```

## What it is not

- **Hand-written GPU code.** The card is reached through libtorch, which already reaches it; no CUDA is written here.
- **A word on the pipeline.** The pipeline is the recipe for the data and knows no learner, so there is no
  `.UseTorch()` on it: a declaration names its engine as a word, `.On("torch")`, and the application says what that
  word stands for where the arithmetic is asked for.
- **Required.** The core carries the light engine, which needs nothing installed and travels inside an application;
  this is a package of its own, and a project that does not want libtorch never carries it.
