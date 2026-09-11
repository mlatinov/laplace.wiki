# Laplace

**Share Stan code like packages. Run the result as plain Stan.**

Laplace is a source-to-source compiler for the [[Stan](https://mc-stan.org/)](https://mc-stan.org) probabilistic programming language. You write a `.laplace` file, which is ordinary Stan plus a `library {}` block, and you call functions from versioned, shareable libraries as `package::function`. When you run `laplace build`, Laplace resolves those libraries and writes a complete, plain `.stan` file with every library function you used written out in full. Stan then compiles and samples that file like any other Stan model.

## At a glance

```stan
library {
    import gaussian_process
}

data {
  int<lower=1> N;
  array[N] real x;                     // inputs
  vector[N] y;                         // observations (centred, so the GP mean is 0)
  int<lower=1> N_new;
  array[N_new] real x_new;             // prediction points
}

parameters {
  real<lower=0> alpha;                 // marginal standard deviation of f
  real<lower=0> rho;                   // length-scale
  real<lower=0> sigma;                 // observation noise
}

model {
  matrix[N, N] K = gaussian_process::matern52_cov(x, alpha, rho);

  alpha ~ std_normal();
  rho   ~ inv_gamma(5, 5);
  sigma ~ std_normal();

  target += gaussian_process::marginal_normal_lpdf(y | rep_vector(0, N), K, sigma);
}

generated quantities {
  vector[N_new] f_new = gaussian_process::predict_marginal_rng(
    y,
    gaussian_process::matern52_cov(x, alpha, rho),                 // K
    gaussian_process::matern52_cross_cov(x, x_new, alpha, rho),    // K_cross
    gaussian_process::matern52_cov(x_new, alpha, rho),             // K_star
    sigma, 1e-9
  );
  array[N_new] real y_new = normal_rng(f_new, sigma);
}
```

```sh
laplace install   # fetch the exact library versions pinned in laplace.lock
laplace build     # write model.stan
```

The generated `model.stan` contains the full source of `gp__marginal_normal` and `gp__matern32_cross` at the top of its `functions` block. Nothing is linked or loaded at runtime, and nothing is hidden.

## Our promises

- **Stan is always the backend.** Laplace has no sampler and no runtime of its own. The NUTS sampler you already trust does all the inference.
- **Nothing is hidden.** Every function that comes from a library is written out in full in the generated `.stan` file. You can always read exactly what your model does.
- **The output is portable.** The generated `.stan` file runs without Laplace installed. You can commit it, send it to a colleague, or attach it to a paper, and it is still just Stan.
- **Dependencies are reproducible.** `laplace.toml` holds the version ranges you edit by hand. `laplace.lock` holds exact pins and checksums, and `laplace install` reads only the lockfile. A cloned project on a new machine resolves to exactly the same code.
- **Complexity is opt-in.** Any feature that changes the structure of the output is behind a flag. The defaults always preserve the guarantees above.

## Why Laplace exists

### Almost every Stan user already has a personal library

If you have written Stan for a while, you probably keep a folder of functions and models you reuse. When someone else wants to use them, they first have to know your repository exists. Then they have to copy the right functions and track down the helper functions those depend on, which may live in other files. Usually there is no record of which version of the code, or which Stan version, it was written against. In practice most of us give up and rewrite the function ourselves. With enough Stan experience that is possible, but it is slow, and it is easy to get subtly wrong.

Laplace turns those personal folders into versioned packages. Anyone can install them with one command, and their dependencies are resolved for you.

### A place to share knowledge and be recognised for it

There are talented Bayesians all over the world whose best work stays on their own machines. Laplace aims to give them a platform: a way to publish their methods to the community as usable libraries, and to be recognised for the effort.

### Concepts first, mathematics with time

We believe the conceptual understanding of what you are trying to do should come first, and the deep mathematical understanding can follow. Stan already lowered the barrier to state-of-the-art inference: nobody has to implement NUTS by hand. Laplace lowers the barrier one level further, with higher-level building blocks, so a beginner can assemble a working model without first specifying every line.

This is exactly why the output stays transparent. When the beginner is ready to go deeper, the full implementation is already in their `.stan` file, waiting to be read.

### Faster experimentation

Trying a fundamentally different model usually means rewriting a large part of it from scratch. When time is limited, that cost decides which alternatives get explored, and good models get skipped because there was no time to build them. With Laplace, swapping a kernel, a likelihood, or a model component is often a change to one line, so you can compare more candidates in the same time.

### Why not [brms](https://paul-buerkner.github.io/brms/) or other Stan-based packages?

Packages such as [brms](https://paul-buerkner.github.io/brms/) and domain-specific packages for time series or SEM/CFA are excellent, and Laplace does not aim to replace them. The difference is where you work.

With those packages, you learn a separate interface for each one, each with its own API and release cycle. With Laplace, you stay in the Stan language. Libraries from different authors compose inside one model, and everything you learn transfers directly to writing Stan yourself.

## Where to go next

- [[Getting Started]]: install Laplace and build your first model
- [[Language Guide]]: the `library {}` block, namespaced calls, and doc comments
- [[Packages and Dependencies]]: `laplace.toml`, `laplace.lock`, and git sources
- [[Writing a Library]]: publish your own functions as a Laplace package
- [[Design Philosophy]]: why Laplace works the way it does

---

*Laplace is an independent project and is not affiliated with the Stan Development Team.*