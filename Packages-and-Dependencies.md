# Packages and Dependencies
 
Laplace tracks dependencies in two files, which do different jobs. If you have used Cargo or renv, the split will look familiar.
 
- **`laplace.toml`** is written by you. It records what you are willing to accept: version ranges, and git sources.
- **`laplace.lock`** is written by Laplace. It records exactly what was resolved, for the whole graph, with checksums.
Commit both.
 
```toml
# laplace.toml
[dependencies]
gaussian_process = "^0.1"
survival = { git = "https://github.com/mlatinov/laplace-survival", tag = "0.1.0", subdir = "laplace" }
```
 
```toml
# laplace.lock
root = ["gaussian_process", "survival"]
 
[[package]]
name = "gaussian_process"
version = "0.1.0"
checksum = "sha256:..."
source = "registry"
dependencies = []
```
 
`laplace install` reads **only** the lock, never the ranges in `laplace.toml`. That is what makes a fresh clone reproducible: two machines with the same `laplace.lock` install identical package versions, with no resolution step that could pick something new.
 
## The three commands
 
| Command | When | What it touches |
|---|---|---|
| `laplace add <pkg>[@version]` | Introducing a new dependency | Resolves a version, pulls in its own dependencies, fetches everything, updates `laplace.toml` and `laplace.lock` |
| `laplace update <pkg>` | Bumping one dependency | Moves only `<pkg>`, to the newest version matching its existing range; updates `laplace.lock` |
| `laplace install` | Restoring a project, e.g. after `git clone` | Reads `laplace.lock` only |
 
`add` and `update` never silently bump the rest of your graph. Everything you didn't name keeps its pin unless a constraint forces it to move.
 
`laplace add` with no version picks the latest available and writes a caret range into `laplace.toml`, so `laplace add gaussian_process` at version 0.1.0 records `^0.1.0`.
 
## Where packages come from
 
### The local registry
 
The default source. A package lives under the registry root in a directory named for its name and version:
 
```
~/.laplace/registry/gaussian_process/0.1.0/
  laplace.toml
  gaussian_kernels.laplacelib
```
 
The root defaults to `~/.laplace/registry` and can be pointed elsewhere with the `LAPLACE_REGISTRY` environment variable. Directories whose names aren't valid semver versions are ignored.
 
### Git repositories
 
A dependency can point straight at a git repository, which is how most Laplace libraries are distributed today:
 
```sh
laplace add survival \
  --git https://github.com/mlatinov/laplace-survival --tag 0.1.0 --subdir laplace
```
 
or by hand in `laplace.toml`:
 
```toml
[dependencies]
survival = { git = "https://github.com/mlatinov/laplace-survival", tag = "0.1.0", subdir = "laplace" }
```
 
Exactly one of `tag` or `rev` must be given. `subdir` is needed when the package's `laplace.toml` is not at the repository root; it must be a plain relative path, so absolute paths and `..` are rejected.
 
From that point on a git package behaves exactly like a registry one: same checksum in the lock, same install layout. The subdirectory is part of the source's identity, recorded as `git+<url>@<ref>#<subdir>`, so two dependencies naming the same repository and ref but different subdirectories are different packages and conflict like any other pair.
 
### Where installed packages land
 
Resolved packages are copied to `~/.laplace/packages/<name>/<version>/`. A `docs.json` sidecar is generated there at install time, which is what `laplace doc` reads. That is why documentation lookup needs no network access and no re-parsing.
 
## Version ranges
 
Ranges are standard semver requirements, the same syntax Cargo uses:
 
| Range | Matches |
|---|---|
| `"^1.2"` | 1.2.0 and above, below 2.0.0 |
| `"^0.1"` | 0.1.0 and above, below 0.2.0 |
| `"~1.2.3"` | 1.2.3 and above, below 1.3.0 |
| `"=1.0.0"` | exactly 1.0.0 |
| `">=1.0, <2.0"` | as written |
| `"*"` | any version |
 
Note the usual semver rule for pre-1.0 libraries: under `^0.1`, a 0.2.0 release is a breaking change and will not be picked up. Most Laplace libraries are still 0.x, so expect to edit the range by hand when a library bumps its minor version.
 
## How resolution works
 
**One version of any package per build.** Every requirement on a package name is collected, from your `laplace.toml` and from every package's own `[dependencies]`, and the newest version satisfying all of them is chosen. If none exists, the build stops and names everyone involved:
 
```
error: cannot pick one version of `stats`:
  this project requires `^1`
  `regression@1.0.0` requires `^2`
  available versions: 1.0.0, 2.0.0
```
 
The fix is to widen one of the ranges. Running two copies is not an option: both would mangle to the same `stats__mean_` symbol and clobber each other.
 
**Cycles are rejected**, with the path printed:
 
```
error: dependency cycle: alpha -> beta -> alpha
```
 
**Imports are private.** A library's dependencies are resolved and installed for it, but they are not in scope for you. If `regression` uses `stats` internally and you want `stats::mean_` yourself, run `laplace add stats` and import it in your own `library { }` block. Laplace then makes sure you and `regression` agree on one version of it.
 
## The lockfile is a graph
 
`laplace.lock` records `root`, your direct dependencies, and a `dependencies` list on every package. That is what lets `laplace install` reconstruct the entire transitive graph without re-resolving a single range.
 
Older lockfiles still read correctly: a missing `dependencies` list means the package is a leaf, and a missing `root` means every locked package is direct.
 
You never edit this file by hand. If it looks wrong, fix `laplace.toml` and re-run `add` or `update`.
 
## Version pins in the `library { }` block
 
The import syntax accepts a version suffix:
 
```stan
library {
  import gaussian_process@0.1.0
}
```
 
Today this is parsed and validated as syntax, but the build does not enforce it: which version is compiled in is decided entirely by `laplace.lock`. Treat `laplace.toml` and the lockfile as the place versions are controlled, and use the bare form `import gaussian_process` unless you have a reason to document the expected version in the source. Whether the pin should become a hard check or be dropped is an open question on [[Implementation Plans]].
 
## A reproducible project
 
What to commit:
 
- `laplace.toml` and `laplace.lock`, always.
- `build/model.stan`, the compiled output. It's deterministic — the same source plus the same lock always produces byte-identical Stan — so it diffs cleanly and lets anyone read or run your model without installing Laplace at all.
On a new machine:
 
```sh
git clone <your project>
cd <your project>
laplace install
laplace build model.laplace
```
 
In CI, `laplace build model.laplace --check` regenerates the output and diffs it against the committed file instead of writing, exiting non-zero if they differ. That catches a committed `.stan` that has gone stale relative to its `.laplace` source.
 
## Common errors
 
| Message | Cause |
|---|---|
| `` `pkg` is imported but not recorded in laplace.lock `` | You imported a package you never added. Run `laplace add pkg`. |
| `` `pkg@version` is in laplace.lock but not installed `` | Fresh clone, or a cleared cache. Run `laplace install`. |
| `has no laplace.toml at <location>` | A git dependency whose tag predates the manifest, or a missing `--subdir`. See [[Writing a Library]] on tagging. |
| `cannot pick one version of ...` | Two requirements that no single version satisfies. Widen a range. |
| `dependency cycle: ...` | Two packages depending on each other. |
 
## See also
 
- [[Language Guide]]: the `library { }` block and namespaced calls
- [[Writing a Library]]: declaring your own package's dependencies
- [[Getting Started]]: the first-project walkthrough