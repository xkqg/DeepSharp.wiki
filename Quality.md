# Quality

What has to be true before anything is allowed into this library. Each of these is checked by a machine —
a rule nobody can fail is not a rule, it is a preference.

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

It runs every suite it finds — there are four, because the notebook's tests, the host's and the server's run on
Verso's own engine, which needs another version of the C# compiler than the rest — and judges each class on
everything that reached it, pooling the suites' reports itself: the coverage tool's own merge of the same reports
came out differently from one run to the next.
Every suite runs on .NET 8 and on .NET 10, because the packages ship for both: the coverage is measured on
.NET 10, and a test that fails on .NET 8 fails the check just the same.

**One thing worth knowing.** The tests are a program that runs itself. The usual `dotnet test` command starts
a tool that looks for tests to run, finds none, and finishes happily — on the first commit here it reported
0% coverage over 0 tests. That looked like a failing check, but it was really a check measuring nothing, and
the same setup elsewhere would look like a passing one. So the check runs the test program and measures it
while it runs.

If a branch is hard to reach with a test, that is usually the code telling you it should not be there.
Delete it rather than write a test that pretends to cover it.

## Scanning for problems nobody typed

CodeQL reads the code on every change and once a week, looking for both security holes and sloppiness — a
comparison that is always true, something opened and never closed, a parameter nobody uses. It is set up as a
file in the repository rather than a switch in a settings page, so you can see what it does and it cannot be
turned off quietly.

Dependabot watches the packages this repository depends on, weekly, and the build steps monthly. Something
that was safe when it was pinned does not stay safe, and nobody spots that by reading build output.

## How things are named

- No classes called `Helper`, `Util` or `Manager`. Those are drawers nobody owns. A shared function belongs
  on the type it works with; a shared idea belongs in an interface.
- Returning several values means a small named type, not a tuple. A tuple loses its names everywhere it
  matters: in autocomplete, in error messages, in the documentation.
- Nothing helps itself to a shared object. What something needs is handed to it.

## The version, and the writing

The version number is decided when the work starts, and the same number then appears in the build, at the top
of the changelog and in the README — a test holds the three together. Nothing is published before it has one.

The commit that changes how something behaves also updates what describes it — the README, the design
notes, the changelog, the comments on what you touched. A change whose documents lag behind is not finished.
