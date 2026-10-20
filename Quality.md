# Quality

## In short

This page lists what has to be true before anything is allowed into this library. Each of these is checked by a
machine — a rule nobody can fail is not a rule, it is a preference. The one rule to remember: every change starts with
a test that fails, and the build fails on a warning, on a class below 90% coverage, or on a number that differs from
the library people already trust for it.

| You want to… | Run |
|---|---|
| build, failing on any warning | `dotnet build DeepSharp.slnx -c Release` |
| run the library's tests | `dotnet run --project Tst/DeepSharp/DeepSharp.Tests.csproj -c Release -f net10.0` |
| run one test class | add `-- -class <full name>` to the line above |
| run every suite and check 90/90 per class | `./tools/coverage/run.ps1 -Check` |
| make every package, as the release does | `dotnet pack DeepSharp.slnx -c Release -o nupkgs` |
| start `deepsharp-serve` from its package | `bash tools/serve/check.sh nupkgs` |
| start the notebook as Verso installs it | `bash tools/verso/check.sh nupkgs` |
| start an application on the libtorch engine's package | `bash tools/torch/check.sh nupkgs` |
| start an application on the ML.NET learner's packages | `bash tools/ml/check.sh nupkgs` |
| land from a stand-in venue and read the landing back | `bash tools/live/check.sh nupkgs` |

The rest of this page explains each check and the reason for it.

## The test comes first

Every change starts with a test that fails. You write it, run it, watch it fail for the reason you expect,
and only then write the code that makes it pass.

The order matters. A test written afterwards shows that the code does what it does. A test written first
shows that the code does what was asked.

A bug starts the same way: a test that reproduces it. If you cannot reproduce it in a test, you do not yet
know what the bug is.

## No warnings, ever

The build treats every warning as an error. There is no warning list to read afterwards and nothing to
forget to look at — a warning stops the build, because a warning is a failure that has not happened yet.

That includes documentation. Every public part of the library carries a comment explaining it, because the
things you can call are the product. Tests are the exception: a test's name already says what it checks, and
repeating it in a comment adds nothing.

## Coverage is a check, not a number

At least 90% of the lines and 90% of the branches have to be reached by the tests — **for every class**, not
only for the library as a whole. Below either figure the build fails and says which classes are short.

Measuring only the total is how an untested class hides: a hundred well-covered ones carry it over the line,
and nobody notices until the day it is edited.

```
./tools/coverage/run.ps1 -Check
```

### The seven suites

The check runs every suite it finds, and there are seven:

- **the library's**;
- **the libtorch engine's**, which carries libtorch, as the library's never does;
- **the ML.NET learner's**, which carries ML.NET and the native side it comes with;
- **the ONNX writer's**, which answers every graph the writer can write through ONNX Runtime and so carries that runtime's native side;
- **the notebook's, the host's and the server's**, which run on Verso's own engine, which needs another version of the
  C# compiler than the rest.

It judges each class on everything that reached it, pooling the suites' reports itself: the coverage tool's own merge
of the same reports came out differently from one run to the next.

### Two runtimes, and a real browser

Every suite runs on .NET 8 and on .NET 10, because the packages ship for both. The coverage is measured on .NET 10, and
a test that fails on .NET 8 fails the check just the same.

The page `deepsharp-serve` draws is tested in a real browser against the real server, a test for each promise it
makes. Its script is not counted in the coverage, which stays the C#'s.

### Why the check does not use `dotnet test`

**One thing worth knowing.** The tests are a program that runs itself. The usual `dotnet test` command starts a tool
that looks for tests to run, finds none, and finishes happily — on the first commit here it reported 0% coverage over
0 tests.

That looked like a failing check, but it was really a check measuring nothing, and the same setup elsewhere would look
like a passing one. So the check runs the test program and measures it while it runs.

### A branch that is hard to reach

If a branch is hard to reach with a test, that is usually the code telling you it should not be there.
Delete it rather than write a test that pretends to cover it.

## Numbers are checked against the libraries people trust

A network that trains is no evidence that it trains right, so the arithmetic is held to the libraries whose numbers
people already believe.

### The arithmetic

| What | Held to |
|---|---|
| every layer's forward pass and its gradients, every loss and every optimizer step | PyTorch, on the same rows |
| early stopping | Keras's own rule |
| a window padded as 'same', and the normalisations in Keras's words | TensorFlow and Keras |
| every measure of amounts and classes a report takes | scikit-learn, to a millionth of a millionth |
| the three measures that compare shares | scipy and xskillscore |
| the correlation | numpy and scipy |
| the random draws | NumPy's Philox |
| every gradient rule | nudging its inputs a little either way and watching the loss |

What a window can be is held to PyTorch's own values and gradients over 110 measured cases, each of them on every
engine:

- a stride of its own for each axis;
- cells that stand apart;
- a border stated at each end;
- the places at the end rounded up;
- channels in groups, and a depthwise convolution;
- the places a transposed convolution gives back and the places it keeps;
- a pooling to a size.

### Whole runs

- A run resumed from a checkpoint is held to the run that never stopped, bit for bit on the engine it was taken on.
- A network through Keras's words is held to the same network written as code.
- A network a pipeline declares is held to the same one written beside that pipeline and fitted by hand.

### What the parts can be told

What the parts can be told is held the same way:

| What | Held to |
|---|---|
| the larger, the smaller and a value held between two bounds, made of the seam's own operations | PyTorch's `maximum`, `minimum` and `clamp`, to the bit, over 3444 pairs of values against four bounds |
| each optimizer option | torch, step by step, over twelve walks |
| the clip of each value, the window of batches and the average of the weights | PyTorch's own clipping, accumulation and averaging |
| the three fillings of a padding | `reflect`, `replicate` and `circular`, values and gradients, over a series, an image and a volume |
| a penalty and a bound | the same arithmetic worked out in PyTorch |
| a layer without a bias, a scale or a shift, a Keras layer with rules, and an ONNX pad | the answers of the framework that made the file |

### Files earlier releases wrote

Each release is held to the files the ones before it wrote. The pipelines, networks and checkpoints that published
packages wrote are read, written again and served by the release being built, and a part that says nothing added
since is written as it always was.

### One contract for every engine

Every engine is held to one contract, written once against what the library publishes and run on each:

- the light engine;
- an engine of the tests' own on memory allocated outside .NET;
- libtorch on the processor and on a card.

Each total lies within three roundings of the size of its terms, per operation and per training step.

### Models read from another framework

A model read from another framework's file is held to what that framework answered for it. The Titanic network PyTorch
trained, and the one Keras trained, answer the 135 test passengers within five roundings of the chances their own
framework gave, from every file and graph they were saved as. The files and the scripts that made them are kept with
the tests.

### Python is borrowed for the measuring and for nothing else

The libraries those numbers come from are borrowed for the measuring alone. A Python script beside the tests runs once,
by hand, and what every build reads is what it left behind — the numbers in a file, and the `.pt`, `.safetensors`,
`.keras`, `.h5` and `.onnx` files the readers are held to.

Nothing that ships holds such a script or starts one, no package references Python and no build installs it, which a
test holds the repository to rather than a habit.

## What a person installs is started from its package

What a person runs is the package, not the build every suite ran. A package can lack what the build had while every
test still passes: a file left out, or the build for one runtime finding a library only on the other.

So before a package leaves a run of the workflows, five things are started from the packages just made, each in a
folder of its own and with a package cache of its own:

- **`deepsharp-serve`**, installed the way a person installs it — its newest build, its build for .NET 8 on .NET 8, and
  that build on the newest runtime, where it goes once .NET 8 is removed. Each is asked what a browser would ask: its
  page, refused without its token and for a file beside the notebook, the folder's notebooks, and over a notebook's
  socket, as its page asks, the notebook, a run of its step, and a file beside it asked for as a notebook, which is
  refused. When the build for .NET 8 still carried two libraries of its own, a package missing one of them, which no
  suite can see because the suites run the build, failed here: it served no notebook on .NET 8.
- **The notebook package, installed by Verso's own installer** and loaded by Verso's own loader, in a host that holds
  nothing of DeepSharp, on .NET 8 as `verso serve` runs and on the newest runtime as Verso's VS Code extension runs.
  The files Verso lays out must be the list the notebook's tests hold to what the build resolves; the sample notebook's
  report block shows the data, its C# cell trains a network on DeepSharp's packages named by their NuGet ids and draws
  the loss, the report block draws the measures handed back, everything the notebook refers to is found in the folder
  Verso installed it to, and every method of DeepSharp's compiles against what is there.
- **An application of the libtorch engine**, referencing its package and nothing of DeepSharp's source: brought no
  libtorch, it is refused, naming every package that brings one; brought the processor's, it fits a step of the networks
  sample's Titanic pipeline.
- **An application of the ML.NET learner's packages**, referencing them and nothing of DeepSharp's source, started
  twice: bringing the package that trains, it fits a tree of the Titanic pipeline and writes the model beside its pipeline
  as one file; bringing only the package that declares and reads, it reads that file back and carries nothing of ML.NET
  at all.
- **An application of the live source's package**, referencing it and nothing of DeepSharp's source, started twice:
  bringing the package that lands, it lands thirty days of candles from a stand-in venue on this machine — never from
  Binance — and writes the pipeline that reads the landing; bringing only the pipeline library, it reads that pipeline back
  with the library's own catalog, runs it over the landing, and carries nothing of the landing's package and nothing of Polly.

```
dotnet pack DeepSharp.slnx -c Release -o nupkgs
bash tools/serve/check.sh nupkgs
bash tools/verso/check.sh nupkgs
bash tools/torch/check.sh nupkgs
bash tools/ml/check.sh nupkgs
bash tools/live/check.sh nupkgs
```

And the pack itself checks each package's public surface against the one nuget.org already carries, so a change
nobody meant to make to a published member fails the build instead of somebody's upgrade.

## The code on these pages is compiled

The README's example and the code on this wiki are what a person copies first, so tests hold them to the packages as
built:

- The README's example is compiled and run over a file of the shape it names.
- Every C# block of the wiki is compiled, with the usings a console program has, and fails on a warning as the build
  does — an obsolete form included.
- A block marked as a notebook's cell is run in Verso's own engine, after the blocks above it have handed their
  pipeline over.

The wiki is cloned beside the repository, as `DeepSharp.wiki`, where those tests and the build machine read it.

### No program a test runs names the live source

Some of those programs are run, not only compiled — the README's example and the pipelines of the tutorial. A run that
named the live source would ask Binance on every build of every machine that builds this repository, a guest of a
budget that is shared with whatever else runs on the address.

So a test holds the programs that are run to never naming it: a page that lands, [[Live sources]], is compiled and
never run. Before any test is found, the core's suite and the notebook's send every address but this machine's to a
proxy nothing listens at.

## A tag is the whole release

Pushing a tag makes the release on GitHub, with the changelog's section for that version as its notes, and starts the
publish:

- every suite on both runtimes, on the tagged commit;
- what a person installs, started from its package;
- every package pushed to NuGet — or none.

A tag that names another version than the one the build declares is refused before anything is packed, because a
package on NuGet cannot be taken back.

## Scanning for problems nobody typed

### CodeQL

CodeQL reads the code on every change and once a week — the C#, and the script of the page `deepsharp-serve` draws.
It looks for both security holes and sloppiness: a comparison that is always true, something opened and never closed,
a parameter nobody uses.

It is set up as a file in the repository rather than a switch in a settings page, so you can see what it does and it
cannot be turned off quietly.

Every finding is fixed, or dismissed with its reason written beside it — exact on purpose, a boundary around code a
part brings, generated by the build — so the list of open findings holds only what is new.

### Dependabot

Dependabot watches the packages this repository depends on, weekly, and the build steps monthly. Something that was
safe when it was pinned does not stay safe, and nobody spots that by reading build output.

One package it leaves alone: the Verso abstractions the notebook package is compiled against. Verso refuses an
extension compiled against a newer minor version than the one it runs, so that version decides the oldest Verso the
notebook loads in — a decision a test holds, not an update to take.

## How things are named

- No classes called `Helper`, `Util` or `Manager`. Those are drawers nobody owns. A shared function belongs
  on the type it works with; a shared idea belongs in an interface.
- Returning several values means a small named type, not a tuple. A tuple loses its names everywhere it
  matters: in autocomplete, in error messages, in the documentation.
- A method or a constructor takes four parameters at most. A fifth says some of them belong together, in a small named
  type of their own.
- Nothing helps itself to a shared object. What something needs is handed to it.

## The version, and the writing

The version number is decided when the work starts, and the same number then appears in the build, at the top
of the changelog and in the README — a test holds the three together. Nothing is published before it has one.

The commit that changes how something behaves also updates what describes it — the README, the design
notes, the changelog, the comments on what you touched. A change whose documents lag behind is not finished.
