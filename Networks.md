# Networks

The learning half: the layers, the losses, the optimizers and the loop that trains them; a network described in
Keras's words, written as code or declared in the chain of the pipeline that prepares its rows, which is the same
network whichever way it is written; and a network trained behind a pipeline, measured by its report, drawn, and kept
with that pipeline as one file. The layers and the loop live in `DeepSharp`, beside the tensors. Where a network meets
a pipeline is `DeepSharp.Learners.Networks`, and the charts are `DeepSharp.Charts` — each a package of its own, so a
project carries only what it uses. The arithmetic runs on the light engine unless you hand it another, such as
libtorch — [[TorchSharp backend]] — and a network PyTorch, Keras or an ONNX exporter saved is read into the same
network — [[Importing a model]].

```
dotnet add package DeepSharp
dotnet add package DeepSharp.Pipelines
dotnet add package DeepSharp.Learners.Networks
dotnet add package DeepSharp.Charts
```

## One network, start to finish

<!-- example: titanic -->
```csharp
using DeepSharp.Charts;
using DeepSharp.Learners.Networks;
using DeepSharp.Networks;
using DeepSharp.Pipelines;

var pipeline = Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp", "parch").Category("pclass", "sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitStratified("survived", train: 0.70, validation: 0.15)
    // ---- nothing above this line learns from the rows ----
    .Target("survived")
    .FillMissing("age", With.Median)
    .EncodeCategories()
    .Normalise("age", "fare", "sibsp", "parch")      // a network takes every feature between -1 and 1: the default
    .Report(report => report
        .Measure(Metric.Accuracy, Metric.Precision, Metric.Recall, Metric.ConfusionMatrix)
        .On(Part.Train, Part.Validation, Part.Test)
        .As(Shown.Numbers, Shown.Drawn))
    .WithTensorflow(network => network                // and the network those rows train
        .Dense(16).Relu().Dense(1)
        .Adam(0.01)
        .BinaryCrossEntropy()
        .Run(seed: 20260929, epochs: 100)
        .StoppingAfter(patience: 10))
    .Build();

var trained = pipeline.Train();

var test = trained.Measures!.Parts[^1];               // the test rows' measures, each beside the average's
File.WriteAllText("titanic.network.json", trained.ToJson());
File.WriteAllText("titanic-loss.svg", trained.History!.LossCurve());
```

The network learns from the training rows and is judged by the validation rows once an epoch; the test rows never
reach the loop, and the report measures them once it has learned. Run on the published file, it stopped after 46
epochs, kept the network of its 36th, and got 0.815 of the test passengers right, where predicting the training rows'
most common answer gets 0.615. The networks sample in the repository trains it, a price five days on and a day's bikes
hour by hour, and prints what each did.

## Three ways to describe one network

Keras's words, code, or the chain of the pipeline that prepares the rows. All three lower to the same network, number
for number, and the third has a section of its own, below.

**In Keras's words.** `new Sequential()` and then the layers — `.Dense(units)`, `.Relu()`, `.Tanh()`, `.Sigmoid()`,
`.Dropout(rate)`, `.BatchNorm()`, `.LayerNorm()`, `.Reshape(shape)`, `.Flatten()`, and for a series, an image or a volume
`.Conv1D(filters, window)`, `.Conv2D(filters, window, groups)`, `.Conv3D(filters, window)`, `.DepthwiseConv2D(multiplier, window)`,
`.Conv2DTranspose(filters, window)`, `.Pad2D(border)`, `.MaxPool2D(2)`, `.AvgPool1D(window)`, `.AdaptiveAvgPool2D(rows, columns)`,
`.GlobalAvgPool2D()` and `.SpatialDropout2D(rate)` — set out below, under A series, an image, a volume — and nothing about
widths: each is worked out from the shape of an example as it reaches the layer, a row of numbers for a dense layer, an
image of rows, columns and channels for a convolution. A word an example cannot reach is refused,
naming the word, where it stands and what reached it:

```
This network cannot be lowered at 36: word 2, dense, takes each example as a row of numbers, and each reaching it is 6x6x1: flatten it first.
```

`Compile` takes the description as it stands and draws nothing. The network is built at its first fit, from the shape
of the rows it learns from and the run's seed, so the one seed the history records reproduces the whole run — what
the layers start at, the order of every epoch's rows, what every dropout leaves out. `.Input(shape)` states the shape of
an example, so every word is checked where the description is compiled; to hold the network before any rows, lower it
by hand — `description.Lower(new Shape(14), new RandomStream(42))` — and compile that.

The words take Keras's settings where Keras's differ: `.BatchNorm(momentum, epsilon)` takes Keras's momentum — the
share of the running statistics a training batch leaves as they were, 0.99 in Keras — and keeps its complement, with
Keras's epsilon, and `.LayerNorm(epsilon)` takes Keras's epsilon; without settings, both are PyTorch's. A window padded
as TensorFlow's `padding='same'` is `new Window(3, 3) { Stride = 2, PaddingMode = PaddingMode.Same }`. And a last
`.Sigmoid()` before `BinaryCrossEntropy`, Keras's habit, is lifted into the loss, which applies the sigmoid itself: the
network ends at the layer before it, so every prediction goes through one sigmoid, not two. A stack that ends in a
`Sigmoid` layer is refused where it is compiled with such a loss, naming the layer.

**As code.** A network is a layer that holds layers, and a `LayerStack` holds them in order:

```csharp
using DeepSharp.Networks;

var stream = new RandomStream(42);
var network = new LayerStack(
    new Dense(14, 16, stream.Draw("initialise:0", 0, 0)),
    new Relu(),
    new Dense(16, 1, stream.Draw("initialise:2", 0, 0)));
```

That is exactly what the words above lower to under the same stream: the same numbers, bit for bit, and the same
file. A network with a forward pass of its own derives from `Network`, adds its layers by name with `AddLayer` and
says what it does in `Compute`; to be saved in its file, it says the name the file knows it by and how it is built
again from what it wrote:

```csharp
using System.Text.Json;
using DeepSharp.Networks;
using DeepSharp.Tensors;

public sealed class Passenger : Network, ISaved<Passenger>
{
    private readonly Dense _hidden;
    private readonly Dense _out;

    public Passenger(Draws draws)
    {
        _hidden = AddLayer("hidden", new Dense(14, 16, draws));
        _out = AddLayer("out", new Dense(16, 1, draws));
    }

    public static string Name => "passenger";                   // what its file calls it

    public static Passenger Rebuild(JsonElement settings, Rebuilding rebuilding) => new(rebuilding.Draws);

    public void WriteSettings(Utf8JsonWriter writer)             // nothing: its layers write their own
    {
    }

    protected override Tensor Compute(Tensor input, Pass pass) =>
        _out.Forward(pass.Backend.Relu(_hidden.Forward(input, pass)), pass);
}
```

A program that reads its file back registers it with the catalog it reads with:
`TrainedNetwork.FromJson(text, NetworkCatalog.BuiltIn().Register<Passenger>(), StepCatalog.BuiltIn())`. One that is not
registered is refused, naming it, rather than read as something else.

Every number a network holds is a slot with a dotted path — `hidden.weight`, `0.bias`, `2.running_mean` — its own
first, then those of the layers it holds; `Slots()` lists them, and `HeldLayers()` every layer a layer holds, each with
its path, so the layer holding any slot is named by the slot's path. A `Parameter` is moved by the optimizer; a
`RunningStatistic`, such as a batch normalisation's mean, only by a training pass, so the validation rows never shape
what the network keeps. A pass says whether it trains or evaluates, which is why no layer has a mode to switch.

## Declared with the pipeline

This is the door the page opened with, written out. The chain that prepares the rows names the network they train,
below its output — `.WithTensorflow(…)` in the words TensorFlow and Keras use, `.WithTorch(…)` in the words PyTorch
uses — and `pipeline.Train()` runs the pipeline and trains exactly that network. A network written beside its pipeline
and fitted by hand is the other door, and the sections below it are about both:

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Networks;
using DeepSharp.Pipelines;

var pipeline = Pdd.Create()
    .ReadCsv("btceur-1d.csv")                                // declared, not opened
    .Declare(schema => schema
        .Timestamp("timestamp")
        .Number("close")
        .Optional("trades", ColumnKind.Number))              // a column that may have gaps
    .OrderBy("timestamp")
    .SettleGaps(gaps => gaps.Zero("trades"))                 // the gaps first: a quiet day traded nothing
    .AddFeature("turnover", "close", Arithmetic.Times, "trades") // then the features, worked out from settled columns
    .SplitByTime("timestamp", train: 0.70, validation: 0.15, gap: 1) // then the split: test is the rest
    .Ahead("close", 1, AheadAs.Return)                       // the answer: tomorrow's return
    .Drop("timestamp")                                       // what no model reads, before what learns
    .Normalise(scale => scale                                // and below it what learns from the training rows alone
        .Columns("close", "turnover")                        // where this pipeline's features land: -1 to 1 by default
        .MaxAbs("trades"))                                   // a count, divided by its largest, so a quiet day stays nought
    .Report(report => report.Measure(Metric.Rmse).On(Part.Validation, Part.Test).As(Shown.Numbers))
    .WithTensorflow(network => network                       // and the network these rows train
        .Dense(8).Relu().Dense(1)                            // Keras's words: the widths come from the rows
        .Adam()
        .MeanSquaredError()
        .Run(seed: 42, epochs: 20))
    .Build();

var trained = pipeline.Train();                              // the course, from the file to the trained model

var file = trained.ToJson();                                 // the network and its pipeline, one file
```

`btceur-1d.csv` is a file of your own, and none ships here: a row a day of bitcoin's price in euros, under a header
that names `timestamp`, `close` and `trades`. [[Live sources]] lands a file with those columns among its ten.

The network is one more step of the declaration, so the file says what was trained behind its steps, and training it
again from the file gives the same network, number for number. `Train()` runs the pipeline for the learner the
declaration names, trains the network, measures it as the pipeline's report declares, and hands back the same
`TrainedNetwork` a network written as code gives — a test holds the declared network and the hand-written one to the
same numbers. `prepared.Train()` does it for a run already in hand, and a pipeline that names no learner says so
rather than guessing one. [[Pipeline]] has the step as a file holds it, and a block of the [[Notebook]] holds the same
step.

**The words.** They are the ones a network's own file writes, so a declaration and the network it trains say `dense`
and `adam` alike and nothing is translated between them, and each takes the settings it takes in that file:

| | | |
|---|---|---|
| `.Dense(units)` | `dense`: `units` | A layer that answers with that many numbers, each a weighted sum of the ones below it. |
| `.Relu()`, `.Tanh()`, `.Sigmoid()` | `relu`, `tanh`, `sigmoid`: nothing | The activations: what is below nought left at nought, every number squashed between minus one and one, or between nought and one. |
| `.Dropout(rate)` | `dropout`: `rate` | Leaves a share of the numbers out at every pass while training, and none while serving. |
| `.BatchNorm(momentum, epsilon)` | `batchNorm`: `momentum`, `epsilon` | Brings every number to the mean and spread of the rows it was trained on. |
| `.LayerNorm(epsilon)` | `layerNorm`: `epsilon` | Brings every number of one row to that row's own mean and spread. |
| `.Sgd(rate, momentum)` | `sgd`: `rate`, `momentum` | Moves every number against its gradient, carrying some of the last step's velocity. |
| `.Adam(rate, epsilon)` | `adam`: `rate`, `firstMoment`, `secondMoment`, `epsilon` | Moves every number by a running mean of its gradients over the root of a running mean of their squares. |
| `.AdamW(rate, weightDecay, betas, epsilon)` | `adamw`: `rate`, `firstMoment`, `secondMoment`, `epsilon`, `weightDecay` | Adam, with every number shrunk towards nought before its step, apart from its gradient. |
| `.RmsProp(rate, alpha, momentum, epsilon)` | `rmsprop`: `rate`, `alpha`, `epsilon`, `momentum` | Moves every number by its gradient over the root of a running mean of the squares of its gradients. PyTorch's words only. |
| `.Nadam(rate, betas, momentumDecay, epsilon)` | `nadam`: `rate`, `firstMoment`, `secondMoment`, `epsilon`, `momentumDecay` | Adam with Nesterov's momentum, warmed up over the steps. PyTorch's words only. |
| `.MeanSquaredError()`, `.CrossEntropy()`, `.BinaryCrossEntropy()` | `meanSquaredError`, `crossEntropy`, `binaryCrossEntropy`: nothing | What the answers are judged by: an answer that is an amount, one among several classes read through a softmax, or a chance read through a sigmoid. |
| `.EarthMoversDistance()` | `earthMoversDistance`: nothing | An answer of shares of a whole in an order, read through a softmax: how far along the order the predicted shares have to move to be the answer's. Refused where the output is not `ordered`. |
| `.StepDecay(every, factor)`, `.ExponentialDecay(factor)`, `.CosineDecay(epochs, minimum)`, `.WarmUp(epochs, start)` | `schedule`: `stepDecay`, `exponentialDecay`, `cosineDecay`, `linearWarmup` | How the rate changes from epoch to epoch; one schedule a declaration, the last said. Left out, the optimizer's own rate every epoch, and nothing is written. |
| `.ClipGradients(norm)` | `clip`: a number | The most norm the gradients of a step may have together before they move the network. Left out, they are not clipped, and nothing is written. |
| `.StoppingAfter(patience, least, restoreBest)` | `patience`: `patience`, `least`, `best` | Stops once the validation loss has not fallen for as many passes as it waits; `least` is how far it has to fall below the best to count, and `best` whether the run ends holding the numbers of its best pass. |
| nothing said | `never`: nothing | The run goes on to its last pass. |
| `.Run(seed, epochs, batch)` | `seed`, `epochs`, `batch` | The number every random draw of the run is worked out from, how many times it goes over the training rows at most, and how many rows one step is worked out from. |
| `.On(engine)` | `engine` | The name of the engine the run happens on. |

Every number is written down, the ones a chain names and the ones it leaves unsaid alike — `.Run(seed)` writes a
hundred epochs and batches of thirty-two, and a chain that never says when to stop goes on to its last pass — and a
file that leaves a setting out is refused where it is read.

**What the two doors write differently.** The words TensorFlow and Keras use and the words PyTorch uses name the same
layers, optimizers and losses, and both run on the light engine and on libtorch alike: a vocabulary is a way of
speaking, never an engine. They differ in the number each writes where a chain says none, because the two libraries
leave different ones:

| Where a chain says nothing | `.WithTensorflow(…)` | `.WithTorch(…)` |
|---|---|---|
| `.Adam()`'s `epsilon` | `1e-07` | `1e-08` |
| `.Sgd()`'s `rate` | `0.01` | `0.001` |
| `.BatchNorm()`'s `momentum` and `epsilon` | `0.99` and `0.001` | `0.9` and `1e-05` |
| `.LayerNorm()`'s `epsilon` | `0.001` | `1e-05` |

So the two write different files, which is right, since they are different runs. The file names no vocabulary: it says
which run was asked for rather than which library asked for it, and nothing would read a name.

**What is not declared.** A pipeline hands over a flat row of numbers, so the layers that work on a row are here and
the ones that work on an image — a window over it, a reshaping of it — are not: a network that takes images is written
as code and trained on data a pipeline did not prepare.

**Which engine.** The step names the engine its run happens on — `light` unless said, `.On("torch")` in the chain —
and the application says what the name stands for before the run: `new Engines().Use("torch", TorchBackend.OnCpu())`
gives the name an engine, and `pipeline.Train(engines)` trains on it. So one declared network runs on the light engine
on a machine with nothing installed and on libtorch where libtorch is there, without a word of the file changing —
[[TorchSharp backend]] has the engine — and which device it works on is the application's to say. A name nothing was
given is refused by name, with what to do, rather than answered by an engine that would quietly give other numbers.

**Read back.** `trained.ToJson()` writes the network and its pipeline as it always did, and the pipeline carries the
step, so a program that reads the file teaches its catalog the verb — `TrainedNetwork.FromJson(text,
NetworkCatalog.BuiltIn(), StepCatalog.BuiltIn().WithNetworks())` — and a catalog that was never taught says which
package brings it.

## The layers

| | |
|---|---|
| `Dense(inputs, outputs, draws)` | Every value an example holds, weighed into each of so many. |
| `Relu`, `Tanh`, `Sigmoid` | The activations. |
| `Dropout(rate)` | Leaves out a share of the values while training, and scales what it keeps, so evaluation lets everything through. |
| `BatchNorm(features)` | Each feature normalised over the batch while training, and by the means and spreads it kept while evaluating; its `Momentum` is PyTorch's, the share a new batch takes. |
| `LayerNorm(features)` | Each example normalised over its own features. |
| `Conv1D`, `Conv2D`, `Conv3D` `(channels, window, draws)` | A window slid along each series, over each image or through each volume, channels last, as Keras keeps them; padded by the border it states, as TensorFlow's 'same', or — along a series — as Keras's 'causal'. Its `Channels` say how many it reads, how many it makes and in how many groups: one group weighs every channel into every channel, a group for every channel is a depthwise convolution. The two numbers alone, `(inChannels, outChannels, window, draws)`, mean one group. |
| `Conv1DTranspose`, `Conv2DTranspose`, `Conv3DTranspose` `(channels, window, draws, outputPadding)` | Gives back the places an ordinary convolution takes away: each place of the example spread over a window's worth of places and added where they overlap. Its border is stated at each end — it makes the example a worked-out border would be read from — and `outputPadding` keeps so many places at the end of each axis. |
| `Pad1D`, `Pad2D`, `Pad3D` `(border, value)` | Adds places at each end of each axis and does nothing else: nothing in them, or the value given. |
| `AdaptiveAvgPool1D`…`3D`, `AdaptiveMaxPool1D`…`3D` `(sizes)` | Pools to a size rather than by a window: place *i* takes the stretch of the example that belongs to it, so the stretches overlap where the size does not divide the length, and the example comes out the `sizes` it is given whatever it was handed. |
| `MaxPool1D`, `MaxPool2D`, `MaxPool3D` `(window)` | The largest of what a window covers, for each channel on its own. |
| `AvgPool1D`, `AvgPool2D`, `AvgPool3D` `(window)` | The average of it; a border the window pads with is left out of the average unless `CountsPadding` says it counts. |
| `GlobalMaxPool1D`, `GlobalMaxPool2D`, `GlobalMaxPool3D`, `GlobalAvgPool1D`, `GlobalAvgPool2D`, `GlobalAvgPool3D` | The largest, or the average, of a whole channel: a row of channels for each example, or — with `KeepsAxes` — the axes it pooled kept as axes of one place. |
| `SpatialDropout1D`, `SpatialDropout2D`, `SpatialDropout3D` `(rate)` | Leaves out whole channels of an example, in every place at once, while training; what is kept is scaled as dropout's is. |
| `Flatten`, `Reshape(each)` | An example laid out as one row, or in another shape holding as many values. |

Each starts as PyTorch's does — weights uniform by the number of values that reach them, biases within one over its
square root — and each forward pass and its gradients were matched against PyTorch's on the same rows. A `Sequential`'s
`Dense(units, initialiser)` starts a layer's weights another way, an `Initialiser` of your choosing; `Dense(units)` is
what it was.

## A series, an image, a volume

The same layers walk one axis, two or three. A window is a `Window1D(length)` for a series, a `Window(height, width)` for an
image and a `Window3D(depth, height, width)` for a volume; each moves `Stride` places at a time — one number for every axis,
or a number of its own for each, `new Window(3, 3) { Stride = new Steps(2, 1) }` — holds cells `Dilation` places apart (one,
neighbours), takes the last place whose patch overhangs the end when `RoundsUp` says to, and pads by `Padding` places on
every side, by a `Border` of before and after for each axis, or as TensorFlow's and Keras's `padding='same'` does
(`PaddingMode.Same`: as many places as the stride fits, the odd place after), or — for a series — as Keras's
`padding='causal'` (`PaddingMode.Causal`): the window's length less one places before the series and none after it, so
no place sees what follows its own. A series is laid out step by channel, an image row by column by channel, a volume plane
by row by column by channel: channels last, as Keras keeps them.

<!-- example: series -->
```csharp
using DeepSharp.Networks;
using DeepSharp.Tensors;

// A series of 64 steps of 3 channels, in which a bump is somewhere.
var description = new Sequential()
    .Input(new Shape(64, 3))
    .Conv1D(16, new Window1D(5) { PaddingMode = PaddingMode.Causal })   // no place sees what follows it
    .Relu()
    .MaxPool1D(2)                                                        // runs of two, not overlapping
    .SpatialDropout1D(0.2)                                               // whole channels left out while training
    .Conv1D(16, new Window1D(3) { PaddingMode = PaddingMode.Same })
    .Relu()
    .GlobalMaxPool1D()                                                   // the strongest place of each channel
    .Dense(1);

var compiled = description.Compile(new Adam(0.01), new BinaryCrossEntropy());
```

A pooling written with a size, `MaxPool2D(2)`, takes runs that do not overlap, as Keras's pooling does by default; written
with a window, `MaxPool2D(new Window(3, 3) { Stride = 2, Padding = 1 })`, it walks as that window does. The largest a window
covers is the first of values that tie, and the gradient of a loss goes to it alone, as PyTorch's max pooling sends it. A
window over a border sees the values of the example only: the largest is never a nought the border supplies, and an average
leaves the border out of its count, as TensorFlow's and ONNX's do. PyTorch counts a border it pads with, so a network trained
there is `AvgPool2D(window) { CountsPadding = true }`. A global pooling gives a row of channels, which a dense layer takes
directly; `KeepsAxes` keeps the axes it pooled as axes of one place, as Keras's `keepdims` and ONNX's global pools do.

A convolution's kernel is one matrix for every axis: as many rows as the window holds values, channels in included, by as
many columns as channels out, which is Keras's kernel flattened. Its start is PyTorch's. Every value and every gradient of
the convolutions and the poolings was matched against PyTorch's on every engine, to a ten-thousandth for a convolution and a
hundred-thousandth for a pooling; the border PyTorch cannot say — a stride with 'same', a causal border — is worked out as
TensorFlow works it out and padded by hand, so the numbers are still PyTorch's arithmetic over it. The kinds in a network's file are `conv1d`,
`conv2d`, `conv3d`, `conv1dtranspose`…`3dtranspose`, `pad1d`…`3d`, `maxpool1d`…`3d`, `avgpool1d`…`3d`,
`adaptivemaxpool1d`…`3d`, `adaptiveavgpool1d`…`3d`, `globalmaxpool1d`…`3d`, `globalavgpool1d`…`3d` and
`spatialdropout1d`…`3d`; a library older than this one refuses them by name.

A convolution of groups holds a kernel as small as its groups — the values of its window for the channels of one group, by
the channels it makes — on purpose: a kernel of the full size with noughts off the diagonal would receive gradient in those
noughts, and a convolution trained that way stops being grouped. `DepthwiseConv1D(multiplier, window)`, `DepthwiseConv2D`
and `DepthwiseConv3D` are the description's words for a group of every channel making so many channels of each; Keras's
separable convolution is one of those and a convolution of a window of one place after it, which is how such a file is read.

What is not built is refused where a source says it: a max pooling's `storage_order`, and the places a max pooling picked
as a second output. The rest of what this page used to list — a stride of its own for each axis, a dilated window, channels
in groups, a pooling that rounds its number of places up (`ceil_mode`), a pooling to a size, a transposed, depthwise or
separable convolution, and a layer that only pads — is built, each with its values and its gradient matched to the
framework that has it, on every engine.

## Losses, optimizers and schedules

| | |
|---|---|
| `MeanSquaredError` | For amounts: the numbers as they are. |
| `CrossEntropy` | For shares of a whole: the numbers through a softmax. |
| `BinaryCrossEntropy` | For chances: each number through a sigmoid. |
| `EarthMoversDistance` | For shares of a whole in an order, as bands of weight are: the numbers through a softmax, and how far, along the order, the predicted shares have to move to be the answer's. |
| `Sgd(rate) { Momentum }` | PyTorch's stochastic gradient descent. |
| `Adam(rate) { Betas, Epsilon }` | PyTorch's Adam. |
| `AdamW(rate) { Betas, Epsilon, WeightDecay }` | PyTorch's AdamW: every number is shrunk by the rate times the decay before Adam's step, apart from its gradient. |
| `RmsProp(rate) { Alpha, Epsilon, Momentum }` | PyTorch's RMSprop, without centring or decay. |
| `Nadam(rate) { Betas, Epsilon, MomentumDecay }` | PyTorch's NAdam. |
| `ConstantRate`, `StepDecay`, `ExponentialDecay`, `CosineDecay`, `LinearWarmup` | How the rate changes from epoch to epoch; a warm-up rises in a straight line from a share of the rate to the whole of it, and may hand over to another schedule. |

A loss takes the network's raw numbers and says how they are read, so there is no softmax layer to forget or to apply
twice, and a prediction goes through the same activation. It is always named, and it refuses a row whose answers it
could not have meant — shares that do not sum to one, a chance above one — naming the row as it was read, before
anything is trained on it.

**The earth mover's distance** is the loss for an answer whose columns are in an order. It adds up the predicted shares
and the answer's from the first column, and the loss is the size of the difference between the two, summed over every
column but the last — where both have added up to one — and averaged over the batch: a prediction one band off costs one,
and ten bands off costs ten, which a cross-entropy cannot tell apart. It is the distance `Metric.Emd` measures. A pipeline
whose output does not say its columns are `ordered` is refused it, by name, before anything is trained. With a
`remainder` on the output the bands are compared as shares of what they hold together and the last answer, what is left, by
the size of how far its share is off, so moving a share into what is left is never taken for moving it along the order.
The squared form of the distance was measured on synthetic flocks and ended behind the cross-entropy, so it is not built.

**AdamW, RMSprop and Nadam** are matched to PyTorch 2.14.1 step by step, on the light engine and on libtorch alike, and
each remembers its slots by parameter under PyTorch's names — `exp_avg`, `exp_avg_sq`, `square_avg`, `momentum_buffer`
and the steps — so a checkpoint carries them. Where a vocabulary cannot name one honestly the door refuses: RMSprop and
Nadam are declared in PyTorch's words only, because Keras's differ in arithmetic, and `AdamW` in Keras's words writes
PyTorch's numbers.

**An optimizer of your own.** `Optimizer` is open: a subclass says what it remembers of each parameter with `MemoryOf`
and takes it back with `Recall`, which hand and take a `SlotMemory`, and registered with a catalog by name it goes through
a checkpoint file and on from it bit for bit. A loss of your own derives from `Loss` as it did. Neither is a word of a
declared network: a pipeline's file names the shipped words, because a vocabulary a file names must be one every reader has,
and a network of your own is compiled and fitted by hand.

## The loop

`compiled.Fit(train, validation, new FitOptions(seed))` trains on rows of tensors, and `compiled.Fit(prepared,
options)` on the rows a pipeline hands over. The seed is asked for and never assumed; the rest is Keras's fit: one
epoch and batches of thirty-two unless said, the rows shuffled afresh every epoch and the last batch kept short.
`EarlyStopping { Patience, MinDelta, RestoreBest }` stops the run as Keras's does, and restoring the best epoch brings
back every slot. A loss that is not a finite number stops the run with the epoch and the batch it came from. The options
hold the light engine unless they name another — `new FitOptions(seed) { Backend = engine }` — and that engine does the
whole run: the training passes, the looks at the validation rows and the report's measures. Every batch's gradients are
worked out by a recording of its pass, and only towards the slots the optimizer moves: nobody asks how a batch's own rows
moved the loss, so that way back is never worked out.

`History` holds what the run did: every epoch's training loss, validation loss and rate, the seed, the best epoch and
why it stopped.

**Clipping, watching and stopping.** `GradientClip` in the options — `new FitOptions(seed) { GradientClip = new
GradientClip(1.0) }` — scales a step's gradients down to a norm together when they are over it, as PyTorch's
`clip_grad_norm_` does, and passes them untouched, to the last bit, when they are under; value by value clipping is not
built. `OnEpoch` is handed each epoch as it ends, in order, on the training thread, and `Cancellation` stops the run before
its next batch or its next look at the validation rows by throwing an `OperationCanceledException` and returning nothing —
no history, no best epoch put back. The network then holds what the last finished batch left it, so fitting it again goes
on from there, and a checkpoint taken before is as it was. A run that neither stops is the run without them, bit for bit.

**Checkpoints** are taken every epoch, or only when the validation loss improves, and a run goes on from one exactly as
if it had never stopped — on the engine it was taken on, bit for bit. A checkpoint records what its run went under: the
seed, the batch size, the early stopping, the clip and the engine, with the version and the device an engine that implements
`INamesItsVersionAndDevice` names. Handed another engine — or another seed, batch size, early stopping or clip — a run going on
from it is refused, naming each difference, before anything is put back, since it would be another run under the same
seed: gone on from on libtorch, the networks sample's Titanic run ended with weights up to 3.0e−7 from those of the run
it was taken of. The epochs are not among them, since going on to more of them is what a resume is for:

<!-- continues: titanic -->
```csharp
var prepared = pipeline.Run();                       // the rows alone, for a network written here rather than declared
var compiled = new Sequential().Dense(16).Relu().Dense(1).Compile(new Adam(0.01), new BinaryCrossEntropy());

compiled.Fit(prepared, new FitOptions(seed: 7)
{
    Epochs = 50,
    Checkpoints = new Checkpoints(checkpoint => File.WriteAllText("run.json", CheckpointFile.Write(compiled, prepared, checkpoint))),
});

var resumed = CheckpointFile.Read(File.ReadAllText("run.json"), NetworkCatalog.BuiltIn(), prepared);
var more = resumed.Compiled.Fit(prepared, new FitOptions(seed: 7) { Epochs = 100, ResumeFrom = resumed.Checkpoint });
```

`CheckpointFile.Read` reads the file once, whole, before it holds it to the pipeline handed over: its network is held to
the pipeline the file carries, and that to the one handed over. A checkpoint kept under keys of your own is read with
`NetworkDocument.ReadCheckpoint(json, network, training, catalog)`, its network and its run from one reading of the
text. A checkpoint 0.4.0 wrote records neither the batch size, nor the early stopping, nor the engine, and goes on under
whatever it is handed, as it did.

## Behind a pipeline

What both doors hand back — `pipeline.Train()` and `Fit(prepared, options)` — is a `TrainedNetwork`: the network, its
history, how the pipeline's report measured it, and what it predicts for rows that arrive later — in the answer's own
units, through the loss's activation and the pipeline's way back:

<!-- continues: titanic -->
```csharp
var passengers = new InMemoryRowSource(
    ["pclass", "sex", "age", "sibsp", "parch", "fare"],
    [["3", "male", "22", "1", "0", "7.25"], ["3", "Male", "22", "1", "0", "7.25"]]);

var predictions = trained.Predict(passengers);       // the chance each passenger survived: 0.16 for the first, as it ran here
var unfamiliar = predictions.Unfamiliar;              // nothing for the first; sex_other for the second
```

A target comes back as a value or the chance of one, a label as its chance, a share of a whole as a count by the row's
own total, and a return as a price by the row's own price. A class is never guessed: where the line between classes
lies is for the use to say. `trained.Predict(rows, engine)` serves on the engine handed in, for that call alone, and
`trained.Predict(rows)` on a light engine of its own; either asks the engine for thirty-two rows at a time, Keras's own
default, and no answer depends on which rows share its pass.

**What the network learned nothing about.** A feature that held one value on every training row taught the network
nothing. The encoder keeps a place for a category the training rows never held — `sex_other` — and marks a cell that was
empty — `sex_was_missing` — and on the Titanic passengers those are nought on all 623 training rows, so the first
layer's weights for them are still the random start's after training. A passenger written 'Male' is answered from there,
by the seed rather than by anything learned: across six seeds the same passenger was given 0.257 to 0.495 as 'Male',
against 0.162 to 0.186 as 'male'. `Unfamiliar` names, for each served row, the features it moves away from the one value
the training rows held, and the report counts the rows of each part that do, as `UnfamiliarRows` beside `Rows`. The
answer itself is left as it is: a pipeline that should answer no category its training rows never held declares
`EncodeCategories(unseen: Unseen.Refuse)`.

A network takes every feature on one scale, so it is refused a run made for a learner that does without the scales or
takes categories itself — `RunFor(Needs.NoScale)` or `RunFor(Needs.Categories)`, which [[Pipeline]] has — and fits behind
a run of every step. A pipeline read from its file holds no rows, and fitting behind it says so, and how to have them:
run its declaration over the rows, `new Pipeline(declaration, rows, folder).Run()`.

**One file.** `trained.ToJson()` writes the network and the pipeline it was trained behind together, and
`TrainedNetwork.FromJson(text, NetworkCatalog.BuiltIn(), StepCatalog.BuiltIn())` reads them back in a program that has
never seen the data — with `StepCatalog.BuiltIn().WithNetworks()` when the pipeline names its network. The network's
part says what it was trained on: its features, its answers and the output that named them, the seed, the epoch its
numbers come from, each feature that held one value on every training row, and the SHA-256 of the pipeline's own file
as it was fitted. The same names are not the same fit — fitted again on a few more rows, a pipeline keeps every
feature's name and moves the numbers it learned — so the network is read only beside the very fit it was trained
behind, and refused beside any other, when it is loaded and when a run goes on. A checkpoint is the same file with
what the run needs to go on, and serves as a trained network too. The file names no engine, so a network trained on
one engine is read back and served on another, and every line of it ends with a line feed, on every system.

The file is one text, and .NET makes no text longer than 1,073,741,791 characters, so the one file holds a network of up
to about 45 million parameters — its numbers take about 24 characters each — and a checkpoint under Adam, which keeps
two more numbers a parameter, one of about 14 million, or about 10 million keeping the best epoch's. Reading a network's
file takes 36 bytes a parameter — the text's own copy and the numbers — and a checkpoint under Adam 96, or 128 keeping
the best epoch's.

## The report and the charts

The measures a network is held to are the pipeline's, declared before any number exists: `.Report(...)` names them —
RMSE, MAE and R² for amounts; accuracy, precision, recall and the confusion matrix for classes; `Emd`, `Kl` and `Rps` for
shares of a whole, `Emd` and `Rps` along an order — the parts they are taken on, and how they are shown. [[Pipeline]] has the rules. Each measure is in the answer's own units, beside what predicting
the training rows' average would score, by scikit-learn's definitions for amounts and classes and scipy's for shares; the network's measures are taken on the engine its
run was handed, by the same evaluation it serves with.

`trained.Measures!.Report()`, in `DeepSharp.Charts`, is the report as it says its measures are shown — the numbers, the
charts or both — as one value whose `ToHtml()` gives its HTML, so a notebook's C# cell that ends with it shows the
report. What the report measured can also cross as text: `trained.Measures!.PredictionsToJson()` writes, for each part,
the key of each row and what was predicted for it, with the fit the predictions were made behind, and
`prepared.MeasureAgain(text)` measures that text again on another run of the same pipeline — refused beside any other
fit, as the network's file is. That is how a notebook's report block draws a network a C# cell trained: [[Notebook]].

`DeepSharp.Charts` draws them, as the text of an SVG, drawn with [MatPlotLibNet](https://github.com/xkqg/MatPlotLibNet):

| | |
|---|---|
| `history.LossCurve()` | The training loss of every epoch, and the validation loss beside it. |
| `history.LearningRates()` | The rate every epoch took: the schedule. |
| `measures.Bars()` | Every measure, each part's beside the average's. |
| `measures.ConfusionMatrices()` | Each confusion matrix as a heatmap of counts, a row to each class the rows held. |
| `measures.PredictedAgainstActual()` | What was predicted against what was there, part by part, beside the line where they agree. |
| `measures.Residuals()` | What was left over against what was predicted. |
| `correlation.Heatmap()` | A correlation, on the whole of its scale. |

## A network written down

A network's file holds the kinds it is made of — each by the name it is registered under, with the settings it is
rebuilt from — every slot's numbers by its path, and its loss. `NetworkDocument` writes and reads it, through a
`NetworkCatalog` of the kinds a reader knows; a network written as code is saved by a name of its own — it implements
`ISaved<T>` and is registered with `NetworkCatalog.BuiltIn().Register<Passenger>()` — and nothing is ever made from a
type looked up by its name. Read back, it is the same network to the last bit. Everything wrong with a file is said at
once, each at its line and column:

```
(9,13): 'dens' is not a kind this catalog knows. The nearest one it knows is 'dense'.
(15,7): '0.bias' is missing: every slot of the network is written.
(17,9): '0.weight' is a 4x1 slot here, and is written as 2x4x1.
```

Numbers trained somewhere else go into a network the same way: `network.Load(entries)` puts each into the slot its path
names, all of them or none, as PyTorch's `load_state_dict` does with `strict=True`, and refuses a missing, extra or
misshapen slot in the same words as the file does. A model PyTorch, Keras or an ONNX exporter saved is read so, into a
network written here or one its file describes — [[Importing a model]] has each reader.

## What is not here

- **A schedule that watches the validation loss.** The rows a model is chosen on would then shape the weights it is
  chosen for.
- **Weight decay on Sgd or Adam, Nesterov momentum, AMSGrad.** Each does nothing by default in PyTorch, and nothing asks
  for one; AdamW's decoupled decay is built.
- **Clipping each gradient value.** Nothing asks for it, and an exact clamp would be a second new member of the tensor seam in
  one release, which an engine written outside the library would have to write; the norm is clipped instead.
- **A word of your own for a loss or an optimizer in a pipeline's file.** Yours is code: compile and fit it by hand.
- **Hand-written GPU code.** A graphics card is reached through an engine that already reaches one: libtorch, through
  the [[TorchSharp backend]].
