# EpirecipesRegistry

Julia Pkg registry indexing the `github.com/epirecipes` epidemiological modeling and infectious disease dynamics suite.

## Usage

Add the registry once in Julia:

```julia
using Pkg
Pkg.Registry.add(url = "https://github.com/epirecipes/EpirecipesRegistry.git")
```

Then install any registered `epirecipes` package by name:

```julia
using Pkg
Pkg.add("RenyiTransferEntropy")
```
