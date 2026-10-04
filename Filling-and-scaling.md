# Step 6 — Filling and scaling

Everything in this step learns a number from the training rows, replays it unchanged on validation, on test and on every
row served a year later, and writes it into the file so it can be replayed at all. That is why it stands below the split,
and it is the half of the course that a hand-written script almost always gets wrong.

```csharp
using DeepSharp.Pipelines;

var prepared = Pdd.Create()
    .ReadCsv("titanic.csv")
    .Declare(schema => schema.Integer("survived", "sibsp").Category("pclass", "sex").Optional("age", ColumnKind.Number).Number("fare"))
    .SplitStratified("survived", train: 0.70, validation: 0.15)
    // ---- nothing above this line learns from the rows ----
    .FillMissing(fill => fill.Median("age"))         // Mean, Median, Zero, Constant, Previous, Refuse
    .EncodeCategories()                              // every category column the schema named
    .Normalise(scale => scale                        // a kind a group of columns
        .Columns("age", "fare")                      // the default: between minus one and one
        .MaxAbs("sibsp"))
    .Target("survived")
    .Build()
    .Run();

Console.WriteLine(prepared.Fitted[4].Number("value"));   // the median the training rows gave
```

**One line, many columns, one kind each.** Every per-column verb here takes a line of its own —
`.FillMissing`, `.Normalise`, `.Reshape`, `.ClipOutliers`, `.FillNaN`, `.Cyclical`, `.TimeParts` — and what reaches the
declaration is one step a column either way, so the file reads the same as if you had written the verb once per column.

**Where features land is said once.** A scaling that names no kind puts them between minus one and one, which is where a
network takes its features. `.DefaultFeatures(Form.Unit)` says *nothing to one* instead, once, above the split, and a
column that names its own kind keeps it.

**What `Refuse` is for.** Several of these verbs offer a refusal as a strategy, and `.FillNaN` refuses by default. A
not-a-number is somebody's broken division, and carrying it into a model as though it were a measurement is the one thing
a pipeline should never do quietly.

**The sharp edge, once more.** A column settled above the split has no gap left to fill, so a fill of it here is refused
at the line — see [[Settling the gaps]].

**Next:** [[Naming the answer]] · Every strategy, every scale, every encoder: [[Pipeline]]
