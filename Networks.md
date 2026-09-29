# Networks

The learning half: the layers, the losses, the optimizers and the loop that trains them; a network described in
Keras's words or written as code, which is the same network either way; and a network trained behind a pipeline,
measured by its report, drawn, and kept with that pipeline as one file. The layers and the loop live in `DeepSharp`,
beside the tensors. Where a network meets a pipeline is `DeepSharp.Learners.Networks`, and the charts are
`DeepSharp.Charts` — each a package of its own, so a project carries only what it uses.

```
dotnet add package DeepSharp
dotnet add package DeepSharp.Pipelines
dotnet add package DeepSharp.Learners.Networks
dotnet add package DeepSharp.Charts
```

## One network, start to finish

```csharp
using DeepSharp.Charts;
using DeepSharp.Learners.Networks;
using DeepSharp.Networks;
using DeepSharp.Pipelines;

var prepared = Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp", "parch").Category("pclass", "sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitStratified("survived", train: 0.70, validation: 0.15)
    // ---- nothing above this line learns from the rows ----
    .FillMissing("age", With.Median)
    .EncodeCategories()
    .Normalise("age", Scale.MidRange)                // a network takes every feature between -1 and 1
    .Normalise("fare", Scale.MidRange)
    .Normalise("sibsp", Scale.MidRange)
    .Normalise("parch", Scale.MidRange)
    .Target("survived")
    .Report(report => report
        .Measure(Metric.Accuracy, Metric.Precision, Metric.Recall, Metric.ConfusionMatrix)
        .On(Part.Train, Part.Validation, Part.Test)
        .As(Shown.Numbers, Shown.Drawn))
    .Build()
    .Run();

var trained = new Sequential().Dense(16).Relu().Dense(1)
    .Compile(new Adam(0.01), new BinaryCrossEntropy())
    .Fit(prepared, new FitOptions(seed: 20260929)
    {
        Epochs = 100,
        EarlyStopping = new EarlyStopping { Patience = 10, RestoreBest = true },
    });

var test = trained.Measures!.Parts[^1];               // the test rows' measures, each beside the average's
File.WriteAllText("titanic.network.json", trained.ToJson());
File.WriteAllText("titanic-loss.svg", trained.History!.LossCurve());
```

The network learns from the training rows and is judged by the validation rows once an epoch; the test rows never
reach the loop, and the report measures them once it has learned. Run on the published file, it stopped after 46
epochs, kept the network of its 36th, and got 0.815 of the test passengers right, where predicting the training rows'
most common answer gets 0.615. The networks sample in the repository trains it, a price five days on and a day's bikes
hour by hour, and prints what each did.

## Two ways to describe one network

**In Keras's words.** `new Sequential()` and then the layers — `.Dense(units)`, `.Relu()`, `.Tanh()`, `.Sigmoid()`,
`.Dropout(rate)`, `.BatchNorm()`, `.LayerNorm()`, `.Reshape(shape)`, `.Conv2D(filters, window)`, `.Flatten()` — and
nothing about widths: each is worked out from the shape of an example as it reaches the layer, a row of numbers for a
dense layer, an image of rows, columns and channels for a convolution. A word an example cannot reach is refused,
naming the word, where it stands and what reached it:

```
This network cannot be lowered at 36: word 2, dense, takes each example as a row of numbers, and each reaching it is 6x6x1: flatten it first.
```

`Compile` takes the description as it stands and draws nothing. The network is built at its first fit, from the shape
of the rows it learns from and the run's seed, so the one seed the history records reproduces the whole run — what
the layers start at, the order of every epoch's rows, what every dropout leaves out. `.Input(shape)` states the shape of
an example, so every word is checked where the description is compiled; to hold the network before any rows, lower it
by hand — `description.Lower(new Shape(14), new RandomStream(42))` — and compile that.

**As code.** A network is a layer that holds layers, and a `LayerStack` holds them in order:

```csharp
var stream = new RandomStream(42);
var network = new LayerStack(
    new Dense(14, 16, stream.Draw("initialise:0", 0, 0)),
    new Relu(),
    new Dense(16, 1, stream.Draw("initialise:2", 0, 0)));
```

That is exactly what the words above lower to under the same stream: the same numbers, bit for bit, and the same
file. A network with a forward pass of its own derives from `Network`, adds its layers by name with `AddLayer` and
says what it does in `Compute`:

```csharp
public sealed class Passenger : Network
{
    private readonly Dense _hidden;
    private readonly Dense _out;

    public Passenger(Draws draws)
    {
        _hidden = AddLayer("hidden", new Dense(14, 16, draws));
        _out = AddLayer("out", new Dense(16, 1, draws));
    }

    protected override Tensor Compute(Tensor input, Pass pass) =>
        _out.Forward(pass.Backend.Relu(_hidden.Forward(input, pass)), pass);
}
```

Every number a network holds is a slot with a dotted path — `hidden.weight`, `0.bias`, `2.running_mean` — its own
first, then those of the layers it holds. A `Parameter` is moved by the optimizer; a `RunningStatistic`, such as a
batch normalisation's mean, only by a training pass, so the validation rows never shape what the network keeps. A pass
says whether it trains or evaluates, which is why no layer has a mode to switch.

## The layers

| | |
|---|---|
| `Dense(inputs, outputs, draws)` | Every value an example holds, weighed into each of so many. |
| `Relu`, `Tanh`, `Sigmoid` | The activations. |
| `Dropout(rate)` | Leaves out a share of the values while training, and scales what it keeps, so evaluation lets everything through. |
| `BatchNorm(features)` | Each feature normalised over the batch while training, and by the means and spreads it kept while evaluating; its `Momentum` is PyTorch's, the share a new batch takes. |
| `LayerNorm(features)` | Each example normalised over its own features. |
| `Conv2D(inChannels, outChannels, window, draws)` | A `Window` slid over each image, channels last, as Keras keeps them. |
| `Flatten`, `Reshape(each)` | An example laid out as one row, or in another shape holding as many values. |

Each starts as PyTorch's does — weights uniform by the number of values that reach them, biases within one over its
square root — and each forward pass and its gradients were matched against PyTorch's on the same rows.

## Losses, optimizers and schedules

| | |
|---|---|
| `MeanSquaredError` | For amounts: the numbers as they are. |
| `CrossEntropy` | For shares of a whole: the numbers through a softmax. |
| `BinaryCrossEntropy` | For chances: each number through a sigmoid. |
| `Sgd(rate) { Momentum }` | PyTorch's stochastic gradient descent. |
| `Adam(rate) { Betas, Epsilon }` | PyTorch's Adam. |
| `ConstantRate`, `StepDecay`, `ExponentialDecay`, `CosineDecay` | How the rate changes from epoch to epoch. |

A loss takes the network's raw numbers and says how they are read, so there is no softmax layer to forget or to apply
twice, and a prediction goes through the same activation. It is always named, and it refuses a row whose answers it
could not have meant — shares that do not sum to one, a chance above one — naming the row as it was read, before
anything is trained on it.

## The loop

`compiled.Fit(train, validation, new FitOptions(seed))` trains on rows of tensors, and `compiled.Fit(prepared,
options)` on the rows a pipeline hands over. The seed is asked for and never assumed; the rest is Keras's fit: one
epoch and batches of thirty-two unless said, the rows shuffled afresh every epoch and the last batch kept short.
`EarlyStopping { Patience, MinDelta, RestoreBest }` stops the run as Keras's does, and restoring the best epoch brings
back every slot. A loss that is not a finite number stops the run with the epoch and the batch it came from.

`History` holds what the run did: every epoch's training loss, validation loss and rate, the seed, the best epoch and
why it stopped.

**Checkpoints** are taken every epoch, or only when the validation loss improves, and a run goes on from one exactly as
if it had never stopped — on the same runtime, bit for bit:

```csharp
var compiled = new Sequential().Dense(16).Relu().Dense(1).Compile(new Adam(0.01), new BinaryCrossEntropy());

compiled.Fit(prepared, new FitOptions(seed: 7)
{
    Epochs = 50,
    Checkpoints = new Checkpoints(checkpoint => File.WriteAllText("run.json", CheckpointFile.Write(compiled, prepared, checkpoint))),
});

var resumed = CheckpointFile.Read(File.ReadAllText("run.json"), NetworkCatalog.BuiltIn(), prepared);
var more = resumed.Compiled.Fit(prepared, new FitOptions(seed: 7) { Epochs = 100, ResumeFrom = resumed.Checkpoint });
```

## Behind a pipeline

What `Fit(prepared, options)` gives back is a `TrainedNetwork`: the network, its history, how the pipeline's report
measured it, and what it predicts for rows that arrive later — in the answer's own units, through the loss's activation
and the pipeline's way back:

```csharp
var passengers = new InMemoryRowSource(["pclass", "sex", "age", "sibsp", "parch", "fare"], [["3", "male", "22", "1", "0", "7.25"]]);

var predictions = trained.Predict(passengers);       // the chance this passenger survived: 0.16, as it ran here
```

A target comes back as a value or the chance of one, a label as its chance, a share of a whole as a count by the row's
own total, and a return as a price by the row's own price. A class is never guessed: where the line between classes
lies is for the use to say.

**One file.** `trained.ToJson()` writes the network and the pipeline it was trained behind together, and
`TrainedNetwork.FromJson(text, NetworkCatalog.BuiltIn(), StepCatalog.BuiltIn())` reads them back in a program that has
never seen the data. The network's part says what it was trained on: its features, its answers and the output that
named them, the seed, the epoch its numbers come from, and the SHA-256 of the pipeline's own file as it was fitted. The
same names are not the same fit — fitted again on a few more rows, a pipeline keeps every feature's name and moves the
numbers it learned — so the network is read only beside the very fit it was trained behind, and refused beside any
other, when it is loaded and when a run goes on. A checkpoint is the same file with what the run needs to go on, and
serves as a trained network too.

## The report and the charts

The measures a network is held to are the pipeline's, declared before any number exists: `.Report(...)` names them —
RMSE, MAE and R² for amounts; accuracy, precision, recall and the confusion matrix for classes — the parts they are taken
on, and how they are shown. [[Pipeline]] has the rules. Each measure is in the answer's own units, beside what predicting
the training rows' average would score, by scikit-learn's definitions.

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

## What is not here

- **A schedule that watches the validation loss.** The rows a model is chosen on would then shape the weights it is
  chosen for.
- **Weight decay, Nesterov momentum, AMSGrad, AdamW.** Each does nothing by default in PyTorch, and nothing asks for one
  yet.
- **A GPU.** The arithmetic runs on .NET's own vector maths; a backend on libtorch is the next row of the [[Roadmap]].
