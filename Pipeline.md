# The pipeline

This page is the whole shape of the pipeline. **Everything from reading a file through to normalising runs
today**: declaring the columns, reading a real CSV into them, deriving a feature, writing a moment in time
as a place on a circle, dividing the rows three different ways, filling gaps, encoding categories, and six
scales — each of the learning ones fitted on the training rows alone and replayed unchanged everywhere
after, with what it learned written into the file beside the declaration.

What is still design rather than code: the indicators, the declared report, the preview grid and the
step-through. Those sections below say so where they begin.

Why it is built this way at all is [[PDD]]. This page is the vocabulary.

The verbs live in `DeepSharp.Pipelines`, which is its own package: it knows nothing about tensors, and a
service that only prepares data never carries an engine it does not call.

## The whole thing in one look

```csharp
var prepared = Pdd.Create()
    .ReadCsv("btceur-1d.csv")
    .Declare(schema => schema
        .Timestamp("timestamp")
        .Number("open", "high", "low", "close", "volume")
        .Text("exchange")
        .Optional("trades", ColumnKind.Integer))
    .AddFeature("range", "high", Arithmetic.Minus, "low")
    .Cyclical("timestamp", Period.HourOfDay, Form.SplitSign)
    .SplitByTime("timestamp", train: 0.70, validation: 0.15)   // test is the rest
    // ---- nothing above this line is allowed to learn from the data ----
    .FillMissing("trades", With.Mean)
    .Normalise("volume", Scale.Robust)
    .Encode("exchange", As.OneHot, Unseen.Reserve)
    .Build()
    .Run();
```

Everything is reached through a factory and built as a chain, and the chain is not decoration: the stages
are different types, so the steps that learn from the data are **not offered** until you have said how to
split.

The chain is where you meet that rule; it is not where the rule lives. A step that learns from the data
says so in its own type, and the check is made on the finished declaration — so it holds whether the step
came from the chain, from a verb another package added, or out of a file somebody edited by hand. A rule in
a document is advice, and a rule that only one of the three doors enforces is advice with a lock on one of
them.

## Reading the data

One verb per source, and each of them an extension method living in the package that brings the dependency.
Reference the Parquet package and `.ReadParquet` appears; do not, and it is not in the list. Nothing is
carried that was not asked for.

| | |
|---|---|
| `.ReadCsv(path)` | A file, or a string. |
| `.ReadDb(connection, sql)` | Any ADO.NET provider you already use. |
| `.ReadParquet(path)` | Where data of any size tends to live. |
| `.ReadExcel(path)` | How data arrives from people rather than systems. |
| `.ReadJson(path)` | What an API hands back. |
| `.Read(rows)` | The escape hatch: rows plus a declared schema, for a format nobody shipped. |

Reading is a solved problem with a long tail — pandas exposes nineteen readers — and reproducing that tail
is a library in itself. What ships is the short head; everything else is one small class away.

**A live source is fetched, then read.** An endpoint answers differently every time it is called, so a
pipeline that read from one during training would train on different numbers tomorrow while claiming to be
the same pipeline. A fetch pages the endpoint and lands the result as a file, recording what it asked for;
the pipeline reads that file like any other. Two consequences: the window is closed — a `from` and a `to`,
never "the most recent thousand" — and each live source is its own package, because it brings HTTP, retries
and a rate limiter that a service running a trained model has no use for.

## Declaring the columns

`.Declare(...)` names the columns and their types, and marks the ones that are allowed to be absent.
Everything downstream is checked against it, so a typo is an error at the top of the run rather than a
column of nulls discovered at the end.

## Features

`.AddFeature(name, ...)` adds a column derived from the ones you have. Nothing here learns from the data —
it is arithmetic on a row — so features are available before the split.

**Cyclical values** are the common special case. An hour of day is not a number between 0 and 23; 23:00 and
00:00 are neighbours, and a model given the plain number is told they are as far apart as possible.
`.Cyclical("timestamp", Period.HourOfDay)` writes the angle as a sine and a cosine, which puts the wrap
where it belongs.

**The form** is how a signed value is written down, and it is the same choice for any numeric step:

| | | |
|---|---|---|
| `Form.Signed` | one column, -1..1 | the plain value |
| `Form.Unit` | one column, `(x+1)/2` into 0..1 | everything on one range; note that zero is now 0.5 |
| `Form.SplitSign` | two columns, each 0..1 | `pos = max(x,0)`, `neg = max(-x,0)` |

`Signed` and `Unit` are the same feature up to a shift, so a layer with a bias can absorb the difference —
you choose between them for uniformity, not for the model. `SplitSign` is the one that actually adds
something: two halves get their own weights, so a rise and a fall can be answered differently instead of
being forced into mirror images. It costs a column, and the pair is exactly reversible: `x = pos - neg`.

## Indicators — design, not yet built

An indicator is a feature with a memory: a moving average, a relative strength index, an average true range.
It is ordinary arithmetic over the rows that came before, so it learns nothing from the data as a whole and
belongs with the features, above the split.

Two things about them are not optional:

- **The window only looks backwards.** A centred average, or anything that reaches forward to smooth, is a
  leak wearing a mathematical costume: the row would carry information that did not exist yet at the moment
  it is supposed to describe.
- **The warm-up is a gap with a known cause.** A fourteen-period indicator has no value for the first
  thirteen rows. Those rows are marked as missing rather than filled with a zero that reads like a real
  measurement, and what happens to them — dropped, or filled deliberately — is a step you write down.

Indicators arrive as their own package, because a project that is not looking at market data has no use for
the list, and because the list is long and keeps growing.

## The split

`.SplitByTime(...)` is the line in the chain. Above it nothing may learn from the data; below it the
operations that do become available.

Which split to use is not the library's decision: random for independent rows, by time when you predict
forward, stratified when a class is rare, by group when several rows belong to one entity, explicit when
your data already carries the answer. Each is offered at the same point and none is the default, because a
default there is a guess about somebody else's data.

A row does not belong to a *split*, it belongs to a **part**: you split the rows, and `Part.Train`,
`Part.Validation`, `Part.Test` and `Part.Predict` are what they land in. That is the word `Batch`,
`CountIn` and `PreparedData.Parts` speak in.

### The number you do not write

You say what training takes and what validation takes. **The share you are measured on is whatever is
left** — it is not a parameter, so nothing can add up to more than there is.

```csharp
.SplitByTime("timestamp", train: 80, validation: 10)   // test: 10
.SplitByTime("timestamp", train: 0.80, validation: 0.10)   // the same thing
.SplitAtRandom(0.80)                                   // two ways: 0.80 and 0.20, no validation
```

Percentages and fractions say the same thing; mixing them in one call is refused rather than read as
eight-tenths of a percent. Three numbers that have to add to one is a rule that breaks quietly — `0.70,
0.15, 0.10` leaves a twentieth of the rows in no split at all, the run works, and every number afterwards
is over less data than you think — which is why the third number is gone.

### A part that takes no part

`Predict(10)` holds a further tenth out of everything. Nothing is fitted on it and nothing is measured on
it, so running a trained network over those rows is the closest thing to running it tomorrow; with a split
in time they are the newest days in the file.

```csharp
var prices = Pdd.Create()
    .ReadCsv("aapl.csv")
    .Declare(schema => schema.Timestamp("Date").Number("Close"))
    .Predict(10)                                   // held out of everything
    .SplitByTime("Date", train: 65, validation: 15)    // test: 10 — the four make a whole
    .Normalise("Close", Scale.Robust)
    .Build()
    .Run();

var later = prices.Batch(Part.Predict);            // handed over like any other part
```

It is written once, before the split, and the split is what sets it aside — so a pipeline that holds rows
back and then never divides anything is refused where it is built, rather than quietly handing you every
row as training.

## Gaps

Two things that are usually thrown onto one heap, kept apart here. A value is **missing** when it was never
there — an empty field, a NULL — and that is data. A value is **not a number** when arithmetic produced no
number, which is almost always a fault further upstream.

```csharp
.FillMissing("trades", With.Mean)       // With.Median, With.Zero, With.Constant(0),
.FillMissing("volume", With.Previous)   // With.Previous, With.DropRow, With.Refuse
.FillNaN("range", With.Refuse)          // the default: a NaN stops the run
```

The strategy is a named value rather than a flag, because `Fill("trades", true, false)` tells the next
reader nothing. Whatever fills the gap is a **learned** value, fitted on the training rows alone.

And a `trades_was_missing` column is written alongside, always. Filling destroys the difference between
"absent" and "the value happened to be that", and it destroys it permanently; if you do not want the column
you drop it, which is a verb you already have.

## Categories

`.Encode(column, As.OneHot)` learns which categories exist — from the training rows, like everything else
below the line. Because an unfamiliar category will turn up in production sooner or later, what happens then
is part of the declaration: `Unseen.Reserve` keeps a slot for it, `Unseen.Refuse` says plainly that the
model is outside what it was trained on.

## Normalising

Each kind learns something different, which is why the kind is declared and what it learned is stored
separately.

| | what it does | what it learns |
|---|---|---|
| `Scale.Standard` | `(x - mean) / spread` | mean and spread |
| `Scale.MinMax` | into 0..1 | the smallest and largest value |
| `Scale.MaxAbs` | divide by the largest magnitude | that magnitude |
| `Scale.Robust` | median and the middle half of the data | median and quartiles |
| `Scale.Quantile` | rank, then spread evenly | the shape of the distribution |
| `Scale.Power` | reshape towards a bell curve | one parameter per column |

Two of these come with a warning worth repeating: **standard and min-max are both pulled around by a single
extreme value**, so one spike can squeeze everything else into a sliver of the range. On prices and volumes
that is the normal case rather than the exception, which is what `Robust` and `Quantile` are for — and a
logarithm first is often the honest answer for anything where the ratio matters more than the difference.

Two choices you make here rather than discover later:

- **What happens outside the learned range** when the model is running. Clipping hides drift, letting it
  through puts values outside the range the model was trained on, refusing says out loud that the data has
  moved. Min-max on a price meets this the first time there is a new high.
- **The target.** If you normalise what you are predicting, the way back is part of the saved pipeline —
  otherwise every error you report is in normalised units and every model looks excellent.

`.NormaliseRow(...)` exists too and is a different animal: it works across a row rather than down a column
and learns nothing at all, which is what you want when the direction of a row matters and its size does not.

## What the run must prove — design, not yet built

```csharp
.Report(r => r.Measure(Metric.Rmse, Metric.Mae, Metric.R2)
              .On(Part.Train, Part.Validation, Part.Test)
              .As(Show.Grid | Show.Chart))
```

Naming the measures before the numbers exist is the point: every run then produces the same evidence, two
runs are comparable without anybody remembering what was shown last time, and the report cannot quietly
shrink to whatever happened to look good. The same measure on the three splits side by side is the clearest
thing a run can tell you — a low error on training beside a high one on test is overfitting, seen rather
than deduced.

## Looking at it — design, not yet built

Nothing here is required, and all of it exists because a pipeline you cannot see is a pipeline you have to
take on trust.

`.Preview(...)` shows the data as a grid, coloured from blue to red between the smallest and largest value —
**per column**, because a volume in the millions beside a price in the thousands would otherwise paint one
column entirely red and the other entirely blue and tell you nothing. Columns that genuinely share a scale
can be told to share one. A missing cell is grey rather than a colour on the ramp, so a gap never looks like
a low value.

`.Walk()` steps through the pipeline one declared step at a time, and shows the **difference** each step
made rather than the data again: which columns appeared, which cells were filled, how many rows landed in
each split, what each step learned. It is also where the rule this library is built on becomes something you
watch instead of something you are told — you can see that the fill value came from the training rows.

Both work on a sample, and on the same sample every time, so stepping through tells the same story twice.

## Choosing what learns

Everything up to here is the same whatever is going to learn from the result, so this is where the pipeline
stops: prepared splits, and the declaration of what the run has to prove. What learns from them is your
choice — a network built here, a trainer from an established .NET machine-learning library, or one you
wrote yourself — and they all plug in at the same point.

That is what makes a comparison mean anything. Two learners measured on the same prepared data with the
same declared measures can be put beside each other; two learners each fed by their own preparation cannot,
which is how most model comparisons quietly stop being comparisons. For a table of numbers a
gradient-boosted tree regularly beats a small network, so this is a real fork rather than a courtesy.

The same data is not the same *representation* for everyone, though: a network wants everything numeric,
expanded and on one scale, while a tree does not care about scale and is hurt by a wide one-hot column. So
a learner says what it needs, and the steps it does not need are skipped **by declaration and written down
as skipped** — never dropped quietly, because the artefact has to keep saying what each run actually saw.

## The pipeline as a file

A built pipeline is saved as one file with two blocks, because they have two different authors:

```json
{ "declaration": [
    { "step": "read.csv", "path": "btceur-1d.csv" },
    { "step": "split.byTime", "column": "timestamp",
      "train": 0.70, "validation": 0.15, "test": 0.15, "predict": 0 },
    { "step": "fill.missing", "column": "trades", "with": "mean" } ],
  "fitted": { "fill.missing.trades.mean": 8123.4, "split.byTime.trainUntil": "..." } }
```

The **declaration** is what you wrote. The **fitted** part is what the fit learned. Keeping them apart is
what lets you re-fit the same declaration on fresh data, compare two runs by their declarations alone, and
run a trained model in a service that never knew the builder existed.

The format is a front end rather than the pipeline itself: JSON for machines, YAML for people — the same
tree without the punctuation, and with room for a comment saying why a column is filled the way it is. A
form or a spreadsheet later costs a parser, not a redesign.

```yaml
read:  { csv: btceur-1d.csv }
split:
  byTime: { train: 0.70, validation: 0.15 }   # test is the rest
fillMissing:
  trades: mean          # learned on the training rows, nowhere else
```

**A starter template and the validator come out of the same description the chain is built from**, so a file
cannot be valid in a way the code is not. Checking happens in two halves: the shape of it — does this step
exist, are its parameters right, do the shares fit inside a whole — needs no data, and the binding to your
data — does that column exist, is it a number — needs the source open. Both finish before anything runs, and
both report everything at once, with the place in the file:

```
btceur.pdd.yaml(7,3): column 'trades' is not in btceur-1d.csv - there is a 'numberOfTrades'
btceur.pdd.yaml(4,10): 0.7 and 0.45 ask for 1.15 of 1, and a split cannot use more rows than there are
btceur.pdd.yaml(2,8): step 'parquet' exists, but the package DeepSharp.Pipelines.Parquet is not referenced
```

That last line is deliberately not the same message as the first kind: "I do not know this step" and "I know
it, but it is not installed" are two different problems for the person reading.

A step that is not one of the built-in verbs is registered under a name, and a file naming a step nobody
registered **refuses to load** rather than skipping it quietly. The file also records which version of the
declaration it was written against, so a pipeline from a year ago either loads or says exactly which step
changed underneath it.
