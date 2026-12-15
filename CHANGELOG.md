# CHANGELOG


## v1.0.8 (2026-12-15)

### Bug Fixes

- Point documentation links back to hammocking.readthedocs.io
  ([`2530bae`](https://github.com/avengineers/hammocking/commit/2530bae7704495270022fde392fc0082da5f7a08))

The Read the Docs project now uses the slug hammocking, so the badge and documentation links return
  to their original address. This reverts commit 73ba96d.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>


## v1.0.7 (2026-12-15)

### Bug Fixes

- Point documentation links to hammocking-on-avengineers
  ([`73ba96d`](https://github.com/avengineers/hammocking/commit/73ba96dccacc9aa65190e78c3e82d302115cc022))

The Read the Docs project is registered under the slug hammocking-on-avengineers, so the badge
  showed "no finished builds" and the documentation links led to a 404.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>


## v1.0.6 (2026-12-14)

### Bug Fixes

- Install docs dependencies into the Read the Docs environment
  ([`a83eca6`](https://github.com/avengineers/hammocking/commit/a83eca60a723bc7bab298b7bd316e033a0dfe34c))

uv sync ignores VIRTUAL_ENV and installed into .venv, so Sphinx in the Read the Docs virtualenv
  could not import sphinx_needs. UV_PROJECT_ENVIRONMENT points uv at that virtualenv; --frozen keeps
  uv.lock as committed.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>


## v1.0.5 (2026-12-14)

### Bug Fixes

- Make every relative header path absolute
  ([`aab79d9`](https://github.com/avengineers/hammocking/commit/aab79d961f255eb875cb0381075c2ae71ca4714f))

For a source in a subfolder, such as src/b.c, libclang reports a header next to it as src/s.h
  (src\s.h on Windows), relative to the working directory. Only paths starting with ./ were made
  absolute, so the mockup got #include "src/s.h", which does not resolve from the mockup's folder.

Make every relative header path absolute against the working directory.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

- Match exclude paths by whole folder, ignoring case on Windows
  ([`41f71f6`](https://github.com/avengineers/hammocking/commit/41f71f6dc0329a493f2302d77aef9b20aa233d96))

The exclude_paths check compared raw strings by prefix. On Windows an exclude path written in
  another case, such as C:/LLVM/include for c:/llvm/include/stdio.h, did not match. And
  tests/includes also excluded tests/includes_extra/.

Normalise both sides with a new normalised_path() helper (abspath and normcase) and match with
  Path.is_relative_to, so only whole folders match. A relative exclude path is taken from the
  working directory.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>


## v1.0.4 (2026-12-04)

### Bug Fixes

- Write posix header paths in mockups
  ([`91e8e1a`](https://github.com/avengineers/hammocking/commit/91e8e1a32e827be4ae2ff6dcb93543c6f1cc0155))

libclang on Windows joins the include folder and the header name with a backslash, so generated
  mockups contained includes like "C:/project/rte/src\rte.h". A backslash in an #include name is
  undefined behaviour in C.

Normalise every path to forward slashes with a new posix_path() helper: - headers added to the
  mockup, which also merges headers that differ only in slash direction - both sides of the
  exclude_paths prefix check, so an exclude path written with backslashes matches - the "./" check
  in Hammock.parse, which never fired on Windows because libclang reports ".\c.h" there; such
  headers now become absolute as on Linux

Closes #66

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>


## v1.0.3 (2026-12-03)

### Bug Fixes

- **deps**: Require py-app-dev 2.23.2 and Python 3.11
  ([`e0e7803`](https://github.com/avengineers/hammocking/commit/e0e78031c816b7f226cd4fe0bfe35264bfd21f51))

Scoop v0.6.0 names the manifest in each app version folder scoop-manifest.json instead of
  manifest.json (ScoopInstaller/Scoop#6732). py-app-dev before 2.23.2 finds installed apps only by
  manifest.json, so the pypeline step ScoopInstall fails on a fresh Windows CI runner with "Could
  not find any version of 'mingw-winlibs-llvm-ucrt'". py-app-dev 2.23.2 reads scoop-manifest.json
  too, so no bridge in build.ps1 is needed.

py-app-dev 2.23.2 requires Python 3.11 or later, so hammocking drops Python 3.10 and moves the ruff
  target to py311.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>


## v1.0.2 (2026-04-28)

### Bug Fixes

- Handle typedef-to-array types in mock initializer
  ([`e3e8e74`](https://github.com/avengineers/hammocking/commit/e3e8e74edfec639eda77e46768589eb2e5f1cc76))

Make is_array check the canonical type so typedef aliases to array types (e.g. typedef uint8 Foo[N])
  are correctly recognized. Update is_constant to handle const qualification on typedef arrays.
  Remove the redundant canonical-type fallback in initializer().

Co-authored-by: Jan Vollmuth <Jan.Vollmuth@marquardt.com>

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>


## v1.0.1 (2026-04-10)

### Bug Fixes

- Merge project ini over defaults
  ([`ada1c30`](https://github.com/avengineers/hammocking/commit/ada1c30cacee2d352c09a4a8ef4b38c18cc6d04d))

Project-level hammocking.ini via --config completely replaced the built-in defaults instead of
  overlaying. This caused critical settings like exclude_pattern to be lost, breaking builds with
  GCC/MinGW where runtime symbols like _pei386_runtime_relocator leaked through.

- Add HammockIni.merge() to overlay non-None values on top of defaults - HammockRunner always loads
  package defaults first, then project config - Extend default exclude_pattern with memcpy, memmove,
  memset, memcmp, bzero, strlen (compiler-generated intrinsics) - Rewrite docs/usage.md: complete
  CLI reference, config merge docs, output styles, real build examples - Add NmWrapper.mock_it()
  unit tests for symbol filtering logic

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>


## v1.0.0 (2026-04-07)

### Documentation

- Consolidate README and LINUX_QUICKSTART into single README
  ([`b94e9a0`](https://github.com/avengineers/hammocking/commit/b94e9a04f9400c7b789509f117434eb5e0631fd1))

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

### Features

- Replace poetry and bootstrap with uv as package manager
  ([`d45bef3`](https://github.com/avengineers/hammocking/commit/d45bef3f3f196c754d651ea9699a3ec75f98e4f2))

Both build.ps1 and build.sh now follow the same call chain: OS wrapper -> uv -> pypeline, with
  pypeline.yaml as the single source of truth for pipeline steps.

- Replace poetry with uv for dependency management - Remove bootstrap in favor of direct uv/scoop
  installation - build.ps1: install scoop and uv, then `uv run pypeline run` - build.sh: install uv,
  then `uv run pypeline run` - pypeline.yaml: ScoopInstall, lint, test, docs - Add types-setuptools
  to dev dependencies

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>


## v0.12.0 (2026-04-04)

### Features

- Update libclang to 1.18
  ([`640b4e1`](https://github.com/avengineers/hammocking/commit/640b4e169c2021567e71b9fa0b29d1dbd807a622))


## v0.11.0 (2026-03-27)

### Features

- Add ignore_symbols_outside_project option with INI/CLI support
  ([`1ee2679`](https://github.com/avengineers/hammocking/commit/1ee2679cbd3c29b288363bd62e9bbf34bbd67979))

- Add `ignore_symbols_outside_project` to HammockIni and ConfigReader - Set default to true in
  hammocking.ini (opt-out behavior) - Use None sentinel to allow INI value to override CLI default -
  Update CLI help text and usage documentation - Fix Function.__repr__: was using self.type instead
  of self.return_type - Fix HammockRunner: self.hammock not initialized to None (AttributeError) -
  Enable inline coverage report in pytest - Improve test coverage from 92% to 95%

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>


## v0.10.0 (2026-03-24)

### Features

- Add devcontainer configuration for DevPod
  ([#80](https://github.com/avengineers/hammocking/pull/80),
  [`ba8c55d`](https://github.com/avengineers/hammocking/commit/ba8c55d8733e14822a8a4af97e10a29fe329c0ff))

Add .devcontainer/ with Dockerfile (Python 3.13, clang, llvm, cmake, ninja-build, Poetry) and
  devcontainer.json (VS Code extensions, GitHub CLI feature, postCreateCommand). Remove .gitpod.yml
  in favor of the devcontainer spec. Update LINUX_QUICKSTART.md with DevPod instructions.

Closes #80 Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>


## v0.9.1 (2026-03-23)

### Bug Fixes

- **ci**: Gate publish steps on semantic-release output
  ([#79](https://github.com/avengineers/hammocking/pull/79),
  [`f43feca`](https://github.com/avengineers/hammocking/commit/f43fecabe338f73de8a4b3413f35e17a5e2498bf))

The PyPI and GitHub Releases publish steps ran unconditionally on develop, even when
  python-semantic-release found no releasable commits and produced no dist/ directory, causing
  FileNotFoundError.

Additionally, the released output is true even in --noop mode (dry runs on PRs), so a noop guard is
  also required.

- Use steps.release.outputs.released with noop guard - Update actions/checkout@v4 to @v6 (Node.js 20
  deprecation) - Pin release runner to ubuntu-24.04 to match test-on-linux - Remove disabled LLVM
  install step and unused publish_release var

Closes #79 Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>


## v0.9.0 (2025-07-10)

### Features

- Add exclude-method
  ([`8c16402`](https://github.com/avengineers/hammocking/commit/8c16402c3e1bf93148ce696317262d3a7b42dc2c))


## v0.8.0 (2025-06-13)

### Features

- Do not mock strlen standard library function
  ([`197cffc`](https://github.com/avengineers/hammocking/commit/197cffc8dacabec83cd31194b3fb20423d9c9543))


## v0.7.0 (2025-05-21)

### Features

- Do not mock memcmp standard library function
  ([`026c210`](https://github.com/avengineers/hammocking/commit/026c210eab56e0725a9ae7760795eb5859e61541))


## v0.6.0 (2025-05-14)

### Features

- Ignore exp
  ([`f27782c`](https://github.com/avengineers/hammocking/commit/f27782c265f70995721a83ebe1c28ca2e61fbb4f))


## v0.5.1 (2025-04-09)

### Bug Fixes

- Pypi deployment with special token ([#57](https://github.com/avengineers/hammocking/pull/57),
  [`651b587`](https://github.com/avengineers/hammocking/commit/651b587d8e60b2c16aac4e678b450b67c2bf443a))


## v0.5.0 (2025-04-08)

### Features

- Ignore memcpy
  ([`e3996f6`](https://github.com/avengineers/hammocking/commit/e3996f6c8dde37b3ff59317156800c504ea6bf41))


## v0.4.1 (2025-04-08)

### Bug Fixes

- Unnecessary python dependency
  ([`9f18db9`](https://github.com/avengineers/hammocking/commit/9f18db9b4df70474ec49b4cb985dedba94f7a820))

### Features

- Handle nm errors and be more verbose
  ([`87a0704`](https://github.com/avengineers/hammocking/commit/87a07044699e0b3ebe4e92ec87423b0e9b96a7d7))
