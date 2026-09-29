# Roadmap

In order, because each row needs the one above it. No dates: a row moves when it is true, and the
[changelog](https://github.com/xkqg/DeepSharp/blob/main/CHANGELOG.md) is where it says so.

| | What it is | Why it comes here |
|---|---|---|
| **Done** | `Shape`, `Tensor`, `ITensorBackend`, `CpuBackend` | Everything else is written in terms of these. |
| **Done** | [[Pipeline]] | The artefact PDD is named after: collect, add features, normalise, fill gaps, split, name what a model is asked to predict — declared once, fitted on train alone, replayed unchanged on everything after, and the answers brought back in their own units. It came first because every later row is written in terms of it, and because the leak it prevents is invisible once it has happened. |
| **Done** | [[Notebook]] | The same pipeline written as a Verso notebook, one block per step, with the data, a profile and a heatmap at any block, and its columns chosen from the grid or a list, saved beside it and taken over again. It runs in Verso's VS Code extension, in `verso serve`, in DeepSharp's own server and in an application of your own. It needed only the pipeline, so it did not wait for the rows below. |
| **Done** | `DeepSharp.Verso.Api` and `DeepSharp.Verso.Serve` | The notebook's two sister packages. `DeepSharp.Verso.Api` lets an application of your own host the notebook — opening it, passing a click on, the toolbar and the properties panel, the layouts, the themes and the title, saving, and every view of a notebook told what changed — done for the application rather than by it; drawing what a block shows stays the application's. `DeepSharp.Verso.Serve` is DeepSharp's own server built on it: `deepsharp-serve` shows the notebook in a browser and does there what Verso's browser editor does, with nothing else to install. What the two would share is kept in one place when there is something to share. Like the notebook, they needed only the pipeline. |
| **Done** | Automatic differentiation | A network learns by knowing which way to move. Without a gradient there is no training loop, so this is the one piece nothing can be faked around. |
| **Done** | The layers | Dense, the activations, dropout, batch and layer normalisation, convolution, flattening and reshaping — each a forward pass and its gradient, each starting and working as PyTorch's does, matched against it on the same rows. |
| **Done** | Losses and optimizers | Mean squared error, cross-entropy and binary cross-entropy, each saying how a network's numbers are read; SGD with momentum and Adam as PyTorch writes them; and a learning-rate schedule — constant, stepped, exponential or a cosine. The parts that turn a gradient into a change. |
| **Done** | The training loop | Batches, epochs, validation, early stopping as Keras's, checkpoints a run goes on from bit for bit, and the history the charts are drawn from — and, through `DeepSharp.Learners.Networks`, a network trained behind a pipeline, measured by its report and kept with it as one file. See [[Networks]]. |
| **Done** | The two vocabularies | Stack layers, compile and fit — the words TensorFlow and Keras use — or write the forward pass yourself, the way PyTorch does. The declarative side is a builder that lowers onto the same model the imperative side produces, so nothing downstream knows which door was used — the same network, bit for bit, and the same file. |
| **Done** | The charts | `DeepSharp.Charts`, which draws with [MatPlotLibNet](https://github.com/xkqg/MatPlotLibNet): the loss curve, the learning rate, confusion matrices, predicted against actual, the residuals and the measures as bars — all from what the loop and the measures already keep, as SVG, with no viewer to start. |
| **7** | A TorchSharp backend | The same model, running its arithmetic on libtorch, including a GPU. Its own package: a project that does not want it never carries it, and no model changes because of it. Together with the training loop this is the short version of what the library does — you write it the way TensorFlow taught you, and Torch runs it. |
| **8** | Loading what already exists | Reading weights trained elsewhere, so a model does not have to begin here to run here. |
| **Later** | A trainer from ML.NET | The prepared data handed to ML.NET's trainers — trees, linear models — for a table that a tree learns better than a network: a learner behind the learner seam, in a package of its own under `DeepSharp.Learners`. It needs only the pipeline's handover, and comes after the rows above. |

## What is not on this list

**Hand-written GPU code.** Reaching a GPU means using an engine that already does, through the seam. No CUDA
is written here, and the GPU training host it would reach stays a separate project.

**A second network representation.** No separate graph beside the model, however convenient it would be for
one feature. Two engines to keep in step diverge on the first unusual model, and then every bug is asked
twice.

**Matching a Python API call for call.** Names that are clear in C# beat names that are familiar from
Python. Where the two agree, the familiar one wins; where they do not, the reader here comes first.
