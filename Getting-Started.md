# Getting started

## Install

Nothing is published yet — the package goes out once the first version number is named. Until then, build it
from source:

```
git clone https://github.com/xkqg/DeepSharp.git
cd DeepSharp
dotnet build DeepSharp.slnx -c Release
```

It targets .NET 10 and .NET 8, and runs wherever those do. There is nothing native to install.

## Two tensors

```csharp
using DeepSharp.Tensors;

var backend = new CpuBackend();

var a = Tensor.From(new Shape(2, 2), [1f, 2f, 3f, 4f]);
var b = Tensor.From(new Shape(2, 2), [10f, 20f, 30f, 40f]);

var sum = backend.Add(a, b);       // 11, 22, 33, 44
var product = backend.Multiply(a, b);

Console.WriteLine(sum);            // Tensor 2x2
```

## The two things worth knowing up front

**A shape is a value, and a mismatch is refused where it is written.** `new Shape(2, 3)` is two rows of
three; it prints as `2x3`, compares as a value, and can be a dictionary key. Adding a `2x3` to a `3x2` throws
with a message that names both — it never quietly produces numbers. A shape with no axes at all is a single
value, which is what a loss is, and that is true for `default(Shape)` as well.

**The backend is handed over, not looked up.** There is no `DeepSharp.Backend.Current` and there never will
be: a shared mutable instance is something any code in the process can reach and replace, and then two parts
of one program disagree about where their arithmetic runs. You construct a backend and pass it to whatever
needs it. That is also the seam that lets the same model send its heavy work to a native engine later,
without the model learning anything new.

## A tensor never changes

`Tensor.From` copies the values you give it, so a caller who reuses a scratch buffer cannot rewrite a tensor
that has already been handed to a layer. Handing the same tensor to two layers is therefore safe, and no
operation writes into its arguments.

## Running the tests

The test project is an executable — xunit v3 runs its suite in-process from its own entry point, so
`dotnet test` is not how a suite is run here:

```
dotnet run --project Tst/DeepSharp/DeepSharp.Tests.csproj -c Release
dotnet run --project Tst/DeepSharp/DeepSharp.Tests.csproj -c Release -- -class DeepSharp.Tests.Tensors.ShapeTests
```

For coverage, which is a gate rather than a report, see [[Quality]].
