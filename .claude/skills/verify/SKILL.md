---
name: verify
description: Run the packaging unit tests, build the affected packages, and smoke test them on Windows. Use before committing a code change, and when asked to verify a change to this project.
---

# Verify PowerToys Individual

Verified means the unit tests pass, the affected packages build from the pinned PowerToys
release, and they launch and uninstall cleanly in a signed-in Windows desktop session. The
unit tests alone cover extraction and dependency selection, not whether a utility runs.

## 1. Unit tests (any OS, Python 3.10+)

```sh
python3 -m unittest discover -s tests     # use `python` on Windows
```

## 2. Build, when recipes, tools, or launchers change

Needs 7-Zip. Without `--installer`, `tools/build.py` downloads the official PowerToys
installer (hundreds of MB), so ask first. It checks the pinned SHA-256 and never runs it.

```sh
python3 tools/build.py --arch arm64 --seven-zip /path/to/7zz --output dist/Awake-arm64
```

Repeat with `--arch x64`. Use a new output directory each time. For other utilities, build
the host on Windows with Visual Studio 2022 C++ tools (`native\build.cmd arm64` and `x64`),
then run `tools/build_many.py` as the README shows, with `--apps` to limit it.

## 3. On Windows

Use a test machine or VM, signed in. Check install and use as a standard user; the Awake
smoke test is the exception, since `powercfg /requests` needs elevation. Close PowerToys and
Awake first. SSH sessions don't establish desktop behavior.

- Uninstaller, after changing `Uninstall-App.ps1`:
  `powershell -ExecutionPolicy Bypass -File tests\uninstall.ps1`
- Awake package:

  ```powershell
  & ([scriptblock]::Create((Get-Content tests\Invoke-DesktopSmoke.ps1 -Raw))) -Package dist\Awake-arm64 -Report smoke-result.json -SmokeScript tests\smoke.ps1
  ```

  Run it from an elevated shell: it registers a temporary scheduled task at the highest run
  level. Use a new report path each run.
- Other packages: `tests\Invoke-CatalogSmoke.ps1` with `-SmokeScript tests\catalog-smoke.ps1`.
  Pass full paths, because the task doesn't start in the repository. It returns at once;
  poll the report, then unregister the task it names.
- `tests\hotkeys.ps1` sends real key presses and has a hard-coded source path to edit first.

## What this cannot check

- Physical sleep, the lock screen, multiple monitors, networked Mouse Without Borders,
  hardware display controls, and each utility's full feature set.
- x64 on real x64 hardware when run under ARM64 emulation, and the reverse.
- `Install.ps1` downloads a published release, so it does not test your local build unless
  you pass `-PackageDirectory`.

## Report

Say which tests ran and their counts, which packages and architectures you built, what ran
on Windows (version, real or emulated architecture, standard user or not), and what was not
run. A unit test pass alone is not a working package.
