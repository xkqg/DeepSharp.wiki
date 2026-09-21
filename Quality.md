# Quality

What has to be true before anything lands here. None of it is advisory; each rule is something a machine
checks, because a rule nobody can fail is a preference.

## A failing test comes first

Every addition, change, fix and refactor starts with a test that fails, run and watched failing for the
reason you expect, before the code exists. A test written afterwards proves the code does what it does; a
test written first proves it does what was asked.

A bug starts with a test that reproduces it. If you cannot reproduce it in a test, you do not yet know what
the bug is.

## The build ends at zero warnings

`TreatWarningsAsErrors` is on for every project. There is no warning log to read afterwards and nothing to
forget to read: a warning stops the build exactly like an error, because that is what it is — a failure that
has not happened yet.

That includes documentation. Every public member of the library carries an XML comment, since the public API
is the product. Tests are exempt: a test's name is its documentation, and a `<summary>` repeating the name is
the prose this project refuses to write.

## Coverage is a gate

90% of lines and 90% of branches, measured over the library only, checked on every push and pull request.
Below either number the build fails.

```
./tools/coverage/run.ps1 -Check
```

**How it is measured, and why it matters.** The test project is an executable — xunit v3 runs its suite
in-process from its own entry point. `dotnet test` starts a runner that finds nothing to do and exits
cleanly, having executed zero tests. Measured on this repository's first commit, that arrangement reported
0% coverage over 0 tests. It happened to fail the gate, but the same mechanism in the other direction is a
green build that proves nothing. So the executable is run, and the collector is wrapped around it.

A branch that is hard to reach is usually the code saying it should not exist. Delete it before reaching for
a test that pretends to cover it.

## Security and quality scanning

CodeQL runs the `security-and-quality` query suite on every change and once a week, configured as a
committed workflow rather than switched on in a settings page — so it is reviewable, travels with a fork,
and cannot be quietly turned off. The quality half catches what a compiler does not: a comparison that is
always true, a disposable that escapes, a parameter nobody reads.

Dependabot watches NuGet weekly and the actions monthly. A dependency that was safe when it was pinned does
not stay safe, and nobody notices an advisory by reading build output.

## Names, and what they are allowed to be

- No `Helper`, `Util`, `Utility` or `Manager` classes. A shared function on a type is an extension method on
  that type; a shared abstraction is a generic base or an interface. A class ending in `Helper` is a drawer
  nobody owns.
- Several values out of a method is a `readonly record struct` with named members, never a tuple — a tuple
  loses its names in IntelliSense, in stack traces and in the documentation.
- Nothing reaches for a shared mutable instance of its own accord. What a type needs is handed to it.

## The version, and the documents

There is no `<Version>` in the build files. The owner names the number when work starts, and it then stands
in every packable project and in the changelog heading at once. Nothing is packed or published before it is
named.

The commit that changes behaviour updates what describes it — the README when the shape of the library
changes, `ARCHITECTURE.md` when a decision changes, the changelog always, and the XML comments on whatever
was touched. A change whose documents lag is not finished.
