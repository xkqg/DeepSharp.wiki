# Searching for a network

## In short

A study tries several networks and keeps the one that did best: which learning rate, how many units, which activation. It
does so by the rule this library is built on: every candidate is trained on the rows the pipeline prepared, chosen between
by the validation rows, and never looked at on the test rows until one has been chosen. A `Comparison` asks the same
question one level up: did a change to the pipeline help?

| You want to… | Write |
|---|---|
| say what may vary | `new SearchSpace([new LogRange("rate", 1e-3, 1e-1), new WholeRange("units", 4, 32), new Choices("activation", ["relu", "tanh"])])` |
| turn a candidate into a network | `new Study(space, (candidate, network) => network.Dense(candidate.Whole("units"))…)` |
| say how many trials and deals | `Trials = 12, Deals = 3` |
| train several deals at once | `Parallelism = 4` |
| draw candidates from a seed | `Sampler = new RandomSampler(11)` |
| try where the trials so far point | `Sampler = new ForestSampler(11) { Startup = 10 }` |
| draw a setting only under another's choice | `new NumberRange("momentum", 0, 0.99) { OnlyWhen = new Chosen("optimizer", "sgd") }` |
| keep the test rows still across deals | `.SplitAtRandom(0.70, 0.15, seed: 100 + deal, testSeed: 7)` |
| judge on deals of two kinds, each weighed | `Kinds = [new DealKind("random", 5, 0.5), new DealKind("time", 1, 0.5)]` · `kinds.KindOf(deal)` |
| run it | `study.Run(deal => Pdd.Create()…Build())` |
| prepare the pipeline for every candidate | `study.Run((candidate, deal) => Pdd.Create()…Build())` |
| let a candidate read a column of its own | `schema.Id("passenger", ColumnKind.Integer)` |
| take the winner | `found.Best.Declared` · `found.Winner` |
| stop a trial that is not going anywhere | `Pruner = new MedianPruner(startup: 5, warmUp: 1).Prunes` |
| keep only the best third at 1, 3, 9 … epochs | `Pruner = new SuccessiveHalvingPruner(minResource: 1, reduction: 3, rate: 0).Prunes` |
| halve at several paces at once | `Pruner = new HyperbandPruner(minResource: 1, maxResource: 27, reduction: 3).Prunes` |
| stop a trial between deals, by the number it is judged by | `DealStopper = judged => judged.Scores[^1] > …` |
| go on from an earlier study | `study.Run(pipelineFor, earlier)` |
| watch it, and stop it | `OnTrial = …` · `study.Run(pipelineFor, token)` |
| answer with the best few together | `prepared.TrainEnsemble(found.Top(3))` |
| answer with whole models, each behind a pipeline of its own | `TrainedEnsemble.Of([plain, logged])` · `study.TrainEnsemble(candidates, candidate => rows, answer)` |
| answer with one network trained on every fold | `TrainedEnsemble.AcrossFolds(fold => pipeline, 5, step)` · `study.TrainEnsemble(candidate, folds, answer)` |
| stop the members together | `new EnsembleOptions { StoppedTogether = true }` |
| average chances, or count votes | `Blend.Average` · `Blend.Vote` |
| try candidates trained by a function of your own | `new Study<TModel>(space, deal => new Trained<TModel>(score, model))` |
| give each of your own candidates a pipeline of its own | `modelStudy.Run((candidate, deal) => Pdd.Create()…Build())` |
| answer with several of your own models together | `study.TrainEnsemble(rows, candidates, (model, features) => …)` |
| compare two pipelines | `new Comparison(network => …) { Deals = 10 }.Run(first, second)` |

The rest of this page explains each one.

## A study

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Pipelines;

var space = new SearchSpace(
[
    new LogRange("rate", 1e-3, 1e-1),             // spread across the decades, as a learning rate is
    new WholeRange("units", 4, 32),
    new Choices("activation", ["relu", "tanh"]),
]);

var study = new Study(space, (candidate, network) =>
{
    var layered = network.Dense(candidate.Whole("units"));
    layered = candidate.Choice("activation") == "relu" ? layered.Relu() : layered.Tanh();

    return layered.Dense(1).Adam(candidate.Number("rate")).BinaryCrossEntropy().Run(seed: 20260929, epochs: 10);
})
{
    Trials = 12,
    Deals = 3,
    Sampler = new RandomSampler(11),
};

var found = study.Run(deal => Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp", "parch").Category("sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitAtRandom(0.70, 0.15, seed: 100 + deal, testSeed: 7)       // another deal of train and validation, the same test rows
    .Target("survived")
    .FillMissing("age", With.Median)
    .EncodeCategories()
    .Normalise("age", Scale.MidRange)
    .Normalise("fare", Scale.MidRange)
    .Normalise("sibsp", Scale.MidRange)
    .Normalise("parch", Scale.MidRange)
    .Report(report => report.Measure(Metric.Accuracy).On(Part.Validation, Part.Test).As(Shown.Numbers))
    .Build());

foreach (var trial in found.Trials)
{
    Console.WriteLine($"{trial.Number,2}  {trial.Score:0.000} ± {trial.Spread:0.000}  rate {trial.Candidate.Number("rate"):0.0000}, {trial.Candidate.Whole("units")} units");
}

var best = found.Best.Declared!;                                   // the winner, as a step a pipeline keeps in its file
var onTest = found.Winner[0].Measures!.Parts.Single(part => part.Part == Part.Test);

Console.WriteLine($"{best.Epochs} epochs, accuracy {onTest.Values[0].Value:0.000} on {onTest.Rows} rows nobody chose by");
```

## The space, and the network a candidate declares

A candidate is a point of a space, and the network it declares is written by you. The space names what may vary:

| Dimension | What it draws |
|---|---|
| `NumberRange` | a number between two bounds |
| `LogRange` | a number that spreads across decades |
| `WholeRange` | a whole number |
| `Choices` | one of a few words |

The lambda turns the values a trial drew into the network, in the same chain `.WithTorch(…)` uses.

### Anything a chain can say can vary

The lambda declares the network in PyTorch's words unless the study's `Words` says Keras's. So what 0.10.0 added is a point of
the space like any other number: a penalty on a layer's weights, a weight decay, whether a layer has a bias, how many batches
go into a step.

<!-- example: study-options -->
```csharp
using DeepSharp.Learners.Networks;

var space = new SearchSpace(
[
    new LogRange("l2", 1e-6, 1e-2),
    new LogRange("decay", 1e-6, 1e-2),
    new WholeRange("every", 1, 8),
    new Choices("bias", ["with", "without"]),
]);

var study = new Study(space, (candidate, network) => network
    .Dense(16, bias: candidate.Choice("bias") == "with").L2(candidate.Number("l2")).Relu()   // a penalty on this layer's weights
    .Dense(1)
    .Sgd(0.05, momentum: 0.9).WeightDecay(candidate.Number("decay"))                       // and a decay on every number
    .BinaryCrossEntropy()
    .StepEvery(candidate.Whole("every"))                                                   // a step from so many batches
    .Run(seed: 20260929, epochs: 10));
```

### A setting drawn only when another is chosen

A dimension's `OnlyWhen` names the choice of another dimension it is drawn under.
`new NumberRange("momentum", 0, 0.99) { OnlyWhen = new Chosen("optimizer", "sgd") }` draws a momentum only for a trial that
drew Sgd. In any other trial the dimension has no setting at all, which the lambda finds among `candidate.Settings`.

A dimension names one declared before it, or the space is refused where it is made.

### What the winner's file keeps

What a trial chose at the meaning of leaving it out is not written into the winner's declaration, so a winner that kept the
defaults is the file it always was.

### The shape is yours

Nothing about the network's shape is fixed by the study: a layer you add when `units` is above sixteen is only code. A network
of your own, written as a step, is a candidate too: give the study a function from a candidate to a `LearnNetworkStep`.

## A pipeline that depends on its candidate

Handed one pipeline for each deal, a study prepares it once for each deal, as it always did. Handed a function of the candidate and
the deal — `study.Run((candidate, deal) => …)` — it prepares the pipeline for every trial, so a way of filling a gap, a scale or a
feature can be searched for like a learning rate:

`.FillMissing("age", candidate.Choice("fill") == "mean" ? With.Mean : With.Median)`

Scores are chosen between only where they were measured alike, so each preparation is held to the rows the first was judged and
measured on: the same validation rows on a deal for every candidate, and the same rows to be measured on throughout. A pipeline that
moves them is refused, naming the trial and the deal.

Where the rows carry an `id`, a row is its id and its answers as they were read, so a candidate may read a column the others do
not, or shape a feature another way, and still hold the same rows: the split deals them by the id. Without an id, a row is the
whole record it was read from, so a column of its own makes it another row, and the refusal says to declare the id. A candidate may also declare several networks, each trained on every deal
behind a pipeline of its own, and a `Judge` of your own gives the one number a deal's networks are chosen by.

### Stopping a trial between deals

A trial's score is the number it is judged by — a `Judge`, a `Score` of your own, or the default validation loss — found
once every deal has finished. `DealStopper` hears that same number after each deal but the last, and may end the trial there:
the deals it already finished keep their real scores, and nothing further trains for a trial that is already behind.

```csharp
using DeepSharp.Learners.Networks;

var study = new Study(new SearchSpace([new LogRange("rate", 1e-3, 1e-1)]), (candidate, network) => network.Dense(8).Relu().Dense(1).Adam(candidate.Number("rate")).BinaryCrossEntropy().Run(seed: 1, epochs: 5))
{
    Trials = 12,
    Deals = 5,
    DealStopper = judged =>
    {
        var finished = judged.Earlier.Where(trial => trial.Finished).Select(trial => trial.Scores[judged.Deal]).Order().ToArray();

        return finished.Length >= 5 && judged.Scores[^1] > finished[finished.Length / 2] * 1.10;   // past 1.10x the median
    },
};
```

`Pruner` hears a single network's own validation loss mid-training instead, and is refused beside a `Judge` for exactly the
reason `DealStopper` is not: a trial stopped by a number it is not judged by is stopped unfairly. `DealStopper` may stand
beside a `Judge`, a `Score`, or a `Pruner` alike.

## Validation chooses; the test rows are for the winner alone

Each candidate's score is its validation loss: the mean of the deals when there are several, with how much it moved from one
deal to the next.

- The study never trains on the validation rows.
- It never reads a trial's test rows: a trial keeps no network.
- Only the winner's networks — `found.Winner`, one for each deal — are kept, with the report's measures of the test rows.

A study that chose by the test rows, even once, would have measured a number it had picked the best of, and a best of twelve
is flattered.

## Deals: another division, the same test rows

A deal is another division of the rows into training and validation, and the test rows must not move.

One division cannot separate a better network from a luckier split: the same network scores a few percent differently on two
divisions of the same rows. So the study can prepare the pipeline again, dealt another way, for each deal, and judge a
candidate by the mean over them.

But a split at random deals every part from one seed, so a second seed would also deal another test part, and a candidate
would be chosen on rows another deal learned from. `SplitAtRandom(train, validation, seed, testSeed)` fixes the test rows with
`testSeed` and lets `seed` deal the rest. With more than one deal, a study whose deals do not share one test part is refused,
saying so.

The deals can be the folds of one pipeline instead: `.SplitAtRandom(0.80, new Fold(Deals, deal), seed: 100, testSeed: 7)`
makes deal `i` the pipeline whose validation rows are slice `i` of `Deals`, so every row is validation once, and the test
rows are the same on every fold because the test seed deals them alone. A candidate is judged by the mean of its validation
loss over the folds. See [[Splitting the rows]] and [[Measuring and drawing]].

### Deals of different kinds

Some deals measure on other rows by design: five splits at random share one test part, and a split in time measures on the
last weeks. `Kinds` tells the study so. Each kind has a name, how many deals it is, and a weight in the score; the deals are
laid out kind after kind, and `kinds.KindOf(deal)` tells a pipeline which kind its deal is.

- **Each kind is held to its own test rows.** Within a kind, deals that do not share their test rows are still refused,
  naming the kind.
- **A trial is judged by each kind's mean, weighed:** Σ weight × mean ÷ Σ weight. `trial.KindScores` and `trial.KindSpreads`
  keep each kind's own numbers, and the spread is weighed as the mean is.
- **The promise is made per kind.** A candidate is chosen on no row its own kind measures on. A row one kind measures on may be
  learned from by another kind — the split at random trains on the weeks the split in time measures on — so a kind's test
  number is honest only within that kind.
- **Unless said, there is one kind** of every deal, weighing one, and a trial is judged exactly as before. `Deals` and `Kinds`
  said together must agree, or both are named in the refusal.

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Pipelines;

IReadOnlyList<DealKind> kinds = [new DealKind("random", 5, 0.5), new DealKind("time", 1, 0.5)];

var study = new Study(new SearchSpace([new LogRange("rate", 1e-3, 1e-1)]), (candidate, network) => network
    .Dense(8).Relu().Dense(1).Adam(candidate.Number("rate")).MeanSquaredError().Run(seed: 1, epochs: 10))
{
    Trials = 12,
    Kinds = kinds,
};

var found = study.Run(deal =>
{
    var declared = Pdd.Create()
        .ReadCsv("bikes.csv")
        .Declare(schema => schema.Timestamp("dteday").Number("temp", "hum", "windspeed", "cnt"));
    var split = kinds.KindOf(deal).Kind.Name == "time"
        ? declared.SplitByTime("dteday", 0.70, 0.15)                                    // the one deal in time
        : declared.SplitAtRandom(0.70, 0.15, seed: 100 + deal, testSeed: 7);             // five at random, one test part

    return split
        .Drop("dteday")
        .Target("cnt")
        .Normalise("temp", Scale.MidRange)
        .Normalise("hum", Scale.MidRange)
        .Normalise("windspeed", Scale.MidRange)
        .Normalise("cnt", Scale.MidRange)
        .Build();
});

var best = found.Best;
Console.WriteLine($"{best.Score:0.000}: at random {best.KindScores[0]:0.000}, in time {best.KindScores[1]:0.000}");
```

A deal stopper hears the same number: `judged.Score` weighs the kinds the trial has reached so far. Earlier trials handed back to
a study must have been dealt in its kinds, on as many deals as they hold.

## Several networks, one answer

The best few of a study can answer together. An ensemble of networks trained behind one fit of the pipeline replays and names the
rows once for all of them, each member answers them, and the answers are combined:

```csharp
using DeepSharp.Charts;
using DeepSharp.Learners.Networks;
using DeepSharp.Networks;
using DeepSharp.Pipelines;

var pipeline = Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp", "parch").Category("sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitAtRandom(0.70, 0.15, seed: 100, testSeed: 7)
    .Target("survived")
    .FillMissing("age", With.Median)
    .EncodeCategories()
    .Normalise("age", Scale.MidRange)
    .Normalise("fare", Scale.MidRange)
    .Normalise("sibsp", Scale.MidRange)
    .Normalise("parch", Scale.MidRange)
    .Report(report => report.Measure(Metric.Accuracy, Metric.Brier).On(Part.Validation, Part.Test).As(Shown.Numbers))
    .WithTorch(network => network.Dense(8).Relu().Dense(1).Adam(0.01).BinaryCrossEntropy().Run(seed: 1, epochs: 20))
    .Build();

var step = (LearnNetworkStep)pipeline.Declaration.Learner!;
var prepared = pipeline.RunFor(step.Needs);

// One declaration under three seeds; from a study, prepared.TrainEnsemble(found.Top(3)) takes its best three.
var ensemble = prepared.TrainEnsemble([step, step with { Seed = 2 }, step with { Seed = 3 }], new EnsembleOptions { Blend = Blend.Average });

var answers = ensemble.Predict(new CsvRowSource("titanic.csv")).Answers;
File.WriteAllText("survival.ensemble.json", ensemble.ToJson());
File.WriteAllText("members.svg", ensemble.Measures!.BarsWithMembers());
var read = TrainedEnsemble.FromJson(File.ReadAllText("survival.ensemble.json"), NetworkCatalog.BuiltIn(), StepCatalog.BuiltIn().WithNetworks());
```

- **The answers meet in the answer's own units.** A log is undone by an exponential, and the mean of exponentials is not the
  exponential of the mean, so each member comes back first and the ensemble is combined there. Numbers are averaged.
- **Classes are averaged as chances, or counted.** `Blend.Vote` makes the class most members named the answer, a tie going to
  the higher mean chance; votes of an amount are refused.
- **The report measures the ensemble beside each member** on the very same rows. The test rows report and choose nothing: how
  many members, and which, are chosen on the validation rows.
- **The same declaration under the same seed twice is refused**, naming both: it trains the same network twice.
- **The file is the ensemble's own**: its version, its blend, every network and the one pipeline. A single network's file and
  an ensemble's are each refused by the other's reader, by name. A text holds about 40 million parameters.

### Members with pipelines of their own

A member may be a whole model: a network behind a pipeline of its own, with other steps or other features. Each member is
served the rows through its own pipeline and comes back through its own way back, and only then are the answers combined:

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Pipelines;

// One member learns the count as it is, the other its log, each behind a pipeline of its own; the rows are dealt alike.
TrainedNetwork Member(bool logged)
{
    var read = Pdd.Create()
        .ReadCsv("bikes.csv")
        .Declare(schema => schema.Timestamp("dteday").Number("temp", "hum", "cnt"));

    return (logged ? read.Reshape("cnt", Maths.Log) : read)
        .Calibrate(0.20)
        .SplitAtRandom(0.50, 0.15, seed: 100, testSeed: 7)
        .Drop("dteday")
        .Target("cnt")
        .Normalise("temp", Scale.MidRange)
        .Normalise("hum", Scale.MidRange)
        .WithTorch(network => network.Dense(8).Relu().Dense(1).Adam(0.01).MeanSquaredError().Run(seed: 1, epochs: 20))
        .Build()
        .Train();
}

var ensemble = TrainedEnsemble.Of([Member(logged: false), Member(logged: true)]).WithInterval(0.10);

var answers = ensemble.Predict(new CsvRowSource("bikes.csv")).Answers;  // both back in counts first, then averaged
var second = ensemble.Members[1].Prepared;                               // each member's own; ensemble.Prepared is refused
File.WriteAllText("bikes.ensemble.json", ensemble.ToJson());             // the second version: each member whole
```

- **A row one member's pipeline leaves out is refused**, naming where it was handed in: an ensemble answers a row with every
  member's answer or not at all.
- **The members answer one question** — the same answers, named by the same output — or are refused, naming both.
- **It is measured and calibrated on rows every member set aside alike.** A member that learned from a row another measures
  or calibrates on is refused, naming the row: through the blend, it would be measured on a row it was trained on.
- **Its file is the second version**: each member whole, as a single network's file holds it. An ensemble behind one pipeline
  is still written as the first, so every file written before reads as it did.

### Members across folds

The folds of a pipeline can answer together. One network is trained on every fold, each behind the fold's own fit, and the
networks are kept as one ensemble instead of being thrown away once measured:

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Pipelines;

Pipeline FoldOf(Fold fold) => Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived").Category("sex").Number("fare"))
    .SplitAtRandom(0.80, fold, seed: 100, testSeed: 7)
    .Target("survived")
    .EncodeCategories()
    .Normalise("fare")
    .Report(report => report.Measure(Metric.Accuracy).On(Part.Validation, Part.Test).As(Shown.Numbers))
    .WithTorch(network => network.Dense(8).Relu().Dense(1).Adam(0.01).BinaryCrossEntropy().Run(seed: 1, epochs: 50).StoppingAfter(5, Metric.Accuracy))
    .Build();

var member = (LearnNetworkStep)FoldOf(new Fold(5, 0)).Declaration.Learner!;
var ensemble = TrainedEnsemble.AcrossFolds(FoldOf, 5, member, new EnsembleOptions { StoppedTogether = true, Parallelism = 5 });
```

- **The test rows are the same on every fold**, so the ensemble is measured on them as any ensemble is.
- **The validation rows are measured out of fold**: each row is answered by the one member that held it out, never by one that
  learned it. A report on the training rows is refused by name, since no training row is every member's; so are folds that hold
  a row out another fold did not learn from.
- **Stopped together**, the members are judged every epoch by that out-of-fold number and stop as the first member's stopping
  says. Behind one pipeline, `StoppedTogether` judges members by their combined answer on the validation rows they share. Each
  member still learns from its own rows alone.
- **It costs a training for every fold.** Search with one network, then bag the winner across the folds.
- **Your own models too**: `study.TrainEnsemble(candidate, folds, answer)` trains one candidate on every fold, the member at a
  place trained on the fold at that place.

## A model trained outside DeepSharp

A `Study` candidate ordinarily declares the network it trains, and `Study` trains it. `Study<TModel>` tries candidates a
function of the caller's own trains instead — handed a `TrainingDeal` (the candidate, the rows prepared for the deal,
where to report progress, and when to stop), returning a `Trained<TModel>` (the score the trial is judged by, and the
model it made). The sampler, the deals, a pruner, a deal stopper, `OnTrial` and resuming from earlier trials all work
the same way they do for a `Study` of networks; only what trains, and the model, is the caller's:

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Pipelines;

var pipeline = Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp", "parch").Category("sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitAtRandom(0.70, 0.15, seed: 100, testSeed: 7)
    .Target("survived")
    .FillMissing("age", With.Median)
    .EncodeCategories()
    .Build();

var space = new SearchSpace([new WholeRange("window", 1, 9)]);

var study = new Study<double>(space, deal =>
{
    // A caller's own trainer: the mean of the training rows' answer, a stand-in for a real learner.
    var answer = deal.Rows.Table.NumbersOf(deal.Rows.Declaration.Output!.Answers[0]);
    var trained = answer.Where((value, row) => deal.Rows.Parts[row] == Part.Train).Average(value => value ?? 0);
    var loss = answer.Where((value, row) => deal.Rows.Parts[row] == Part.Validation).Average(value => Math.Abs((value ?? 0) - trained));

    return new Trained<double>(loss, trained);
}) { Trials = 5 };

var found = study.Run(deal => pipeline);
var winner = found.Winner[0];

// Several of the caller's own models, trained behind one fit and blended, the way TrainedEnsemble answers for networks.
var top = found.Trials.Where(trial => trial.Finished).OrderBy(trial => trial.Score).Take(3).Select(trial => trial.Candidate).ToArray();
var ensemble = study.TrainEnsemble(pipeline.RunFor(Needs.Numbers), top, (model, features) => features.Select(_ => new[] { model }).ToArray());
```

- **There is no `Score`, `Judge` or `Objectives` here.** The trainer's own returned score is the one number a trial is
  judged by, since a candidate here never declares more than one model.
- **A pruner hears the trainer's own reported losses**, through `deal.Heard`, the same way it hears a network's epochs.
- **Resuming checks the kind of trial.** A list of trials a `Study` of networks tried, handed to a `Study<TModel>`, is
  refused by name, and so is the reverse.
- **`ModelEnsemble<TModel>` has no file of its own.** Saving the models is the caller's job; each member's pipeline is
  kept as any run's is, by its own file.
- **Each of your candidates may have rows of its own.** `study.TrainEnsemble(candidates, candidate => rows, answer)` hands
  each candidate the run of its own pipeline, and every member is served through it; `ensemble.MembersPrepared` holds them.
- **No feature has to be on one scale.** The pipelines are run for a learner of numbers, every step as declared, so a
  model of yours is never refused for a scale only a network needs; `Needs = Needs.Categories` hands and serves it each
  category as its place instead.

### A pipeline for each of your own candidates

A candidate of yours may choose its pipeline too, as a network's can: handed a function of the candidate and the deal, the
study prepares that candidate's pipeline for every trial and deal, and your trainer is handed the rows it prepared. Every
candidate is held to the validation rows the first trial was chosen on for each deal, and every deal to the same rows to be
measured on, so a pipeline that deals them another way is refused, naming the trial and the deal.

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Pipelines;

var space = new SearchSpace([new Choices("fill", ["median", "mean"])]);

var study = new Study<double>(space, deal =>
{
    // The rows this candidate's own pipeline prepared for the deal, its way of filling a gap among them.
    var mean = deal.Rows.Batch(Part.Train).Labels!.Average();
    var loss = deal.Rows.Batch(Part.Validation).Labels!.Average(label => Math.Abs(label - mean));

    return new Trained<double>(loss, mean);
}) { Trials = 4, Deals = 3 };

var found = study.Run((candidate, deal) => Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp", "parch").Category("sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitAtRandom(0.70, 0.15, seed: 100 + deal, testSeed: 7)
    .Target("survived")
    .FillMissing("age", candidate.Choice("fill") == "mean" ? With.Mean : With.Median)
    .EncodeCategories()
    .Build());

var fill = found.Best.Candidate.Choice("fill");
```

## Stopping a trial that is not going anywhere

`Pruner` is handed the `Progress` of a deal at the end of each epoch: the trial's number, the deal, the losses so far and the
trials before. It stops the trial when it says so.

| Pruner | Stops a trial when |
|---|---|
| `MedianPruner(startup: 5, warmUp: 1)` | its best loss so far is worse than the median of what the finished trials had at the same epoch of the same deal, once five have finished and after its first epoch |
| `SuccessiveHalvingPruner(minResource: 1, reduction: 3, rate: 0)` | at a rung, 1, 3, 9 … epochs, its loss is not among the best third of the losses reported there by every trial before it, the stopped ones too |
| `HyperbandPruner(minResource: 1, maxResource: 27, reduction: 3)` | the halving of its bracket stops it: four brackets, the first halving from epoch 1, the last only at 27 |

- The three are Optuna's rules, and the halving pair is held to Optuna 5.0.0's own decisions by a test. Optuna sends a trial to
  a Hyperband bracket by a hash of the study's name; here the trial's number decides, the first brackets taking the most trials.
- `SuccessiveHalvingPruner.Stops` is the same halving with deals for rungs: as a `DealStopper` it hears the score so far.
- A pruned trial says `Pruned`, keeps what it heard in `Heard`, and is never the best.
- A pruner is refused beside a `Score` of your own, since it would stop trials by a number they are not judged by.
- A study with a pruner tries its trials one after another, since each reads the trials before it.

## Going on from the trials run before

`Run(pipelineFor, earlier)` takes the trials of a study that stopped and runs the rest. Their numbering, their candidates and
the space they were drawn from are held to this one's, and refused by name otherwise.

The best of them is trained again on every deal, and refused by name if its scores are not the ones it was handed. So the
winner a resumed study gives back is a network it trained itself.

## Watching a study, and stopping it

A study that takes hours can be watched and stopped.

- `OnTrial` is handed every trial as it ends, in order, with how it was judged, on the study's own thread however many
  deals train at once. Hearing the trials changes no number.
- `Run(pipelineFor, token)` stops before the next trial, and a trial before its next batch, by throwing an
  `OperationCanceledException` that carries the token. Nothing is returned, because a study cut short has not found what it
  set out to find.

## The same study run again is the same numbers

Every number a trial draws is worked out from the sampler's seed and the trial's place. So trial five is the same candidate
whether the study has ten trials or a hundred, and a dimension added to the space leaves the values of the others where they
were. Trials share nothing they change.

`Parallelism = 4` trains four deals at once, each on a thread of its own, and changes no number either: the deals are taken
back in the order they are tried, whichever ends first, so the trials, the best and the first refusal are those of one deal at
a time. Where nothing reads the trials before one — no pruner, no deal stopper, and a sampler that reads no finished trial,
as random search does — the next trials train beside it; otherwise a trial's own deals do. A trial's score, its judge, its
pruner and a function of your own that trains a model are then called on the deal's thread, several at once, so keep them to
what they are handed. `OnTrial` and the deal stopper are called on the study's own thread, in order.

## Random search, a forest that learns where to look, or a sampler of your own

A study asks an `ISampler` for the candidate of each trial and hands it the trials that finished before. Random search,
`RandomSampler`, reads none of them: every candidate comes from the seed and the trial's place, so its trials train side by
side. It is the baseline a cleverer search has to beat.

`ForestSampler` is that cleverer search: SMAC's. After its first trials (`Startup`, ten unless said), which are random
search's own, it grows ten regression trees on the trials so far and tries the candidate they expect to improve most on the best
score — of a thousand drawn at random and a hundred near each of the five best. A whole number, a word and a setting drawn only
under another's choice are each one cut of a tree.

| | |
|---|---|
| the same seed and the same finished trials | the same candidate, to the bit; a study gone on from its earlier trials is the one that never stopped |
| trials side by side | never: it reads the trials before each one |
| a trial that was pruned or went to no number | counted as the worst score that finished |
| a study judged by `Objectives` | refused by name: it learns from one number a trial |
| what it buys | on a bowl of three numbers, its best after 40 trials averaged half of random search's over twenty seeds; after 15 it was no better |

With few trials it has little to learn from, so give it a few dozen. A sampler of your own plugs in the same way, from any
assembly. It is handed no setting for a dimension not drawn under the choices drawn, and is taken to read the trials before
it, so its trials are tried one after another; one that reads none says so, `ReadsFinishedTrials => false`. A candidate it
hands back is held to its space by value as well as by name: a learning rate of 99 for a range that stops at a tenth is refused
before a network learns from it.

The study chooses by finished networks alone; a pruned trial is never chosen.

## Comparing a second pipeline with the first, in pairs

Whether a change helped is the same question as which network is best, one level up, and it has the same trap: a difference
measured on one division is as large as the noise of the division. A `Comparison` trains one network behind two pipelines on
each of many deals and reports, deal by deal, how far the second sits from the first.

```csharp
using DeepSharp.Learners.Networks;
using DeepSharp.Pipelines;

Pipeline Passengers(int deal, bool stratified)
{
    var declared = Pdd.Create()
        .ReadCsv("titanic.csv")
        .Declare(schema => schema.Integer("survived", "sibsp", "parch").Category("sex").Optional("age", ColumnKind.Number).Number("fare"));

    var split = stratified
        ? declared.SplitStratified("survived", 0.70, 0.15, seed: 100 + deal)
        : declared.SplitAtRandom(0.70, 0.15, seed: 100 + deal);

    return split
        .Target("survived")
        .FillMissing("age", With.Median)
        .EncodeCategories()
        .Normalise("age", Scale.MidRange)
        .Normalise("fare", Scale.MidRange)
        .Normalise("sibsp", Scale.MidRange)
        .Normalise("parch", Scale.MidRange)
        .Build();
}

var comparison = new Comparison(network => network.Dense(8).Relu().Dense(1).Adam(0.01).BinaryCrossEntropy().Run(seed: 1, epochs: 10))
{
    Deals = 10,
};

var effect = comparison.Run(deal => Passengers(deal, stratified: false), deal => Passengers(deal, stratified: true));

Console.WriteLine($"{effect.Mean:0.0000} ± {effect.Spread:0.0000} over {effect.Deals} deals (standard error {effect.StandardError:0.0000})");
```

On the passenger list the tutorial reads, that prints a mean of −0.0069 with a spread of 0.0378 over ten deals: whether the
share of survivors is kept the same in every part changes nothing a network of this size can show.

### Reading the difference

The difference is the second pipeline's score less the first's, so with a loss for a score a positive mean says the second is
worse. It is read against its own spread:

- a mean of 0.01 with a spread of 0.05 is a deal's worth of luck;
- a mean of 0.01 with a spread of 0.002 is a difference.

The two pipelines may differ in anything — a feature left out, a gap filled another way, a split at random against a split by
time. A change that helps on one split and hurts on another shows as a spread larger than its mean, which is what a feature
that knows the future of the rows it is measured on does.

**Next:** [[Networks]] has the layers, the optimizers and the loop a candidate is made of · [[Splitting the rows]] has the
test seed
