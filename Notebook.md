# Notebook

A pipeline written as a notebook: `DeepSharp.Notebooks.Verso`, an extension for
[Verso](https://www.versonotebooks.com/), the open-source notebook that runs in VS Code and in the browser.
Install it from Verso's Extensions panel. It runs in Verso's VS Code extension and in `verso serve`.

A notebook is usually a script with a memory: change the second cell, run only the fifth, and the fifth now
works on something the page no longer says — which is exactly the leak [[PDD]] exists to remove. This one is
not. Its blocks hold no data. Each block is one step of one declaration, what a block shows is worked out from
the steps above it every time it is asked for, and saving the notebook saves the steps and nothing else.

## Blocks, one per step

Every block holds one step, written as the step's own JSON — exactly what a pipeline file holds for it — and
the blocks, in the order they stand, are the pipeline. A new block starts as the step that reads a CSV file.

A block is edited in either of two ways, and both write the same text:

- **As text.** The editor offers the verbs after `"step"`, the keys the verb takes, the words a key takes, and —
  once the data has been shown — the columns there are. Hovering over a key says what it means, and a fault is
  underlined where it is.
- **Field by field**, in Verso's properties panel. A column is picked from the columns that are really there at
  that block; a list of columns is a switch per column; a schema is a pick per column of the source — its kind,
  or not taken — with a switch for whether it may be absent. A number is typed with a full stop, whatever
  language the machine speaks, because a decimal comma would be read as something else in the file. The test
  share of a split is shown and never typed: it is whatever the others leave. And a verb can be swapped only
  for one that does the same kind of thing, keeping every value the other verb takes.

The rules are the pipeline's own, and a block that breaks one says so at the block: a fill written above the
split is not hidden, it is shown with the rule it breaks. The pipeline is the longest run of blocks from the top
that makes a declaration, and every block below it says which block stops it.

## Running a block, and showing the data

Running a block shows its card: the stage it belongs to — read, columns, order, features, clean, split, learned
from the training rows, evidence, target — and what its step does, or every fault, each at its line. Running a
block does not run the pipeline.

**Show the data here**, on a block's card, does. It runs the pipeline down to that block and shows the rows
there, fifty at a time:

- every row says which part it lands in — the split is found wherever it is declared, so above the split every
  row already knows the part the split below will put it in;
- the cells are coloured per column, from blue at the smallest value to red at the largest, taken from the
  training rows alone. A gap has a colour of its own, and so does a value in validation or test outside the
  training range — precisely the rows where you have to decide what a value beyond the training range should do;
- a count of the rows in each part, and how many there are in all.

Showing the same block again, or another page of it, runs nothing: the notebook keeps the last view it worked
out, under the steps it came from and the bytes of the file it read, and a view is those two and nothing else.
The rows as the file holds them are kept too, keyed by the file's bytes, which took close to half off every show
on files of five and eleven megabytes.

The toolbar has the other two. **Run the pipeline** runs all of it, fitting every step on the training rows, and
shows the last block. **Export the pipeline** saves it as the same file the C# chain writes, named after the
notebook — with what the run learned, while that is the run of the steps the blocks declare now, over the file
as it is now.

## Changing the pipeline from the grid

The grid's header offers, per column, **exclude** and — for a declared column that is not one yet —
**category**. Either changes the declaration, never the data:

- **exclude** takes the column out of the schema when nothing reads it and the rest is dropped anyway;
  otherwise it writes a `drop.columns` block right after the last step that reads it, or adds the column to one
  that stands there already;
- **category** changes the column's kind in the schema.

The notebook writes the block, runs it, and shows the grid again. The same click twice does the same thing
once. A change that would break a rule — marking a column a category while a later step scales it as a
number, say — is not made: the block says which rule, above the data as it was. A grid that the change made
stale is cleared rather than left showing what is no longer so. In a layout that cannot add or remove a block,
such as a dashboard, the change is refused, and the block says to show the notebook in its notebook layout.

## Looking before anything learns

Two blocks are about the data itself, and both are measured on the rows the split trains on:

- an **`evidence.profile`** block gives, per column, the rows, the gaps, the values that are not numbers, the
  distinct values and, for numbers, the smallest, the largest, the mean and the middle. For each thing it finds
  it names the step that answers it — a gap with `fill.missing`, a value that is not a number with `fill.nan`,
  a column that never changes with `drop.columns`, words with an encoder — and it counts the rows that are
  there more than once;
- an **`evidence.correlation`** block draws a heatmap of the columns it names against each other, over the
  training rows that hold a number in every one of them, and says how many rows that is. With the target in it,
  a column that gives the answer away — the Titanic set carries `alive`, which is `survived` in words — lights up
  at once. It is drawn by [MatPlotLibNet](https://github.com/xkqg/MatPlotLibNet).

## C# cells

A C# cell in the same notebook reads what the blocks declare, as text, under `deepsharp.pipeline`, and the
notebook's folder under `deepsharp.folder` — the folder a relative path in the pipeline is read from:

```csharp
#r "nuget: DeepSharp.Pipelines.Indicators"
using DeepSharp.Pipelines;

if (Variables.TryGet<string>("deepsharp.pipeline", out var text))
{
    var folder = Variables.TryGet<string>("deepsharp.folder", out var saved) ? SourceFolder.Of(saved) : SourceFolder.WorkingDirectory;
    var declaration = PipelineDeclaration.FromJson(text, StepCatalog.BuiltIn().WithIndicators());
    var prepared = new Pipeline(declaration, rows: null, folder).Run();
}
```

It is text rather than a pipeline because the notebook's types and a cell's are loaded apart, and are not the
same types even when their names are. Read it with `TryGet`, because it is often not there. "Show the data here"
and the toolbar's run hand it over — after the run, with what the run learned — and it is taken back whenever the
blocks may no longer make what it holds: after Verso's Run All, a change made in a block's form, a block run by
hand with other text, or blocks that make no whole pipeline. That is as far as the notebook can see: an edit
that was never run, or a block deleted or moved, tells it nothing until the blocks are read again.

## Saving

A notebook of blocks is saved as a `.verso` file. Saving one as Jupyter is refused, because a Jupyter file has
no place for a block and would keep the steps as code cells; opening a Jupyter file whose code cells read as
steps is refused too.

Two ways around that are known, and written down rather than trusted: `verso convert` writes Jupyter without
asking any extension, and an extension installed from Verso's Extensions panel is loaded only after a Jupyter
file has been opened, so the refusal on the way in holds only for an extension at the top of Verso's extensions
folder. A test pins the order Verso opens things in, so a Verso that changes it is noticed.

## What it is not

The pipeline itself stays exactly what it is: a program that writes `Pdd.Create()` without any notebook runs
the same file the notebook exports. The notebook is one more way of writing the declaration and looking at it
— see [[Pipeline]] for every verb it can hold.
