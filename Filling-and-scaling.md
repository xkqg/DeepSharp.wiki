# Step 7 — Filling and scaling

## In short

Everything in this step learns a number from the training rows, replays it unchanged on validation, on test and on every
row served a year later, and writes it into the file so it can be replayed at all. That is why it stands below the split. The
one rule to remember: what is learned here is learned from the training rows alone, and a scaling whose bounds you already
know is not learned and stands above the split instead.

| You want to… | Write |
|---|---|
| fill gaps with the training rows' median | `.FillMissing(fill => fill.Median("age"))` |
| fill them another way | `Mean`, `Zero`, `Constant(value, …)`, `Previous` or `Refuse` on the same line |
| turn every declared category column into numbers | `.EncodeCategories()` |
| scale columns to between minus one and one | `.Normalise("age", "fare")` |
| choose the kind of scaling per group of columns | `.Normalise(scale => scale.Columns("age", "fare").MaxAbs("sibsp"))` |
| land the features between nothing and one instead | `.DefaultFeatures(Form.Unit)` above the split |
| scale by bounds you know rather than learn | `.ScaleGiven("fare", 0, 512)` above the split |
| write a number as the bins it fills | `.PiecewiseLinear("age", bins: 8)` |
| give every row its key's history | `.History(key: "flock", value: "weight", shrink: 5, "date", "round")` |
| read only its last few places | `.History("flock", "weight", new HistoryReach(0, 3), "date", "round")` |
| read a key's rows already answered since the fit, validation and test included | `.KnownHistory("flock", "weight", new HistoryReach(3, 0), "date")` |
| read only the rows near in age, weighed by how far | `new HistoryReach(0, 0) { Near = new HistoryNear("age", 2) { Curve = [1, 0.5] } }` |
| read their median, spread, quantiles or count | `Summaries = [HistorySummary.Median, HistorySummary.Count]`, and `Shares = [0.1, 0.9]` for quantiles |
| read a value held as a histogram | `Bins = new HistoryBins(["w1", "w2", "w3"], [1.5, 2.5, 3.5])` |

The rest of this page explains each one.

## What the step looks like

This is the half of the course that a hand-written script almost always gets wrong.

```csharp
using DeepSharp.Pipelines;

var prepared = Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp").Category("pclass", "sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitStratified("survived", train: 0.70, validation: 0.15)
    // ---- nothing above this line learns from the rows ----
    .Target("survived")                              // the answer, named below the line and before what learns
    .FillMissing(fill => fill.Median("age"))         // Mean, Median, Zero, Constant, Previous, Refuse
    .EncodeCategories()                              // every category column the schema named
    .Normalise(scale => scale                        // a kind a group of columns
        .Columns("age", "fare")                      // the default: between minus one and one
        .MaxAbs("sibsp"))
    .Build()
    .Run();

Console.WriteLine(prepared.Fitted[4].Number("value"));   // the median the training rows gave
```

## One line, many columns, one kind each

Every per-column verb takes a line of its own — here below the split `.FillMissing`, `.FillNaN`, `.ClipOutliers` and
`.Normalise`, and above it `.Reshape`, `.Cyclical` and `.TimeParts`.

What reaches the declaration is one step a column either way, so the file reads the same as if you had written the verb
once per column.

## Where features land is said once

A scaling that names no kind puts them between minus one and one, which is where a network takes its features.

`.DefaultFeatures(Form.Unit)` says *nothing to one* instead, once, above the split, and a column that names its own kind
keeps it.

## What `Refuse` is for

Several of these verbs offer a refusal as a strategy, and `.FillNaN` refuses by default.

A not-a-number is somebody's broken division, and carrying it into a model as though it were a measurement is the one thing
a pipeline should never do quietly.

## A scaling whose bounds you give stands above the split

Everything else on this page reads its numbers from the training rows, which is why it is here.
`.ScaleGiven("fare", 0, 512)` is told them instead — a fare runs from nothing to the most anybody paid, an hour from nought
to twenty-three — and that is knowledge about the column rather than about the rows.

So it:

- stands where the features are worked out, and a feature after it is already on the scale a model takes;
- writes nothing into the fitted half;
- has an exact way back without anything written down.

One line does many columns: `.ScaleGiven(scale => scale.Between("fare", 0, 512).Between("age", 0, 100))`.

## A learner that does without some of this still gets it declared

A tree takes numbers of any size, so a run made for one leaves the scalings out — and writes down which it left out, in
the file, so what that learner was fed is never a guess.

Declare them anyway: the same declaration then trains a network too, and the two are measured on the same rows.

What is never left out is the way back, since an answer has to come back in its own units whoever predicted it.

## A number can be written down as the bins it fills

`.PiecewiseLinear("age", bins: 8)` learns the edges of eight bins from the quantiles of the training rows — edges that
fall together counted once — and writes the column as one column per bin:

- one where the value lies beyond the bin;
- nought before it;
- the share of the bin in between.

It is Gorishniy et al.'s piecewise linear encoding, which lets a network see a number's shape the way a tree sees its
splits.

- A value beyond the training rows' ends is let through by default, or held at them, or refused, as `outOfRange` says.
- A column that holds one value on its training rows has no edges, and is refused.

## A key's history is a feature that learns

`.History(key: "flock", value: "weight", shrink: 5, "date", "round")` writes beside every row the mean of `weight` over
the training rows of the same flock that come strictly before it. "Before" is on the order the date gives and, where a
date is shared, the round. The mean is pulled towards the mean of every training row by five rows' weight.

- A flock the training rows never held gets that overall mean.
- The step keeps the training rows themselves, so a row of validation, of test, or one served on its own later is answered
  from them alone. A single new flock gets the history its key had, where a window over the rows handed in with it would
  have none.
- `shrink` has no default, since how far a key with few rows is trusted is yours to say.
- A row with a gap in an ordering column is refused, naming it.

## A key's history can read the rows near a row, and more than their mean

Both histories take the same keys for how they read. `Near = new HistoryNear("age", 2)` reads only the earlier rows of a
key whose age lies within two of the row's own — days, for a column of moments. A curve weighs them by how far:
`Curve = [1, 0.5]` counts a row of the same age one and one two apart a half, read off in a straight line between.

- `Summaries` says what is read, a column each: `Mean` (the default, pulled towards the training rows' mean by `shrink`),
  `Median`, `Iqr`, `Quantiles` at the `Shares` said, and `Count`. A mean alone writes the column it always wrote; the others
  are named `weight_history_flock.median`, `.iqr`, `.count`, and `.q90` for the share 0.9.
- `shrink` pulls a mean and nothing else, so beside any other summary it is nothing, and one said is refused.
- `Least = 3` reads a gap where fewer than three rows were read, but for their count.
- A value held as a histogram — the share of a flock in each weight class, a column a class — is read inside the step:
  `Bins = new HistoryBins(["w1", "w2", "w3"], [1.5, 2.5, 3.5])`, the value's column first and a centre for each. The mean
  is that of the rows' own means; the median, the spread and the quantiles are those of their histograms laid on one another.
- A median, a spread and a quantile are read off the way every quantile here is, and with weights by laying the weights end
  to end. A row costs one walk over the rows of its key, and no sort.

## A key's history can read what a row has answered since

`.KnownHistory("flock", "weight", new HistoryReach(3, 0), "date")` keeps the same training floor `.History` already
gives — the training rows of a key, by order, fitted once and replayed unchanged — and a row that is not a training row
reads, beside that floor, every earlier row of the same key in the table it is applied to, whatever part it is in, once
its value has arrived. Validation and test rows are read too, the way a row's outcome is genuinely known by the time the
next one of its kind is predicted: a validation row reads an earlier test row's outcome as well.

- A training row reads the floor alone, under any split, so nothing a model is chosen or measured on reaches what it
  learns from.
- It stands below any split — at random, stratified, in time, in blocks of time, or one of your own — and asks for no
  order of the rows, since it orders by its own columns.
- A training row is known again by what it says in the step's own columns, so it is never read twice, and a pipeline
  replayed over its own rows writes the column it wrote.
- It assumes an earlier row's outcome is known by the time a later row of its key is asked for; where an outcome arrives
  later than that, the column reads it sooner than a row in production could.
- Its value may not be a column an output already made from rows ahead, such as `target.ahead`: that value belongs to a
  row later than the one it stands on, and reading it back in would carry it through every earlier row that held it.

## The sharp edge, once more

A column settled above the split has no gap left to fill, so a fill of it here is refused at the line — see
[[Settling the gaps]].

**Next:** [[Measuring and drawing]] · Every strategy, every scale, every encoder: [[Pipeline]]
