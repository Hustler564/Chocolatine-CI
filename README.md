# Chocolatine - Continuous Integration for Infinite Calc

This repository contains **Infinite Calc** (a big-integer calculator written twice, in C and in TypeScript) and a **GitHub Actions CI pipeline** that guarantees that only working, tested and clean code reaches the production repository.

## Application

A calculator evaluating expressions on integers of any size. It handles `+`, `-`, `*`, `/`, `%`, `^`, the usual priorities, parentheses and unary minus.

| Folder | Version | Stack |
| --- | --- | --- |
| [`cli/`](cli) | Command line | C, Makefile, Clang, Criterion, gcovr, clang-tidy |
| [`gui/`](gui) | Web page | TypeScript, React, Vite, Vitest, ESLint |

## How it works

```
 push / pull request on chocolatine-source (private, personal)
                       |
          +------------+------------+
          |                         |
     CLI (C) job              GUI (TypeScript) job        <- run in parallel
     build / tests / lint     build / tests / lint
          |                         |
          +------------+------------+
                       |  both succeeded AND event is a push
                       v
               Push to mirror job
                       |
                       v
     Epitech repository (production-ready code only)
```

Workflow file: [`.github/workflows/chocolatine.yml`](.github/workflows/chocolatine.yml)

### Triggers

| Event | What runs |
| --- | --- |
| `push` (any branch) | All checks, then the mirroring if every check passed |
| `pull_request` | All checks only (a pull request is never mirrored) |

### Jobs

| Job | Environment | Steps |
| --- | --- | --- |
| `cli` | `ubuntu-24.04` runner, packages installed with `apt-get` | `make`, `make tests_run`, `make lint` (clang-tidy) |
| `gui` | `node:24` container | `npm ci`, `npm run build`, `npm test`, `npm run lint` (ESLint) |
| `push_to_mirror` | `ubuntu-24.04` runner | Full checkout, then `yesolutions/mirror-action` to the mirror |

If any check fails, the job is red and `push_to_mirror` is **skipped**: broken code never reaches the mirror.

## Setup

1. **SSH key** - generate a dedicated key pair without passphrase (the action does not support passphrases):
   ```sh
   ssh-keygen -t ed25519 -f ~/.ssh/chocolatine_mirror -N "" -C "chocolatine-mirror"
   ```
2. **Public key** - add `chocolatine_mirror.pub` to the GitHub account (*Settings > SSH and GPG keys*).
   The target organization enforces SAML SSO: the key must also be authorized for it (*Configure SSO > Authorize*).
3. **Secret** - in the source repository (*Settings > Secrets and variables > Actions > Secrets*), create `GIT_SSH_PRIVATE_KEY` with the content of the private key.
4. **Variable** - in the same page, *Variables* tab, create `MIRROR_URL` with the SSH URL of the mirror, e.g. `git@github.com:EpitechMscProPromo2029/T-DOP-502-PAR-5-1-chocolatine-19.git`.

No sensitive value is stored in the repository: the private key only lives in an encrypted secret.

## Design choices

| Choice | Reason |
| --- | --- |
| Only `actions/checkout`, `actions/cache` and `yesolutions/mirror-action` | The only external actions allowed by the subject |
| `node:24` container instead of `actions/setup-node` | `setup-node` is not allowed; the official image gives exactly the Node.js version required by the README |
| `ubuntu-24.04` instead of `ubuntu-latest` | Pinned environment: the pipeline does not change when GitHub moves `latest` |
| Actions pinned to a version (`@v4`, `@v0.7.0`) | A moving branch such as `master` could change or break the pipeline at any time |
| Two separate jobs for CLI and GUI | They run in parallel (faster) and each version gets its own status |
| `if: ${{ !cancelled() }}` on tests and lint | One run reports every problem (build, tests and lint) instead of stopping at the first failure; the job still fails |
| `npm ci` instead of `npm install` | Installs exactly the versions of `package-lock.json`, reproducible |
| `actions/cache` on `~/.npm`, keyed on the hash of `package-lock.json` | Faster installs; the cache is invalidated as soon as dependencies change |
| `needs: [cli, gui]` on the mirroring job | Mirroring only happens when both versions are valid |
| `MIRROR_URL` as a repository variable | The target can be changed without editing the workflow; a URL is not sensitive, so it is a variable and not a secret |
| `vars.MIRROR_URL != ''` condition | Prevents the infinite mirroring loop: the mirror receives the workflow too, but has no `MIRROR_URL`, so its mirroring job is skipped |
| `permissions: contents: read` | Least privilege: the workflow token can only read the repository (mirroring uses the SSH key) |
| `concurrency` with `cancel-in-progress` | A new push cancels the outdated run: no wasted minutes, no concurrent mirror pushes |
| `timeout-minutes` on every job | A stuck job is killed in minutes instead of the 6-hour default |

## Running the checks locally

```sh
# CLI
cd cli && make && make tests_run && make lint

# GUI
cd gui && npm ci && npm run build && npm test && npm run lint
```

## Application - CLI version (`cli/`)

Requirements: `clang`, `make`, `libcriterion-dev`, `gcovr`, `llvm` (for `llvm-cov`), `libclang-rt-dev`, `clang-tidy`.

| Command | Purpose |
| --- | --- |
| `make` | Build the `infinite_calc` executable |
| `make tests_run` | Build and run the unit tests |
| `make coverage` | Print the coverage report of the last `make tests_run` |
| `make lint` | Check the code quality with `clang-tidy` |
| `make clean` / `make fclean` / `make re` | Usual cleaning rules |

Usage:

```sh
./infinite_calc "(2 + 3) * 4 - 10 / 3"
./infinite_calc 123456789123456789 x 987654321987654321 + 1
```

The arguments are joined with spaces, so the expression can be quoted as a whole or not. Quote it when it contains `*` or parentheses, as the shell interprets them; `x` can be used instead of `*`.
`/` is the integer division, truncated toward zero, and `%` its remainder (same sign as the dividend). `^` is the power: it has the highest priority and is right associative (`2 ^ 3 ^ 2` is `2 ^ 9`, `-2 ^ 2` is `-4`); negative exponents are rejected.
The program exits with `84` on error (invalid expression, division by zero, negative exponent).

## Application - GUI version (`gui/`)

Requirements: Node.js 24 (LTS).

| Command | Purpose |
| --- | --- |
| `npm ci` | Install the dependencies from `package-lock.json` |
| `npm run build` | Type-check and build the site into `dist/` |
| `npm test` | Run the unit tests |
| `npm run coverage` | Run the unit tests and print the coverage report |
| `npm run lint` | Check the code quality with ESLint |
| `npm run dev` | Start a local server to use the calculator |
